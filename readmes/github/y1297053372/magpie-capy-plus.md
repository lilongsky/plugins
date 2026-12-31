# CapyBridge for Magpie

> 插件名 **CapyBridge** · 供应商显示名 **Capy** · provider id `capy` · 当前版本 **1.0.0**（更新记录见 [CHANGELOG.md](./CHANGELOG.md)）

把 [Capy AI](https://capy.ai) 的模型接入 [Magpie](https://usemagpie.ai) 本地网关，供 DeepSeek Harness（DSH）及其他使用 OpenAI 兼容接口的客户端调用。Capy 云端 Agent 可以通过设备隧道使用客户端声明的本机工具。

`magpie-capy-plus` 是 Magpie 的 provider 插件：插件名 **CapyBridge**，供应商卡片显示为 **Capy**，图标使用 Capy 桌面端原生图标；`provider id` 仍是 `capy`（协议、环境变量、状态目录保持兼容）。DSH 优先优化。

> **本项目不是 Capy 或 Magpie 官方插件。** 基于 [wengchengjian/magpie-capy-desktop](https://github.com/wengchengjian/magpie-capy-desktop)（MIT，`0.3.18`）二次开发，协议实现参考 [baiz329/magpie-capy-server](https://github.com/baiz329/magpie-capy-server)（MIT）等社区项目，详见 [NOTICE.md](./NOTICE.md) 与文末「参考源与许可」。

## ⚠️ 封号与使用风险（请先读完再装）

- 本插件通过逆向与协议对齐模拟 Capy 桌面客户端，调用的是私有 `/app` 接口而非官方对话推理 API。官方条款与可接受使用政策限制逆向、绕过模型入口限制等行为；社区已有协议对齐实现作者账号被封的先例（包括上游参考项目作者）。
- 请评估风险并自行承担责任；**不建议在绑定信用卡/充值余额或存放重要项目的 Capy 主账号上使用**，不要开启自动充值。
- 广告免费模型（`*-ads`）受**服务端出口 IP 国家限制**，且数据保留为 **No ZDR**（非零数据保留，广告合作方可能保留对话数据用于匹配广告）。不要向其中发送密码、Token、私钥或未公开敏感代码。
- 插件不发送桌面端遥测（`/telemetry/*`），也不调用 `/me/acquisition`；这是与官方客户端已知的残余差异。

## 它做什么、不做什么

**做：**

- 把 Magpie 收到的 OpenAI 兼容请求（`/models`、`/chat/completions`、`/responses`）转成 Capy 私有 `/app` 接口的线程（jam），并消费 realtime WebSocket 或公共 SSE 流。
- 维护一个无头设备隧道（`wss://device-tunnel-production.cloud.capy.ai/tunnel`），让 Capy 云端 Agent 的原生工具调用（`bash`/`read`/`write`/`edit`/`apply_patch`/`mcp_call` 等）经 `ToolBridgeHub` 映射成客户端本机工具调用，再把结果整形回 Capy 原生结果信封。
- 多轮复用同一个 Capy 线程（默认 6 小时 TTL、最多 256 条、按账号持久化），支持 `previous_response_id`、`conversation` 与 DSH compaction 后的原地接续。
- 提供 Magpie 的登录（本机导入 / 浏览器 / Cookie）、刷新、模型目录、额度与签到钩子。

**不做：**

- 不内置静态模型表：模型列表、名称、推理档、上下文/输出上限、免费标记全部来自实时接口（仅两个已验证图片输入模型的能力标注与 routing 发现的推理档合成是硬编码，见 [docs/internals.md](./docs/internals.md) §9）。
- 不实现 `deviceGrant`、不发送 `promptVariant`（除非显式设置 `MAGPIE_CAPY_PROMPT_VARIANT=minimal`）、不发送遥测。
- 不定义 Capy 内置工具（由 Capy 服务端决定）；插件只能通过 `NativeToolGuard` 在无头设备侧拒绝未声明的原生机器工具。

## 工作方式

`index.mjs` 装配插件并向 Magpie 注册登录、模型目录和请求处理等钩子。`http-gateway.mjs` 处理 OpenAI 兼容请求，Chat Completions 和 Responses 共用会话识别、附件处理与用量统计。

```mermaid
flowchart LR
  C[客户端 / Magpie] -->|OpenAI 兼容请求| P[HTTP 网关 loader.fetch]
  P -->|/chat/completions 或 /responses| CH[ChatUseCase]
  CH -->|createJam / message| APP[CapyAppClient /app]
  CH -->|realtime WS 优先| RT[RealtimeClient]
  RT -->|新线程尚无输出且连接失败| SSE[公共 API SSE]
  APP -->|线程运行| RT
  APP -->|设备工具调用| DT[无头设备隧道]
  DT -->|hold| TB[ToolBridgeHub]
  TB -->|held_tool 事件| CH
  CH -->|工具事件| P
  P -->|tool_calls / function_call| C
  C -->|工具结果| P
  CH -->|settle 整形回填| TB
  TB -->|response 帧| DT
```

- **协议对齐**：Capy 桌面端 `0.14.0`（Chrome `156.0.8078.100` / Electron `45.3.3`），启动后后台探测 `https://downloads.capy.ai/stable/latest.yml`，失败回退最近一次落盘版本，再回退内置 `0.14.0`。
- **并发保护**：`maxConcurrency = 2`（`package.json` 的 `magpie.maxConcurrency` 与 `auth.maxConcurrency` 都是 2），避开官方广告模型的并发槽位排队。
- **机器权限**：默认 `MAGPIE_CAPY_MACHINE_TOOLS=files`，无头设备只允许文件类机器工具；客户端经工具桥执行命令不受影响。

## 核心能力

### 模型目录与免费判定

- 公共 `GET /api/v1/models`（`billing`、`reasoningModes`、`contextLimit`、`outputLimit`）与登录后的 `GET /app/models?orgId=`（`efforts`、`limits`、`pricing`、`ads`、`byok`、`unavailable`）合并，再叠加 `GET /app/orgs/{org}/models/routing` 的 `-ads` 免费发现。
- 免费只按实时数据判定：公共目录 `billing === "Free"`，或 app 明确一方零消耗（`auth === "capy"`、非 `byok`、非 `unavailable`、`pricing` 非空且 `input`/`output` 为 0，`cacheRead`/`cacheWrite` 若存在也必须为 0）。app 明确收费或 BYOK 的模型不会被 routing 再标成免费。
- 最近一次成功合并的目录写入 `stateDir()/model-catalog.json`，只用于未登录时 `config().models` 的初始声明与实时接口临时不可用时的兜底；全新状态目录在首次登录拉取前模型表为空。
- 缓存：公共目录 10 分钟（同账号并发 inflight 去重），app 目录 5 分钟（两源都失败时不用空结果覆盖旧缓存）。

### 登录与凭据

- **本机导入（仅 Windows）**：只读 `%APPDATA%\Capy\session-credential.json`、`Local State` 与可选 `device-credentials.json`；`os_crypt.encrypted_key` 去 `DPAPI` 前缀后经 PowerShell DPAPI 解出 32 字节 AES key，`v10` + 12 字节 nonce + 密文 + 16 字节 tag 用 AES-256-GCM 解出 `clientJwt`。不启动桌面端，不输出凭据。
- **浏览器登录**：查找 Chrome / Edge / Chromium / Brave（可用 `MAGPIE_CAPY_BROWSER` 指定），以临时 profile 启动 `--remote-debugging-port=0`（失败时回退随机空闲端口），通过 CDP 读取 `window.Clerk.session.id`、`window.Clerk.user.id`、`__client` Cookie 与已选组织；结束后关闭浏览器并删除临时 profile。配置了代理时浏览器带 `--proxy-server`。
- **两框 Cookie 登录**：第一框粘贴发往 `clerk.capy.ai` 的完整 Cookie 请求头（必须含 `__client`），第二框粘贴 `__session` 值或 Clerk session id；支持 Cookie-Editor JSON 导出。Cookie 里没有 sessionId 时调用 Clerk `GET /v1/client?_is_native=1&__clerk_api_version=2026-08-20&_clerk_js_version=6.43.1` 取 active 会话。
- 登录完成后用 Clerk 换出的 session JWT 调 `/app/me`、`/app/organizations`，再 `POST /app/orgs/{orgId}/api-keys` 生成 API key（`capy_` 前缀）。`x-capy-client-id` 为每账号生成的 32 位十六进制并随 auth 记录持久化；旧记录缺失时用 `sha256(uid:orgId:clientJwt)` 前 32 位稳定回退。
- **刷新**：先验证 Clerk 会话（`POST /v1/client/sessions/{id}/tokens?...`，校验 JWT `azp` 为 `capy://app` 或 `https://capy.ai`），再验证 API key（`GET /api/v1/models`）；Clerk 失效或 API key 401 时用存储的 `clientJwt`/`sessionId`/`orgId` 重新 mint API key；Clerk 429/5xx 返回 `undefined` 等下次刷新。同账号并发刷新用 `refreshLock` 单飞；返回的补丁不带 `type`，避免覆盖宿主保存的 `auth.type: "oauth"`。

### OpenAI 兼容入口

- `GET /models`：返回合并后的模型列表（`id`/`name`/`owned_by`）。
- `POST /chat/completions` 与 `POST /responses` 共用模型解析、附件上传、工具桥与错误映射。其他端点返回 501 `not_implemented`，非 POST 返回 405。
- Codex、OpenCode、Claude Code 和 Cline 的兼容性验证限于 OpenAI 兼容请求、会话头或工具形状的离线协议模拟。插件没有 Anthropic Messages 原生入口。
- 请求参数不再静默丢弃：
  - `max_tokens` / `max_completion_tokens`（Responses 为 `max_output_tokens`）做本地近似输出上限：按 `estimateTokens` 口径截断文本，chat 返回 `finish_reason: "length"`，Responses 返回 `status: "incomplete"` 与 `incomplete_details.reason: "max_output_tokens"`；工具调用与推理事件不参与文本截断。
  - Chat Completions 的 `stop` 按正文跨分片匹配，最多 16 个序列，每个不超过 256 字符。推理和工具参数不参与匹配。
  - `response_format`（Responses 为 `text.format`）中的 `json_object` 和 `json_schema` 随每轮新消息传给模型。它们是提示词约束，插件不验证输出是否符合 Schema。单独回传工具结果不会追加新消息。
  - `n>1`、`logprobs` / `top_logprobs`、`logit_bias`、`seed`、非默认的 `temperature` / `top_p` / `presence_penalty` / `frequency_penalty` 明确返回 400 `invalid_request`；默认值与 `user` 接受为无操作。
- 附件支持 `image_url`、`input_image`、`image`、`file`、`input_file`，可用 data URL、http(s) URL 或裸 base64。单文件上限 250 MB，最多 32 个，总计 128 MiB。复用线程只上传本轮文件，缓存过期后也跳过历史附件。插件仍会下载和校验请求中的远程附件，过期链接可能导致请求失败。
- 用完整历史重建线程时，插件按请求中的顺序带上所有附件。如果发送新消息时才发现原线程缺失，插件会单独补传历史中缺少的文件。补传失败会停止重建，避免用缺少附件的历史继续。
- 同账号、同内容的并发上传会共用一次传输。每个文件确认成功后单独缓存 30 分钟，最多 256 项。部分失败后再次提交可复用已确认文件。连接中断时，未确认的文件可能已传到服务端，插件不会自动重传。
- 流式响应带 `cache-control: no-cache, no-transform` 与 `x-accel-buffering: no`；错误响应 401 带 `x-magpie-sign-in: expired`，429 有 `retryAfterMs` 时带 `retry-after`。

### 原生工具桥主轨（默认）

- 默认 `MAGPIE_CAPY_NATIVE_TOOL_BRIDGE=1`：客户端请求里声明了 `tools` 且 realtime 可用时，Capy 使用它自己的原生工具（`read`/`bash`/`write`/`edit`/`apply_patch` 等），设备隧道 `POST /v1/invocations` 的调用由 `ToolBridgeHub.hold()` 映射成客户端工具调用，经 `JamSession` 以 `held_tool` 事件交给客户端；客户端回传的 `role: tool` 结果经 `settle()` + `shapeClientResult()` 整形回 Capy 原生结果信封。不再把客户端工具表以 JSON 信封提示词注入。
- 实时通道已配置但暂不可用时返回 503 `upstream_unavailable`（可重试），不静默降级到旧信封；只有 `MAGPIE_CAPY_REALTIME=0` 整体关闭实时通道，或 `MAGPIE_CAPY_NATIVE_TOOL_BRIDGE=0` 时，才走旧 JSON 信封模式。
- `bash`、`shell`、`read`、`write`、`edit`、`apply_patch`、`file_read`、`file_write` 和 `mcp_call` 可桥接到客户端。优先选择参数匹配的同名工具和明确别名。名称和描述无法确定时，还会检查参数名和类型。同一优先级命中多个候选时会拒绝调用，避免误操作。
- Windows 上客户端只提供 PowerShell 工具（如 DSH `pwsh`）时，`bash`/`shell` 自动包进 Git Bash 执行。工作目录和超时按客户端声明的字段传递，明确标注秒或毫秒时按单位转换。
- `read.limit` 夹到 1e4；`read`/`write`/`edit` 的相对路径按桥接根目录解析（优先 DSH 会话目录 `clientRoot`，没有时回退 Capy worktree 根）；`apply_patch` 补丁内 `*** Add File` / `*** Update File` / `*** Delete File` / `*** Move to` 的相对路径同样按桥接根目录改写为绝对路径，绝对路径原样保留。
- 本地 PNG、JPEG、WebP、GIF 需要客户端声明图片读取工具。已识别的 Capy 远端附件不会派给本地文件工具。DSH 的图片回传按紧邻的工具调用编号匹配。用户补发的图片不会用来填补缺失的读图结果。工具回传本身不会另发附件，如需传新图，请随下一条普通消息发送。
- 回填时保留客户端明确给出的 `isError: true` 或 `is_error: true`。插件也会识别末尾的非零 `[exit code: N]` 和 `Error:` 等错误前缀。等待超时无法区分审批中和执行中。
- `mcp_call` 文本结果默认保留 120,000 个 UTF-16 码元（`MAGPIE_CAPY_MCP_RESULT_MAX_CHARS`）。小于 200 的正数按 200 处理，未超限时原样返回。超限时按约 7:3 保留头尾，避免切断表情或生僻字，并在中间插入省略说明。成功调用 `load_tools` 后还会追加直接调用工具的指引。
- 主轨 `tool_choice`：`required` 与指定工具名会向提示词追加简短约束，并在流结束校验——只返回文本时以 `invalid_request` 错误收尾；`none` 禁止调用；指定工具名时 `ToolBridgeHub.hold()` 拒绝其他桥接工具。`parallel_tool_calls=false` 时第二个并发调用被拒绝。
- 每个工具从进入队列开始单独计时，默认等待 10 分钟（`MAGPIE_CAPY_TOOL_WAIT_MS`）。部分调用超时后，其余并行工具继续等待。全部超时才会尝试中断远端线程并关闭工具桥，本地命令可能仍在运行。
- 回传结果时，建立实时连接和等待订阅确认合计最多 12 秒，其中发起订阅后最多等 5 秒。若提示“实时订阅未确认”，插件会保留仍在等待的调用，原有超时计时继续。连接恢复后可让客户端重试回传已有结果，避免重新执行命令。若已超时，请按下方常见问题核对执行状态。
- 每个会话只同步自己的客户端工具。无会话的设置页测试连接仍可读取最近的工具清单，包括重启前保存的版本。缓存不会授权执行工具。
- 普通消息不声明工具时不会沿用上轮工具。回填匹配的调用结果时，省略 `tools` 会沿用这个会话仍在等待的工具表。显式 `tools: []` 仍可回填旧结果，同时禁止新调用。排队期间如声明、参数结构或目录改变，受影响的调用会被拒绝。
- 开场探测短路：Capy harness 每轮开场的五条只读探测（`ls -1Ap '<worktree>/.agents/skills'`、`ls -1Ap '<worktree>/.claude/skills'`、`git -C '<worktree>' rev-parse --show-toplevel` 以及两条 `git -C '<root>' ls-files -z --cached --others --exclude-standard` 探测 `AGENTS.md` 与 `.cursor/rules/*`/`.capy/rules/*`，可带 `2>/dev/null`）在 `/v1/invocations` 入口按重定向后的 `clientRoot` 本地应答，记录 `bootstrap_probe_short_circuited`，不经过 `ToolBridgeHub.hold()`、不产生 `held_tool`。
- 框架文件短路：Capy 临时 worktree 里的 `AGENTS.md`/`CLAUDE.md` 读取直接返回事实性说明 `This Capy worktree has no instruction file; project instructions are provided by the client in the conversation.`，不产生空读循环。

### 动态工具代理 `capy_bridge_call`

- Capy 云端只在新 run 开局同步一次 MCP 工具表；客户端动态解锁（例如 DSH 的 `bcdp_help` 之后）或 MCP `load_tools` 中途装载的新工具不会自动进入 Capy 工具表。插件在 `mcp_sync` 里常驻一个代理 MCP 工具 `capy_bridge_call`（在 Capy 工具面板里按你配置的 MCP 名称显示为 `tools.<serverKey>.capyBridgeCall`）。
- `{"name":"<客户端工具名>","describe":true}` 查询参数说明，`{"name":"<客户端工具名>","arguments":{...}}` 发起调用。两种操作均受当前工具表、`tool_choice` 和并行限制约束。
- 同步后新解锁的工具会在下一条 MCP 工具文本结果末尾提示一次。命令、文件操作或图片先返回时，通知会保留。

### 工作目录对齐

- 桥接的命令、相对路径与默认 `workdir` 以客户端会话目录（`clientRoot`）为根；`clientRoot` 来源：优先扫描非 assistant 消息里的 DSH 规范快照行 `Current working directory: "<JSON路径>".` 与 Codex CLI `<environment_context><cwd>...</cwd></environment_context>`（取最后一条），回退请求头 `x-magpie-work-dir`（`decodeURIComponent` + WSL `/mnt/<盘>/` 转换 + 去外层引号与尾点），候选必须绝对路径且本地存在目录。
- Capy 自动生成的临时 worktree（路径含 `/.capy/worktrees/`）绝对路径在 bash 命令文本中重定向到 `clientRoot`；显式 `cwd`/`workdir` 指向该 worktree 或其子目录时也映射到 `clientRoot` 对应位置；`apply_patch` 补丁内的相对路径按 `clientRoot` 解析为绝对路径，绝对路径原样保留。非 `.capy/worktrees` 的用户绝对路径在命令文本中不动。
- 新建线程的 `promptInstruction` 与复用线程的增量提示都会附一句「工作目录说明」，告诉模型实际执行根是 `clientRoot`，Capy 环境说明里的临时 worktree 根已被重定向。

### 线程复用与 compaction 接续

- 默认开启线程复用（`MAGPIE_CAPY_THREAD_REUSE=1`），保留 6 小时（`MAGPIE_CAPY_THREAD_TTL_MS`），最多 256 条（`MAGPIE_CAPY_THREAD_MAX`）。设 `MAGPIE_CAPY_THREAD_PERSIST=0` 可仅在内存中保留映射。
- Magpie 的 Bun 宿主默认用 SQLite WAL 保存线程和响应引用，无需安装额外依赖。首次遇到旧账户时自动导入 `threads-*.json`，保留原文件。后续进度只写入数据库，切回 `file` 只能读到 JSON 中的进度。
- SQLite 初始化失败时会告警并改用文件存储。文件模式下，Windows 短暂占用快照时会自动重试替换。若提示未保存，重启后只能恢复上次成功保存的进度。
- 建议客户端为每个会话或子代理提供稳定、独立的标识。插件优先使用 `x-magpie-session`、`x-magpie-subagent` 等会话头，也支持 OpenCode、Claude Code 和通用会话头。Chat Completions 可用 `conversation_id`，Responses 可用 `conversation` 或 `previous_response_id`。
- 没有会话标识时，通常至少需要 3 条消息。工具桥允许更短的会话。插件按客户端、目标、工作目录和首问查找候选，再核对历史及上一轮回复。普通消息缺少目录时单独匹配。更换项目、历史分叉或无法核对旧缓存时，插件可用当前请求另建线程，原响应引用仍按有效期保留。
- 复用要求实时通道可用、会话信息和历史匹配。上次用过工具、发生错误或距上次使用超过 5 分钟时，先检查原线程状态。空闲或失败的线程可继续使用。取锁等待 1.5 秒后仍被占用时，返回可重试的 503，不另建线程。
- 如果状态检查遇到限流、访问被拒或网络故障，插件会释放本次请求的锁并保留原会话。重试前请遵守服务端给出的等待时间。取消排队中的请求后，即使随后取到锁也不会继续发送。
- 前缀哈希：对非 `system`/`developer` 消息逐条计算摘要（含 `toolCallId`/`name`/`toolCalls` 与文本内容，忽略图片载荷和 DSH 降采样/卸载占位文本）后整体哈希；`system`/`developer` 记为常量占位，`sentCount` 仍是原始消息下标。
- `previous_response_id`：客户端只传增量 `input` 时直接使用；若客户端把全量历史连同 `previous_response_id` 一起发来且首段 `sentCount` 的前缀哈希匹配，自动只取 `request.messages.slice(sentCount)` 作为增量。
- 带会话标识的完整请求在重启后也会核对已发历史。仅移动系统消息时，插件可定位新增的问题、附件和工具结果。单独的 DSH 记忆、时间、运行环境、技能目录更新或可识别的 MCP 撤销通知不能启动新任务。请随更新一起提交本轮问题。
- **回退后改问**。带会话标识的完整对话最多保留最近 16 个可核对的回合。若问题之前的历史和上一条答复都能核对、问题已改、原线程空闲或已结束且没有挂起工具，插件会用改写后的完整输入另建分支。原线程及其响应引用保留。请保留所选分支的完整历史，后续消息会沿该分支继续。历史里的工具不会由插件自动重做，回退也不会撤销已经执行的操作。
- **回退后仍报 400**。升级前的快照可能缺少核对记录。缺少原答复、仅重放旧问题、历史过长需要裁剪或无法判断属于哪个分支时，插件会保留原会话。只追加“继续”无法补齐缺失的记录。请恢复原历史，把修改作为新消息发出，或另开会话并补充必要背景。涉及工具时先核实文件或进程状态。
- **客户端压缩**。DSH、Claude Code、Codex、OpenCode 等客户端用同一会话标识发送压缩后的完整历史和新问题时，插件默认识别开头的标准摘要。确认原线程空闲或已失败且无待处理工具后，插件用完整短历史新建线程。切换成功后请使用最新响应 ID。自定义摘要可选 `always`，该模式也可能把普通改写当作压缩。
- **云端压缩**。Capy 服务端默认在 1M 模型用到 **400,000 tokens** 时自动压缩。若希望由 DSH、Claude Code、Codex 等客户端主导压缩并充分利用 1M 上下文，可在 Capy 桌面端 `Settings → Models → Compact at (your threads)` 将阈值调高，最高为 `1,048,576`。若提示消息已送达但尚无答复，请先核对原线程，避免重复执行。
- **整理历史**。建议保留上次输入的最后一组用户消息、此后的消息和原回复。允许在原线程接续时，默认只发送末尾连续的 1 至 16 条用户消息和历史变化提示。正文中的 `[summary]` 无法证明可以跳过前文。仅在原线程对账时，旧上下文仍会保留。按上下文用量触发的线程轮换独立控制，默认关闭。
- 增量投递：`POST /app/orgs/{orgId}/jams/{jamId}/message`（`delivery: "queue"`，`clientKey` 为独立 UUID，载荷显式带 `mentions: []`、`model`/`files`/`editOf`/`switchTo`/`retryOf` 的 null 值）。复用线程时剥离 DSH 回传历史里 Capy 已产出的 assistant 文本回声；若剩余全是新 user 消息则直接发送用户原文（多条以空行分隔），否则回退 `buildDeltaPrompt`。
- 回退：`sendMessage` 返回 404/410 或线程不存在（且不是模型错误）时丢弃映射；普通 Chat Completions 回退新建线程，`previous_response_id`/`conversation` 返回 400 并提示重发完整对话历史；线程忙/等待返回 503 且保留映射；线程 `failed` 复用同一线程重试。复用线程的实时流在产出前失败时不回退公共 SSE，直接报错、保留映射并中断线程。
- 旧线程延迟 15 秒复核。账号不符、仍有引用或工具、状态不明、无法确认没有待办时跳过清理。

### 实时通道与设备隧道

- **realtime WebSocket**：`wss://realtime-production.cloud.capy.ai/realtime`，握手头 `origin: capy://app` 与桌面端 UA；连接后发送 `auth` 与 `subscribe`（`scopes: ["jam:<jamId>"]`、`jamOnlyTables: ["ledger","machine","machine_backing","mobile_session"]`）。消费 `llm-event`（`text-delta`、`reasoning-delta`、`tool-input-start`/`tool-input-delta`、`tool-call`、`step-finish`/`finish` usage、`provider-error`）、`run-end`、`turn-end`。心跳 15 秒 `ping`、10 秒内未收到 `pong` 判定不可用；JWT 过期前 5 秒通过 `refreshToken` 续期并重发 `auth`。连续失败指数退避 8s → 16s → … 封顶 5 分钟，收到 `subscribed`/`pong`/有效数据即清零。
- **回复不完整时**，已收到的推理只留在推理通道。只有推理时会报告“未收到最终答复”，正文中途断流会报告中断。插件不会自动重发问题。如果工具可能已经运行，请先核对执行结果。
- **实时流回退**仅适用于新线程尚无输出时的连接故障或空结束。此时插件可以读取同一线程的公共事件流。复用中的线程、明确的上游拒绝和已有输出的请求不会走这条回退路径。
- **设备隧道**：`wss://device-tunnel-production.cloud.capy.ai/tunnel`，握手头 `authorization: Bearer capyd_...`、桌面端 UA、`x-capy-device-sso-refusal: 1`；`hello` 带 `contractVersion: 2`、`deviceId`、`hostname`、`os`、`workspaces`、`worktreeBase`、`clientVersion: "desktop <ver>"`、`hardware`、`desktop: true`、`installId`（`inst_` + 32 位十六进制）。收到 `session-config` 校验 `orgId` 后发送 `workspaces-changed` 与 `ready`，并启动 10 秒客户端 `ping`；收到服务端 `ping` 回 `pong`。
- **设备重连**。每 10 秒发送一次心跳，超过 25 秒未收到云端消息时主动断开。网络掉线后按 2、4、8、16、30 秒退避重连，另加少量随机延迟。握手后若服务端明确报告未知流（4003），最多自动重连 3 次，稳定在线 60 秒后恢复次数。明确拒绝、原因不明的 4003 和主动停用设备均不触发自动重连。
- **断线时的工具结果**。旧请求的响应只发往原连接。重连后，云端可按原调用编号查询仍在执行的工具或取回内存中缓存的结果。断线不会取消客户端已经开始的操作。若写文件或命令的结果不明，请先检查文件或进程状态，再决定是否重试。
- **离线看门狗**：仅在本次使用无头设备、`device.peek(session)` 返回 `connected:false` 且带真实设备 `id` 时计时；设备离线与流静默同时超过宽限期（默认 30 秒，`MAGPIE_CAPY_DEVICE_OFFLINE_GRACE_MS` 可调）后产出 `upstream_unavailable` 错误事件并中断云端挂起线程。
- **账号暂停**：隧道连接失败时先探测 `GET /app/me`（5 秒超时）；若返回 403 且 `_tag` 为 `capy/AccountSuspended`，关闭现有设备、不重新配对，并按账号退避 60 秒；退避期内直接返回暂停错误。`createJam`/`getJam` 返回暂停时也触发同一退避。
- **响应分帧**：设备隧道响应体按 65536 字节分帧（协议规定单帧 1..65536 字节），大图/长输出不会被服务端判协议违规。

### 用量与额度卡片

- Chat Completions 与 Responses 的输入用量优先取 Capy 线程当前占用，缺失时依次取最新实时输入、本地估算。零是有效读数。输出、推理及缓存写入按步骤累加，步骤漏报时用本次生成的合计补缺，避免重复计数。`context_usage_sample` 日志列出本次读数和来源，复用已有查询。线程占用可能包含此前历史，不能据此直接判断单轮花费或客户端是否压缩。
- Chat Completions 输出 `prompt_tokens_details.cached_tokens` / `cache_write_tokens` 与 `completion_tokens_details.reasoning_tokens`；Responses 输出 `input_tokens_details.cached_tokens` / `cache_write_tokens` 与 `output_tokens_details.reasoning_tokens`。
- 额度页窗口：
  - `余额`：无限额度 / `$x 可用` / `余额已用尽`；Capy 对纯免费/广告模型账号返回全空金额字段（`remainingDollars:null` 等）时显示 `used:0` +「未返回余额 · 免费模型可用」，不再画成余额耗尽。
  - `Token`：`自 MM/DD 输入 …（缓存读 … / 写 …） / 输出 … tokens`，`aside: true`，不参与路由。
  - `无头设备`：`used:0` + `aside: true`，只显示「已连接 · 设备名」或「未连接（点击对话后自动连接）」。
- `resetsAt` 统一转 ISO；`aside` 窗口不写 `amount`/`limit`。签到：Capy 无每日签到，`checkin` 返回 `outcome: "inactive"`。

### 同代理出口与安全

- HTTP、realtime 与设备隧道 WebSocket、浏览器登录、附件下载都走同一代理出口：`MAGPIE_CAPY_PROXY`、`HTTPS_PROXY`/`HTTP_PROXY`/`ALL_PROXY` 与 Windows 系统代理（注册表 `ProxyEnable`/`ProxyServer`，60 秒缓存）；`localhost`/`NO_PROXY` 直连。Bun 用 `proxy` 选项，Node 动态加载 `undici` `ProxyAgent`；默认 fail-closed，只有 `MAGPIE_CAPY_PROXY_FALLBACK=direct` 才允许直连兜底；日志只打印 `scheme://host:port`。WebSocket 通过 `ws` 构造器注入 `proxy`；Magpie 的 Bun 运行时下代理 WS 适配失败即 fail-closed，不悄悄直连。
- 附件 URL：只允许 http/https，禁止 userinfo、localhost、私网/链路本地/保留地址、非 80/443 端口；DNS 全部解析结果必须为公网（走代理时由代理侧解析，跳过本地 DNS 校验）；逐跳手动跟随重定向（默认 3 跳），跨主机丢弃 `authorization`/`cookie`/`proxy-authorization`。
- 预签名上传：独立 guarded fetch，https:443、0 重定向、60 秒超时、跳过 DNS 检查（预签名 URL 由 Capy 返回）。
- 请求体上限默认 64 MiB（`MAGPIE_CAPY_MAX_REQUEST_MB`，最小 1）；超限快速 413。
- 脱敏：`capydc_`、`capyd_`、`capy_`、Bearer、cookie、`__client`、`__session`、JWT、URL userinfo、预签名参数、`X-Api-Key`/AWS 等环境变量、Windows 用户路径；日志字段名像 secret 的整字段替换为 `[redacted]`。
- 路径约束：拒绝 NUL、Windows UNC/设备路径、盘符相对路径、符号链接逃逸；`worktree_ensure` 的 root 必须位于 worktree base 内（或精确匹配已配置/镜像的 linked 根目录）。

## 模型

模型列表完全来自实时目录，以下只是常见示例（**实际上架以 Capy 实时目录与你所在地区为准**，`magpie provider models capy` / `magpie models dsh` 可查看）：

| 模型 id | Capy 侧名称 | 备注 |
|---|---|---|
| `deepseek/deepseek-v4.1-flash-1214-ads` | DeepSeek V4.1 Flash 1214 | 广告赞助免费；已验证图片输入；推理档以实时目录为准 |
| `deepseek/deepseek-v4.1-flash-ads` | DeepSeek V4.1 Flash 1017 | 广告赞助免费；已验证图片输入 |
| `zai/glm-5.3-flash-ads` | GLM-5.3-Flash | 广告赞助免费 |
| `particle/particle-1` | Particle-1 | 纯免费（非广告、无地区限制） |

登录后 `magpie provider models capy` 会列出账号目录里的全部模型，但**只有被实时标记 `free` 的零消耗模型不花 Capy credits**；其余付费模型需要账号 credits 或绑定 BYOK 订阅/密钥。建议只暴露要用的免费模型（见下）。

## 安装

通过 GitHub 安装（无需 npm）：

```bash
magpie plugin add github:y1297053372/magpie-capy-plus#v1.0.0
# 之后跟随 main： magpie plugin add github:y1297053372/magpie-capy-plus
```

Magpie 桌面端：**Plugins → Add a plugin → GitHub**，填 `y1297053372/magpie-capy-plus`。

> Git 源插件默认**不会静默自动更新**（Magpie 只提示有更新，由你确认，或手动 `magpie plugin update`）。不建议给反代插件开无人值守自动更新，以免上游 breaking 变更破坏会话。

## 登录与快速上手

1. **登录 Capy**：Magpie「供应商」卡片找到 **Capy**，选一种登录方式（本机客户端导入仅限 Windows；服务器用 Cookie 方式），或运行：
   ```bash
   magpie plugin login capy
   ```
2. **只暴露想用的免费模型**（以 1214-ads 为例）：
   ```bash
   magpie provider models capy deepseek/deepseek-v4.1-flash-1214-ads
   ```
3. **接入 DSH 并设推理档位**：
   ```bash
   magpie dsh capy/deepseek/deepseek-v4.1-flash-1214-ads
   magpie dsh effort high
   ```
   新开 DSH 会话生效；已打开的会话用 `/model` 切换。推理档 `high` 是速度/工具格式稳定性的平衡；`none` 关闭思考后工具 JSON 稳定性会下降；重难题可手动切 `max`（延迟较高）。
4. **可选：给模型起个好认的名字**。Magpie 的模型列表有时会直接显示原始 id，且界面卡片本身已带有免费标识，名称无需再附「（免费）」：
   ```bash
   magpie model name "capy/deepseek/deepseek-v4.1-flash-1214-ads" "DeepSeek V4.1 Flash 1214"
   # 复原：在命令末尾加 --reset
   ```

### Capy 端必配与推荐设置（工具桥接 + 质量调优）

在 Capy 桌面端（或网页端）的 `Settings` 中完成以下配置，才能完整桥接所有客户端工具并获得最佳上下文与回复质量：

1. **必配：添加一个占位 stdio MCP 作为客户端工具桥（`Settings → MCP & plugins`）**
   - **为什么必配**：`bash`/`read`/`write`/`edit`/`apply_patch` 可直接映射 Capy 原生工具，但**所有其他客户端扩展工具**（DSH 的 `web_search`/`mnemon_*`/`bcdp_*`/`subagent`、Claude Code 的 `WebSearch`/`WebFetch`/`TodoWrite`/`Agent`、Codex/其他客户端的自定义工具与 MCP 工具，以及动态代理 `capy_bridge_call`）都依赖 Capy 发起 `mcp_sync` 才能同步给模型。如果 Capy 里没有启用任何 MCP server，这类工具将全部不可用。
   - **推荐配置**（完全客户端无关，插件动态读取 `Key`，不硬编码名字）：
     - **Name**：`CapyBridge`（或 `Client Tools`）
     - **Key**：`bridge`（模型看到的工具前缀即 `tools.bridge.*`，简短通用；不要再用旧名 `dsh`，避免在 Claude Code / Codex 里干扰模型）
     - **Command**：`node -e 0`（插件会在设备隧道层直接内存拦截 `mcp_sync`，**不会真正运行该命令**，用轻量占位即可）
     - **Project**：**`All projects`**（确保所有项目与无头工作区都能触发同步）
     - **Enabled**：**开启**；**Variables**：留空
     - **如何确认生效**：如果 Capy 桌面端同时开着，在设置页直接点 **Refresh** 往往会把探测发到桌面端自己的设备上（实际执行 `node -e 0` 因而显示 0 工具或连接失败），**这是正常现象**；通过 Magpie（DSH / Claude Code / Codex 等）发起一轮对话后，Capy 会把 `mcp_sync` 发到插件的无头设备隧道上，自动同步当次客户端工具及常驻的 `capy_bridge_call`（`app.log` 中可见 `mcp_sync_bridged` 且 `serverKeys` 包含你设置的 `Key`），随后设置页也会更新为 `Connected`。
   - **务必只启用这 1 个 MCP**：插件会拦截 `mcp_sync` 并把同一份客户端工具表投影到每个已启用的 server 下；如果同时开了多个 MCP，工具表会被重复投影多份，既白占上下文 tokens，也容易干扰模型选工具。请关闭其他不需要的云端 MCP。
2. **调高云端自动压缩阈值（强烈建议）**：`Settings → Models` → 点开使用的免费模型（如 `$0 / $0` 的 `DeepSeek V4.1 Flash 1214`）→ **`Compact at (your threads)`**。组织默认只有 **`400,000` tokens**（即便模型窗口是 `1,048,576`），超过 400K 下一轮就会触发 Capy 服务端提前自动压缩并丢失细节。建议调高至 **`1,048,576`**（或略留余量如 `950,000`），把上下文压缩主导权交回给客户端，再配合插件默认开启的 `compaction-switch` 在客户端 `/compact` 时自动切到全新短线程。
3. **保持云端全局指令为空**：`Settings → Agent → Instructions` 建议留空。DSH / Claude Code / Codex 每次都会在请求里自带完整的系统提示词与项目规范；如果 Capy 云端又叠加了一套全局指令或风格要求，既白耗输入 tokens，也容易和客户端提示词互相冲突，拉低工具调用和遵循规范的准确率。
4. **精简云端技能**：`Settings → Agent → Skills` 停用不需要云端注入的技能，避免和客户端本地技能体系重复或冲突。
5. **隐藏不用的付费模型 & 核对 Git 署名**：
   - 在 `Settings → Models` 关闭不打算使用的付费模型开关（同时在 Magpie 侧用 `magpie provider models capy ...` 只暴露免费模型），避免误选扣费；
   - 如不希望经 bash 桥接执行的 `git commit` 自动附带 `Co-authored-by: capy-ai[bot]`，可核对 `Settings → Agent → Git & pull requests`，或在 Magpie 侧设置环境变量 `MAGPIE_CAPY_STRIP_COAUTHOR_GUARD=1`。
6. **配合客户端推理档位**：日常编码推荐把客户端推理档固定在 **`high`**（速度与工具参数准确性的最佳平衡）；不要设为 `none`（关闭思考后工具 JSON 稳定性会明显下降）；高难度排错/设计任务再临时切 `max`。

### 网络与代理要点

- 在代理客户端给 `*.capy.ai` 配一条固定到**同一个支持地区节点**的规则，不要用负载均衡/自动跨国跳节点组。
- 插件检测到 `MAGPIE_CAPY_PROXY` 或系统 `HTTP_PROXY`/`HTTPS_PROXY` 时，HTTP、WebSocket 与浏览器登录都走同一代理。
- 保持 `maxConcurrency: 2`，不要并发轰炸免费模型（官方对广告模型有并发槽位，超并发会排队）。

## 环境变量与常用选项

| 变量 | 默认 | 说明 |
|---|---|---|
| `MAGPIE_CAPY_PROVIDER_ID` | `capy` | 覆盖 provider id |
| `MAGPIE_CAPY_PROJECT_ID` | — | 固定项目 id；设置后 `createJam` 走 `POST /app/orgs/{orgId}/projects/{projectId}/jams`，不设时按 `x-magpie-work-dir` 自动匹配 |
| `MAGPIE_CAPY_DEVICE_ID` | — | 固定 `createJam` 的 `deviceId`（`device_...`）；指向非本插件拥有的设备时不再连接自己的无头设备 |
| `MAGPIE_CAPY_WORKSPACE` | — | 固定工作区：`linked:<绝对目录>`、`worktree[:repo1,repo2]` 或 JSON；不设时自动匹配 `linked`，匹配不到才用 `{ kind: "worktree" }` |
| `MAGPIE_CAPY_PROMPT_VARIANT` | `auto` | `auto`/`default` 不发 variant；`minimal` 显式尝试，遇 403 回退为不带 variant 并记住该账号 |
| `MAGPIE_CAPY_NATIVE_TOOL_BRIDGE` | `1` | 原生工具桥主轨；`0` 回退旧 JSON 信封提示词模式。实时通道已配置但暂不可用时返回可重试错误，不静默降级（`MAGPIE_CAPY_REALTIME=0` 整体关闭时才走旧信封） |
| `MAGPIE_CAPY_REALTIME` | `1` | `0` 关闭 realtime WS 加速（线程复用也依赖实时通道） |
| `MAGPIE_CAPY_THREAD_REUSE` | `1` | 多轮线程复用；`0` 关闭 |
| `MAGPIE_CAPY_THREAD_PERSIST` | `1` | 跨重启持久化线程与 `previous_response_id` 映射；`0` 仅内存 |
| `MAGPIE_CAPY_STORE` | `auto` | `auto` 随宿主选择线程存储（Magpie Bun 默认 SQLite，Node 22 默认 JSON）。`sqlite` 启用内置 SQLite WAL，`file` 使用旧版 JSON 文件 |
| `MAGPIE_CAPY_THREAD_TTL_MS` | `21600000`（6h） | 复用条目保留时长 |
| `MAGPIE_CAPY_THREAD_MAX` | `256` | 复用条目最多条数 |
| `MAGPIE_CAPY_COMPACTION_SWITCH` | `auto` | 配合 Magpie 布尔插件选项「压缩后自动切换短线程」`compaction-switch`（默认开启，对应 `auto`/`off`），环境变量优先并支持全部三档：`auto` 识别标准摘要头，`always` 也接受首条被替换且非系统消息数未增加的自定义历史，`off` 关闭自动切换。三种模式均保留 DSH 桥接票据核验 |
| `MAGPIE_CAPY_COMPACTION_BRIDGE` | `0` | 设为 `1`（或在 Magpie 插件选项里打开「启用 DSH 压缩桥接」`compaction-bridge`，支持运行期热开/热关）启用本机鉴权压缩桥接服务端，配合发送端登记摘要并提交检查点，核验通过后切换到短线程 |
| `MAGPIE_CAPY_REUSE_ON_COMPACTION` | `1` | 允许有标识的会话在历史变化时核对末尾回合。`0` 关闭该路径，普通失配请求可用完整历史新建线程 |
| `MAGPIE_CAPY_CONTEXT_WARN_RATIO` | 未设置 | 设置正数后启用预警，达到窗口比例时记录 `context_usage_warning`。启用轮换且未指定比例时按 `0.8` 计算 |
| `MAGPIE_CAPY_CONTEXT_WARN_TOKENS` | — | 覆盖 warn 的绝对 token 阈值 |
| `MAGPIE_CAPY_CONTEXT_ROTATE` | `0` | `1` 时启用 Capy context-usage 阈值轮换：优先 `compactAtTokens`，缺失时用 `windowTokens * ratio`；默认不轮换 |
| `MAGPIE_CAPY_CONTEXT_ROTATE_TOKENS` | — | 设置绝对 `usedTokens` 轮换阈值；大于 0 时优先于服务端阈值，即使 `CONTEXT_ROTATE=0` 也启用 |
| `MAGPIE_CAPY_CONTEXT_ROTATE_RATIO` | `0.95` | 服务端未返回 `compactAtTokens` 时使用的 `windowTokens` 比例 |
| `MAGPIE_CAPY_CONTEXT_ROTATE_COOLDOWN_MS` | `60000` | 同一映射成功轮换后的最短冷却时长 |
| `MAGPIE_CAPY_TOOL_WAIT_MS` | `600000`（10 分钟） | 工具桥等待客户端回传结果的单调用截止时限；部分超时只结算到期调用，其余并行工具继续等待（全部超时才关闭会话桥） |
| `MAGPIE_CAPY_MCP_RESULT_MAX_CHARS` | `120000` | `mcp_call` 单条结果的原文保留预算，最小 200 个 UTF-16 码元，省略说明另计 |
| `MAGPIE_CAPY_STRIP_COAUTHOR_GUARD` | `0` | 设为 `1`/`true`/`on` 时剥离 Capy 云端给 bash 命令前置的 git co-author guard（`__capy_co_author=…` 到 `unset __capy_co_author`）；命令更干净，但经桥接执行的 `git commit` 不再自动追加 `Co-authored-by: capy-ai[bot]` 尾注。默认保留，忠实还原 Capy 行为 |
| `MAGPIE_CAPY_DEVICE_OFFLINE_GRACE_MS` | `30000` | 设备离线且实时流静默超过该时长后中止请求（避免云端挂起时无限等待） |
| `MAGPIE_CAPY_PREWARM_DEVICE` | `1` | 登录/刷新/模型列表时后台预热无头设备隧道；`0` 关闭 |
| `MAGPIE_CAPY_PROXY` | 系统代理 | 指定代理 URL；`off`/`false`/`none` 强制直连 |
| `MAGPIE_CAPY_PROXY_FALLBACK` | — | 设为 `direct` 时允许代理不可用后退回直连（默认 fail-closed，防出口 IP 错位） |
| `MAGPIE_CAPY_MACHINE_TOOLS` | `files` | 无头设备的原生机器工具：`off` 全禁；`files` 仅文件类（`worktree_ensure`、`worktree_list`、`read`、`file_read`、`write`、`edit`、`file_write`）；`full` 才额外允许设备直接执行 `bash`（不推荐）。客户端经工具桥执行命令不受影响 |
| `MAGPIE_CAPY_MAX_REQUEST_MB` | `64` | 请求体大小上限（MiB，最小 1），含 base64 图片的长会话需要更大值 |
| `MAGPIE_CAPY_STATE_DIR` | `%LOCALAPPDATA%\magpie-capy-desktop` | 状态目录（线程映射、工具表、调用防重摘要、模型快照、设备凭据、版本缓存） |
| `MAGPIE_CAPY_DEVICE_NAME` | 主机名 | 无头设备显示名 |
| `MAGPIE_CAPY_WORKTREE_BASE` | `~/.capy/worktrees` | 无头设备 worktree 根目录 |
| `MAGPIE_CAPY_BROWSER` | 自动查找 | 浏览器登录使用的浏览器可执行文件 |
| `MAGPIE_CAPY_BASH` | `bash` | `bash` 机器工具使用的 shell |

实现细节、协议字段与逆向结论见 [docs/internals.md](./docs/internals.md)。

## 常见问题

- **工具回填后熔断或断流**。保留原对话和工作目录，追加一个具体问题。若插件已记下整批结果的本地结算记录，前文和工具回声能核对，原线程空闲或已失败且没有待办，就只发送新问题及其附件。即使插件重载过，也可以用仍有效的记录恢复。首轮只答文字，收到完整答复后可再使用工具。旧版可能缺少记录。若提示已尝试发送或保存失败，请先核对原会话和操作结果，避免重复提交。
- **400 提示「工具调用已超时」**。插件停止等待后才收到结果。提示中的 600 秒（600000 毫秒）是默认等待上限，包含审批、执行和结果传输时间。先检查目标文件、输出和进程。仍在运行就等待完成，已经完成就用新消息说明进度和剩余任务，不要重发旧结果或重复执行命令。后续长任务可拆分，或提前调大 `MAGPIE_CAPY_TOOL_WAIT_MS`，单位为毫秒。
- **超时后在原对话继续**。保留工作目录和对话历史，在 DSH 追加具体问题，例如“请说明上次进行到哪里，哪些结果还需要核实”。如果前文一致，原插件实例能确认整批调用均已超时、没有其他待办，且原线程空闲或已失败，就只向原线程发送新问题及其附件。只收到旧结果或快照时仍会拒绝。
- **前文有变化时自动恢复**。如果客户端带回了完整历史、旧工具批次和新问题，插件能核对会话、工作目录和批次，且原线程没有在途冲突，就会在同一 DSH 对话下尝试新建 Capy 线程。恢复首轮只回答文字，保留先前背景，排除未确认的那批调用和结果。收到完整答复后，可继续提问和使用工具。**旧操作可能已生效**，再次写入或运行命令前请先核实文件、输出或进程状态。
- 如果旧工具批次前多了一条独立的 DSH 时间提醒，插件会尝试核对去掉提醒后的完整前文。核对通过才继续恢复检查。带其他正文或附件的消息不会按单独的时间提醒跳过。DSH 中的原始历史保持不变。
- **仍提示 400「前文与原会话记录不符」**。旧版记录可能缺少核对依据。若已尝试创建但无法确认结果，插件也不会自动再建。反复发送“继续”无法补齐证据。可从故障前最后一条完整答复选择「在新对话中分支」，或新建对话，用 `@` 引用原对话并重述目标。引用只提供部分背景，请补充已核实的进度，不要重发旧工具结果。
- **400 只提示「当前连接无法确认结果」**。插件重载、调用记录失效、编号不匹配或重复回传都可能导致这个错误。只有原工具桥还能查到对应的超时记录时，才会明确写出超时和等待上限。请先核对执行状态，再决定下一步。
- **400 提示历史冲突或引用过期**。只发“继续”可能仍带着冲突的历史。请恢复原对话，把修改作为新消息发送，或另开会话补充必要背景。使用 Responses 接口时，去掉失效的 `previous_response_id`，带上完整历史和新问题。
- **429 请求受限**。上游给出等待时间时，错误提示会显示至少要等多少秒。没有明确时间时请稍后再试，并减少并发和连续提交。
- **会话忙、离线或状态不明**。请按错误提示等待本地请求结束、远端运行完成或设备重连。状态探测最多读取 3 次，共用 6 秒预算。遇到限流请遵守服务端退避提示，避免连续重发。
- **提示「会话正在等待处理」**。请先检查是否有待确认的操作。插件只在持有当前会话锁、上游明确没有人工请求且没有工具桥上下文或挂起调用时尝试恢复后台等待。若仍有工具正在执行，请先核对执行结果，避免重复操作。
- **403 `region_unsupported` / 地区拒绝**：出口 IP 不在 Capy 广告模型放行名单（包括 HTTP 200 但正文是固定地区拒绝句的情况，插件会拦截并转成 403）。换到支持国家的固定节点再试。
- **`max_tokens` 不严格等于 token 数**：Capy 线程协议由平台控制输出预算，`max_tokens`/`max_completion_tokens`/`max_output_tokens` 由插件按估算 token 本地截断（`finish_reason: "length"` / Responses `incomplete`）；非默认采样参数（`temperature`/`top_p`/`n>1` 等）明确返回 400，不静默忽略。
- **长会话超过 100 万字符**。新线程优先给本轮首条问题、最近消息和指令留出空间。过长的系统内容和指令也可能只保留头尾。复用时只发增量，超长增量同样会裁剪并提示省略。裁剪会丢失细节，无法缩短 Capy 已保存的历史。涉及写操作时，请先核对文件和执行结果。
- **可选线程轮换默认关闭**。设置正数 `MAGPIE_CAPY_CONTEXT_ROTATE_TOKENS` 可单独启用绝对阈值。设 `MAGPIE_CAPY_CONTEXT_ROTATE=1` 则优先使用服务端阈值，缺失时按窗口的 95% 计算。要完全关闭，请同时清除绝对阈值。
- **哪些会话会轮换**。达到阈值后，只有旧线程空闲或失败、没有挂起工具、历史足够完整且上轮回复核对通过时才切换。增量、历史整理、回复被改写、带附件、需要裁剪或旧缓存缺少核对依据时推迟轮换。成功切换后，即使冷却到期，也要先在后续预检中读到低于阈值的占用，再次达到阈值才会轮换。
- **切换后如何续聊**。轮换要等新线程正常答复或首次交付需要回填的工具才生效。轮换后请使用最新的响应 ID，旧 ID 失效。编辑分叉和工具超时后创建的恢复分支会保留旧 ID，旧 ID 仍对应原线程。
- **切换失败**。如果候选线程已被其他会话使用，或新响应 ID 已归属其他会话，插件会停止切换并保留原映射。创建、首轮执行或保存失败时也不会自动重发。若已经看到部分输出，请先核对操作结果。
- **`AccountSuspended`**：账号被 Capy 暂停（Clerk 登录可能仍有效，App 接口返回 403）；插件会退避 60 秒不再反复配对，请到 capy.ai 查看或申诉。
- **广告模型返回 403 `ads_not_loaded`「Ads pay for this free model… has not loaded them for your recent messages」**：Capy 要求该线程最近消息的广告已被官方客户端加载。按提示用官方 Capy 网页或桌面端打开这条线程、看到广告卡片后再试，或改用非广告模型（如 `particle/particle-1`）。插件把该错误映射为 403 `ads_not_loaded`（不可重试，避免 Magpie 对同一线程反复重试），并在广告模型的复用线程发新消息前尝试 `GET /app/orgs/{org}/jams/{jam}/ad` 预检（日志 `thread_ad_preflight`，失败不阻断发送）。
- **设备掉线后请求很快报错**：插件会自动重连无头设备；若设备确认离线且流静默超过 30 秒，会用明确错误结束本次请求（日志有 `capy device tunnel closed` / `device_tunnel_reconnected` / `heartbeat timeout`），不会再挂到用户手动取消。
- **额度页显示「余额 0% (未返回余额 · 免费模型可用)」**：正常。Capy 对纯免费/广告模型账号的 `/usage/balance` 返回全空金额字段（`remainingDollars:null` 等），并非余额耗尽；「无头设备」只是连接状态，不显示百分比。
- **新解锁的客户端工具没有出现在 Capy 工具表里**。可用 `capy_bridge_call`（`tools.<serverKey>.capyBridgeCall`）按名调用或通过 `describe:true` 查参数，无需等待下次同步。
- **DSH 的 bcdp 初始 `backend=none` / `available:false`**：只是受管浏览器还没启动；第一次 `bcdp_navigate` 会自动拉起，无需手动激活通道。
- **DSH 压缩桥接（可选，默认未安装）**：配合 `MAGPIE_CAPY_COMPACTION_BRIDGE=1` 使用。运行 `node scripts/setup-dsh-compaction-bridge.mjs` 会在 `~/.dsh/cordis.patch.yml` 写入独立标记块并生成 `~/.dsh/capybridge-compaction-bridge.cjs`（零外部依赖），在手动 `/compact`、自动压力与上下文溢出压缩时向本机环回接收端登记摘要并在核验替换后提交检查点；`--uninstall` 仅移除本插件标记块与助手文件，重启 DSH 生效。可用 `DSH_HOME`（默认 `~/.dsh`）覆盖目录。
  - 卸载会保留原有空文件、BOM、空白和标记块外的新增内容。只有安装时新建且移除标记块后完全为空的补丁文件才会删除。旧版未记录文件来源时会保留文件。
- **DSH MCP 想按需装载（可选）**：`node scripts/setup-dsh-mcp-on-demand.mjs` 会在 `~/.dsh/cordis.patch.yml` 写标记块并生成 `~/.dsh/mcp-on-demand-patch.cjs`，把 profile `cordis.patch.yml` 里 Magpie 托管的 `magpie-mcp-*` 条目改为 `toolLoading: "on-demand"`（只常驻 `load_tools`）；`--uninstall` 移除标记块与助手文件，重启 DSH 生效。可用 `DSH_HOME`（默认 `~/.dsh`）与 `DSH_MCP_PROFILE`（默认 `desktop`）覆盖路径。

## 状态与日志在哪里

- **源码**：本仓库。Magpie 直接加载 `D:\Development\magpie-capy-plus`（GitHub 安装的副本则在 Magpie 的插件目录），不会把源码复制到状态目录。
- **运行状态** `%LOCALAPPDATA%\magpie-capy-desktop`（可用 `MAGPIE_CAPY_STATE_DIR` 覆盖）：
  - `conversations.sqlite` 保存 SQLite 模式的线程复用与 `previous_response_id` 映射。运行时可能同时出现 `conversations.sqlite-wal` 和 `conversations.sqlite-shm`，请勿单独删除。
  - `threads-<account>-<hash>.json` 是文件模式的账户快照，也是 SQLite 首次导入的数据来源。
  - `client-tools.json`：最近一次客户端工具表
  - `compaction-bridge.json` 仅在本机压缩桥接服务启动成功后写入，含临时访问令牌，**不要分享或粘贴到日志**。
  - `invocation-ledger.json` 保存工具调用防重摘要，不含原始编号、参数、结果或认证资料。写入时会短暂出现同名的 `.lock` 目录。
  - `model-catalog.json`：最近一次成功合并的模型目录快照
  - `headless-<account>.json`：无头设备凭据（Windows 下 token 为 DPAPI 加密的 `tokenCiphertext`）
  - `desktop-version.json`：最近一次探测成功的桌面端版本
  - `empty-framework-instruction.md`：框架文件读取短路用的 0 字节文件
  - 删掉会丢复用缓存与设备配对，**不要外发**。
- **日志** `%LOCALAPPDATA%\Magpie\logs\app.log`：每行一个 JSON，`plugin` 为 `"capy"`。常用事件名：`mcp_sync_bridged`、`reuse_continue`、`reuse_compaction_reconciled`、`reuse_invalid`、`reuse_probe`、`reuse_busy`、`thread_ad_preflight`、`bootstrap_probe_short_circuited`、`framework_read_short_circuited`、`device_tunnel_reconnected`、`device_stall_aborted`、`owned_jam_cleaned`、`machine_audit`、`proxy_enabled`，以及告警 `capy device tunnel closed`、`capy device tunnel heartbeat timeout`、`capy account suspended; backing off`。

## 已知限制（代码现状，与直觉可能不同）

- **DSH 更新记忆快照**。启用历史对账时，DSH 撤下旧记忆、随追问附上新记忆和运行环境更新后，插件会核对其余前文、工具结果、上次答复和工作目录。能唯一确认分支时，按原顺序向原线程发送本轮问题和更新。原线程消失或工具仍在执行时会停止投递。若旧记录缺少校验依据、混有多条无法区分的问题或目录不符，仍可能返回 400。可在原目录核对最近答复，必要时在新对话中引用原会话并重述目标，先确认已有操作的结果。
- **DSH 压缩**。DSH 历史缩短后，若未触发短线程切换而在原线程接续，Capy 仍可能保留旧上下文。手动压缩可能在替换后保存失败，自动压缩也可能在复测时仍超出阈值。压缩后如果上一问没有明确答复，直接重试或追加问题都可能再次带上上一问。涉及写入等操作时，请先核实执行结果。
- [压缩离线回放](docs/internals.md#82-dsh-压缩协议离线回放)已用模拟线程验证摘要隔离、切换后追问、新工具回填、跨实例创建防重和纯文本再次压缩。切换失败时，回放能区分同轮自动重试和下一轮新问题。若已有部分正文或工具片段，回放会停止恢复。这些回放中的跨实例防重与失败恢复仅供离线验证。实际网关转发与 Capy 上下文占用仍待验证。
- **多个插件实例同时运行**。共享状态目录时，请统一插件版本和存储后端，以便各实例核对同一份会话记录，避免旧快照覆盖更新的对话。发现目标记录冲突时，普通续聊可能被停止。请先核对最近一次答复，避免多个实例同时操作同一会话。此保护不保证多个实例能接管彼此的工具。
- **工具执行期间重载插件**。设备断线后，只要原工具桥仍在，客户端就能回传结果。切换宿主、工具超时或取消后，裸回填旧工具结果仍会被拒收（400）并提示“工具可能已执行”，插件不会把旧结果当新消息发送，也不会跨宿主接管原桥。若旧宿主已正常退出或终止、原线程已空闲/失败，用户在原对话核实进度后追加**具体新问题**（非纯提醒/快照），插件可自动在隔离分支上以首轮纯文字恢复对话（跳过未确认的工具批次并提示核实），随后即可正常继续追问与调用工具。长 DSH 会话期间仍建议关闭 Magpie 中无关 npm 插件的后台自动更新，减少共享宿主频繁重启。
- **工具请求重发**。同一账号、组织、设备和会话内，编号、工具和参数一致时可等待原调用或取回本进程的缓存结果。相同编号对应不同内容会报冲突。省略会话的查询和取消若命中多个会话，即使分属不同进程也会报冲突。
- **工具结果未知**。供重复请求和查询使用的结果正文只在内存保存，合计最多 32 MiB。重启后只剩摘要、其他进程正在写入或无法安全登记新调用时，插件会返回结果未知并停止本次执行。请先检查文件或进程状态，避免重复操作。
- **内部长输出**。能核对原调用和返回文本时，Capy 的 `~/.capy/tool-outputs` 转存留在内存（支持相对路径、临时 worktree 路径与 Windows 下展开后的本机用户主目录路径回读，以及真机 26 位 ULID 源与带序号/命令成功尾注格式）。文件工具可分页读取，命令行和其他进程看不到这些虚拟文件。单份限 8 MiB，最多 64 份、合计 16 MiB，空闲 30 分钟后失效。重启或淘汰后无法恢复正文。
- **重复输出与重试**。带序号的转存若无法核对调用编号，又要把已返回的长篇重复命令输出再次交给客户端，插件会明确报告未写入。请使用已有结果，必要时分段只读核对。其他无法确认归属的文件仍按普通文件处理，可能在工作目录下创建 `~`。插件不会清理已有目录。若提示仍在等待下一批工具结果，请先检查前一条回复是否中断，避免重发旧结果或重跑命令。
- **防重期限**。内存结果和磁盘摘要各保留最多 256 条、30 分钟。摘要满时优先淘汰最早完成的记录，全部在途时暂停接收新编号。缺少编号、摘要到期或被淘汰、状态路径只能使用内存时，无法保证跨进程防重。请避免不同版本的插件同时写入同一状态目录。
- **新工具通知需要 MCP 文本结果**。如果同步后一直只有命令、文件或图片结果，本轮不会单独推送通知。
- **routing 免费发现的 `-ads` 模型**由插件合成推理档 `["none","low","high","max"]`，不是从接口读取；`VERIFIED_INPUT_CAPABILITIES` 只对 `deepseek/deepseek-v4.1-flash-1214-ads` 与 `deepseek/deepseek-v4.1-flash-ads` 标注图片输入。
- **Capy 内置工具通知超限**。同一次实时响应里，不同名称的通知合并计数。主轨跳过 `execute` 和可桥接工具的通知，在第 6 次计入时结束本轮答复并尝试中断线程。提示会列出累计次数、最后一项及其同名次数。即使中断请求成功，也请先核实操作结果，避免重复执行。
- **出现 `web_fetch` 或 `web_search` 提示时**，通知次数无法证明网页请求已执行，也不能据此判断客户端权限。插件不会把通知再发给 DSH。若本轮已声明并允许使用同名工具，核实仍需操作后，可告诉模型“请通过 MCP 调用客户端的 `web_fetch`，也可用 `capy_bridge_call` 指定 `web_fetch`”。
- **无会话标识时的复用限制**。相同客户端、相同目录或均缺少目录、相同首问与完全相同的历史仍可能无法区分。请为并行任务提供不同的会话或子代理标识。升级后，旧缓存缺少目录和历史核对信息时，无标识请求可能首次重建线程。
- **可选压缩桥接**。当前提供 [CapyBridge 接收端](docs/internals.md#83-本机压缩桥接与短线程切换阶段-15c)（`MAGPIE_CAPY_COMPACTION_BRIDGE=1` 或 Magpie 插件选项 `compaction-bridge`，默认关闭）与可选 DSH Cordis 发送端安装脚本 `scripts/setup-dsh-compaction-bridge.mjs`（默认未安装）。桥接不可用、超时或遇到无法可靠投影的工具图片消息时自动放行，不影响 DSH 原本压缩；服务启动失败时普通聊天仍可用。只有已登记且匹配的摘要才会隔离，正文中的“摘要”或 `/compact` 不会触发分流。短线程切换成功后请使用最新响应 ID。防重记录仅在当前实例内保留 5 分钟，创建结果不明时请先核实执行状态。15C 环回服务端与 Capy 云端真实 `usedTokens` 下降已完成真机实测；DSH 桌面端界面交互与提示呈现仍建议结合实际使用核对。
- **`MAGPIE_CAPY_REALTIME=0`** 会同时关闭线程复用与原生工具桥主轨（回退旧 JSON 信封）。

## 开发与验证

```bash
node scripts/check.mjs .        # 品牌/元数据门禁（9 项）+ 全量语义测试（当前 2615 项）
node --test tests/*.test.mjs    # 只跑测试
node scripts/privacy-scan.mjs   # 提交前凭据/隐私扫描（当前 0 处）
npm pack --dry-run              # 打包面预演
```

- 修 bug 必须附回归测试；提交前 `node scripts/check.mjs .` 与 `node scripts/privacy-scan.mjs` 都要通过。
- 版本发布：把 `package.json` 的 `version` 与 `CHANGELOG.md` 的 `## x.y.z` 对应，推 `vX.Y.Z` tag 后 GitHub Actions 的 `release.yml` 会校验版本/祖先/测试、从 CHANGELOG 抽正文建 Release；**npm 发布默认关闭**，只有仓库变量 `ENABLE_NPM_PUBLISH=true` 时才执行（`scripts/publish-npm.mjs` 发布时临时把包名换成 `PUBLISH_AS`，结束恢复）。
- 不要提交 `plugin-auth.json`、Cookie、Clerk JWT、`capy_` API Key、`capyd_` 设备令牌或含这些的日志截图。Issue 请附：Magpie 版本、插件 tag/commit、模型 ID、脱敏报错文本、复现步骤、代理出口国家。
- 维护约定与代码红线见 [AGENTS.md](./AGENTS.md)；协议与实现细节见 [docs/internals.md](./docs/internals.md)。

## 参考源与许可

- 上游主体：[wengchengjian/magpie-capy-desktop](https://github.com/wengchengjian/magpie-capy-desktop)（MIT，0.3.18）——本仓库在其基础上二次开发，保留原 MIT LICENSE 与 NOTICE。
- 协议与工程参考：`baiz329/magpie-capy-server`、`haohaomin/capy2api-go`、`pingmike2/capy-magpie`、`B1NXiN/Capy-Proxy`、`ThanatosXingYu/Capy2Api` 等（完整列表与许可见 [NOTICE.md](./NOTICE.md) 与 [docs/internals.md](./docs/internals.md) §13）。

本仓库新增代码以 **MIT** 许可发布；使用本插件即表示你理解逆向接口与 Capy 服务条款带来的账号风险。
