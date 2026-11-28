# 文件与图片通路（attachment transport）

> 本文记录 `lark-channel-bridge` 在「飞书 ↔ 本地 agent」之间搬运文件/图片的实际能力边界。
>
> 结论基于源码实读（v0.7.1），不是设计意图。所有判断都附 `path:line`，方便复核。

## 一句话结论

| 方向 | 能力 | 谁负责 |
|---|---|---|
| **上行**（用户 → agent） | ✅ 完整支持，落盘到本地后交给 agent | bridge |
| **下行**（agent → 用户） | ⚠️ bridge **完全没有**通道，只能靠 agent 自己调 `lark-cli` | agent |

所以「本应用只是完成通信吗」这个问题的答案是：**它做的是适配与编排，不只是通信**（见文末附录）；
但在**下行文件**这一项上，它确实缺了一块能力。

## 一、上行：用户发文件给 agent

### 1.1 链路

```
飞书消息(fileKey)
  → src/bot/channel.ts:836   media.resolve(resourceItems, profileConfig.attachments)
  → src/media/cache.ts:89    channel.downloadResourceToFile(...)   // 落盘
  → src/media/attachment.ts  normalizeAttachments(...)            // 策略裁决
  → src/bot/channel.ts:918   buildPrompt(batch, attachments, ...)
  → src/bot/run-flow.ts:145  attachmentTransport(agentKind)       // 分派
```

落盘目录：`~/.lark-channel/profiles/<profile>/media/`（`src/media/cache.ts:31` 默认取 `paths.mediaDir`）。

### 1.2 准入策略

默认值在 `src/media/attachment.ts:33-38`，可在 profile 的 `attachments` 字段覆盖
（`src/config/profile-schema.ts:302-308`）：

| 项 | 默认值 |
|---|---|
| `maxCount` | 10 |
| `maxBytes`（单次 run 合计） | 100 MB |
| `maxFileBytes`（单文件） | 25 MB |
| `imageMaxBytes`（单图） | 25 MB |
| `cacheTtlMs` | 24 h |
| `cacheMaxBytes` | 512 MB |

裁决逻辑在 `src/media/attachment.ts:123-136`：

- `sticker`（表情）→ **skipped**
- `audio` / `video` → **skipped**（`unsupported-kind`）
- 图片 MIME 不在 `jpeg/png/webp/gif` 白名单 → **rejected**（`unsupported-image-mime`，`src/media/attachment.ts:40-45`）
- 超限 → rejected（`too-many-attachments` / `file-too-large` / `image-too-large` / `run-too-large`）

文件类型白名单（`src/media/attachment.ts:47-55`）：`pdf` / `zip` / `txt` / `md` / `json` + 上述四种图片，
其余落到 `safeExtensionForMime()` 的 `bin` 兜底。

> ⚠️ 注意：策略顺序上**文件大小只在下载后才检查**（`src/media/cache.ts:85` 注释明说），
> 所以超大附件仍会先消耗一次下载带宽，然后才被丢弃。

### 1.3 三个 agent 的待遇不同（关键）

分派点在 `src/bot/run-flow.ts:228-234`，逻辑非常简单：

```ts
export function attachmentTransport(agentId: AgentKind): 'flag' | 'text-ref' | 'stdin' {
  switch (agentId) {
    case 'codex': return 'flag';
    case 'yushan': return 'text-ref';
    case 'claude': return 'stdin';
  }
}
```

| Agent | transport | 实际行为 | 依据 |
|---|---|---|---|
| **Codex** | `flag` | 真·原生图像输入：`--image <path>` 逐个传入 | `src/agent/codex/argv.ts:38` |
| **Claude** | `stdin` | 图片路径**不单独传**，随 prompt 走 stdin | `src/agent/claude/adapter.ts:135` |
| **YuShan** | `text-ref` | 仅文本路径引用 | `src/agent/yushan/adapter.ts:130-131` |

#### Codex —— 唯一真正吃到原生图片的

`buildCodexArgs()` 把 accepted 的图片展开成 `--image` flag（`src/agent/codex/argv.ts:38`）：

```ts
const imageFlags = (input.images ?? []).flatMap((path) => ['--image', path]);
```

并且只有 `kind === 'image'` 且 `decision === 'accepted'` 的附件才会进这个数组
（`src/bot/run-flow.ts:159-165`）。**非图片文件（pdf/zip/...) 对 Codex 也不是原生输入**，
依然只能靠路径文本让模型自己去读。

#### Claude —— 名字叫 `stdin`，但没有图像编码

这里要纠正一个容易产生的误解：`'stdin'` 指的是**prompt 走 stdin**（为了绕开 Windows
`cmd.exe` 对 `<` `>` 的重定向，见 `src/agent/claude/adapter.ts:64-70`），
**不是**"把图片以 base64 灌进 stdin"。

在 `src/agent/claude/adapter.ts` 全文检索 `image` / `base64` / `readFile`，**没有任何图片处理代码**。
附件对 Claude 的作用方式与 YuShan 相同：`buildPrompt` 里 `user_input` 段带一个 `attachments`
数组（`src/bot/channel.ts:1855` → `src/agent/prompt.ts:111-113`），数组元素含 `path`
（`src/media/attachment.ts` 的 `toPromptAttachment`，字段 `path: attachment.absPath`）。

也就是说：**Claude 和 YuShan 都靠"模型自己用工具读那个路径"来看到内容**，
区别只在 prompt 结构（Claude 有结构化 `attachments` 数组，YuShan 是尾部 `## attachments` 文本块，
见 1.4）。真正走视觉通道的只有 Codex。

#### YuShan —— 只有文本路径

`src/agent/yushan/adapter.ts:130-131` 的注释写得很直接：

```ts
// The prompt is one argv token (YuShan has no stdin task channel), so
// `opts.images` is unused: attachments reach the model as prompt text refs.
```

即 `opts.images` 被**主动忽略**。渲染成（`src/agent/prompt.ts:124-128`）：

```
## attachments

- [image: /home/me/.lark-channel/profiles/yushan/media/ab12cd.jpg]
```

每行严格是 `- [<kind>: <path>]`，注释说明这是刻意的稳定形状，方便 agent grep。

### 1.4 两种 prompt 形态的差异

| | Codex | Claude | YuShan |
|---|---|---|---|
| 图片原生输入 | ✅ `--image` | ❌ | ❌ |
| prompt 里的附件形态 | 结构化 | `user_input.attachments[]` 结构化数组 | `## attachments` 文本块 |
| 非图片文件 | 路径文本 | `attachments[].path` | `## attachments` 文本 |

## 二、下行：agent 把文件发给用户

### 2.1 bridge 自己没有这个能力

穷举 `src/` 下所有 `channel.send(...)` 调用，实际传的 input 只有
`{ markdown }` / `{ text }` / `{ card }` / `{ cardId }` 四种：

- `src/bot/channel.ts:575,577,609,611,988,1238,1462-1512`
- `src/commands/index.ts:287,378`
- `src/card/managed.ts:41`

全仓检索 `{ file: ... }` / `{ image: ... }` 形式的 send input，**零命中**。

虽然底层 SDK 完全支持（`@larksuite/channel` 的 `SendInput` 联合类型里明确有
`{ image: { source } }` / `{ file: { source, fileName } }` / `{ audio }` / `{ video }`，
见 `node_modules/@larksuite/channel/dist/index.d.mts:160-202`），**bridge 从未使用**。

### 2.2 还有一个隐藏护栏

SDK 对**本地文件路径**是默认拒绝的（`index.d.mts:598-610`）：

> Allowlist of directories that a **local file** media `source` may be read from.
> **Required for local file sources: when unset (or empty), local file paths are rejected outright**
> — only `Buffer` and `http(s)` URL sources work without it.

而 bridge **没有配置 `allowedFileDirs`**（全仓仅 `src/bot/channel.ts:797` 的 `media: MediaCache`
字段名，与 SDK 选项无关）。

含义：将来若想在 bridge 里加下行文件推送，光加 `channel.send(chatId, { file: { source: localPath } })`
是不够的，**还必须显式配 `allowedFileDirs`**（例如指向 profile 的 media 目录），否则运行时会被 SDK 拒绝。
这个默认拒绝是为了防 `~/.ssh/id_rsa`、`.env` 之类的任意文件读取，是个有意的安全设计。

### 2.3 实际可行的绕行：让 agent 自己调 lark-cli

bridge 虽然不给通道，但**给环境**：agent 子进程会收到 `LARKSUITE_CLI_CONFIG_DIR`
（指向 profile 私有的 lark-cli 目录）、`LARK_CHANNEL_*` 等（见
`src/agent/bridge-system-prompt.ts:93-105` 的说明）。所以 agent 可以自己发：

```bash
lark-cli im +messages-send --chat-id <chatId> --file ./out.png
lark-cli im +messages-send --chat-id <chatId> --image ./chart.png
```

本机 `lark-cli im +messages-send --help` 实测支持 `--file` / `--image` / `--video` / `--audio`，
且接受 **cwd 相对路径**——注意 help 明确写 `absolute paths and .. are rejected`，
所以待发文件必须落在 agent 当前工作目录内。

### 2.4 但这个绕行目前是"未文档化"的

`src/agent/bridge-system-prompt.ts` 里**只教了 `lark-cli im send-card`**（第 66-67 行），
`messages-send` / `--file` / `--image` **完全没提**。

结论：agent 会不会发文件，取决于它自己是否知道这条命令，bridge 不做任何保底或引导。
换句话说——**这是能力存在但未接通的状态**。

## 三、已知缺口汇总

| # | 缺口 | 位置 | 影响 |
|---|---|---|---|
| D1 | bridge 无下行媒体发送 | 全部 `channel.send` 调用点 | 用户收不到 agent 生成的文件，除非 agent 自己会调 lark-cli |
| D2 | `allowedFileDirs` 未配置 | `src/bot/channel.ts`（channel 构造处） | 即使调 SDK 发本地文件也会被拒 |
| D3 | 系统提示未教 `+messages-send --file/--image` | `src/agent/bridge-system-prompt.ts:66` | D1 的绕行路径不可靠，靠模型自发 |
| D4 | YuShan 忽略 `opts.images` | `src/agent/yushan/adapter.ts:130` | 图片只能靠模型读路径；YuShan 无 stdin 通道是该决定的根因 |
| D5 | Claude 无图像编码 | `src/agent/claude/adapter.ts` 全文无 image 处理 | 与 YuShan 同档；`stdin` 命名易误导 |
| D6 | 附件大小下载后才校验 | `src/media/cache.ts:85` | 超大附件先耗带宽再丢弃 |

D1–D3 是同一件事的三个环节，改动成本最低、收益最直接的是 **D3**（纯 prompt 文本改动）。

## 附录：本应用不只是通信

除了搬运消息，bridge 还承担：

- **会话管理**：per chat/topic/comment 的 session 隔离、`/resume`、agent-aware 会话索引
- **权限与策略**：`permissions.defaultAccess/maxAccess`、run policy、附件准入
- **展示层**：流式卡片、COT 过程消息、markdown/纯文本切换（`src/card/`）
- **访问控制**：allowedUsers / allowedChats / admins、owner 自动识别（`src/policy/`）
- **卡片回调签名**：`__bridge_cb` + `bridge_token` 校验（系统提示第 68-80 行）
- **工作空间**：`/cd`、`/ws` 命名工作空间、目录合法性校验（`src/workspace/`）
- **进程与服务**：`ps` / `kill`、launchd / systemd / Task Scheduler 服务注册（`src/daemon/`）
- **可观测性**：结构化日志、可选遥测钩子（`src/observability/`）

## 复核方式

本文所有行号可用以下命令验证：

```bash
grep -n 'attachmentTransport' src/bot/run-flow.ts          # 228
grep -n 'DEFAULT_POLICY' src/media/attachment.ts           # 33
grep -n 'opts.images is unused' src/agent/yushan/adapter.ts # 130
grep -n -iE 'image|base64|readFile' src/agent/claude/adapter.ts  # 无命中
grep -rn --include=*.ts -E '\{ *(file|image|audio|video) *:' src/  # 无命中
grep -n 'allowedFileDirs' node_modules/@larksuite/channel/dist/index.d.mts  # 609
```
