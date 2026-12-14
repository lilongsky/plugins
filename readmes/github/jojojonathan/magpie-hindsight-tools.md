# magpie-hindsight-tools

给 Hindsight 的工具轮次补上它不发的 `tools` 声明，让 magpie 把模型写进正文的工具调用还原成真正的 `tool_calls`。

一个 magpie 网关中间件：单文件，零依赖，只对 Hindsight 的请求生效。

## 解决什么问题

Hindsight 的 reflect 让模型调用工具的方式是：把函数说明写进系统提示，要求模型按 JSON Schema 回复。它从不发 `tools`，因为原生工具调用不是它支持的每一家提供商都可靠。

DeepSeek 被要求“调用函数”时，偶尔会按自己的习惯把调用写成 DSML 标记文本：

```
<｜DSML｜ calls>
<｜DSML｜ invoke name="recall">
<｜DSML｜ parameter name="query" string="true">…</｜DSML｜ parameter>
…
```

这条链路上三方各差一步：

- **两个订阅插件**（WorkBuddy、Trae）把请求翻译成厂商协议时不读 `response_format`，所以 Hindsight 发的 `json_object` 约束到不了模型。
- **magpie** 本来会把写进正文的调用还原成真正的 `tool_calls`（`internal/gateway/textcalls.go`），但只在请求带了 `tools` 时才做。
- **Hindsight** 只认 JSON 文本和真正的 `tool_calls`，不认这段文本，于是丢弃回复、整轮重发。

## 怎么工作

中间件只处理 `agent=hindsight` 的 Chat 请求，且只动工具轮次。函数定义不内置，全部从请求里读：

- **函数长什么样**：系统提示末尾 `## Functions` 后面那段 JSON，就是 Hindsight 自己声明的名称、描述和参数。
- **这一轮允许调哪些**：

| 轮次 | 怎么认出来 | 给哪些函数 |
|---|---|---|
| 自由轮次（模型自己挑下一步） | 请求末尾附的 schema，`properties.call.anyOf[].properties.name.enum`，在提示文本或 `response_format` 里 | schema 点名的函数 |
| 具名轮次（强制调某个函数） | 请求里的 ``Call `X` now`` | 只有 `X` |
| 收尾轮次（要最终答案） | 请求里的 ``Stop retrieving. Call the `done` tool`` | 只有 `done` |
| 其它调用（生成检索词、整理、写入等） | 没有函数列表，或对不上以上三种 | 不动 |

自由轮次读不到 schema 时，退回“声明的函数去掉 `done`”。Hindsight 为了让提示前缀可缓存，每一轮都在系统提示里声明全部函数（包括 `done`），但检索轮次不一定允许调它，所以不能照搬声明的列表。

补上 `tools` 之后，模型的回复有两种形态，Hindsight 都接得住：

- 照旧回 JSON 文本，和现在一样；
- 回真正的 `tool_calls`，Hindsight 的 `native_call_reply` 专门读这种回复。

模型仍然把调用写进正文时，由 magpie 还原。中间件不设 `tool_choice`。

## 安装

仓库公开，并打上了 `magpie-plugin` 话题。magpie 的 Discover 页会把这类仓库列在「Unofficial, on GitHub」区，卡片上直接装；`magpie plugin add github:jojojonathan/magpie-hindsight-tools` 和卡片等价。

**先确认你的 magpie 能不能装 GitHub 源**（2026-12-14 实测的两处限制）：

- magpie 的镜像里必须带 `git`。不带时 bun 会报 `error: "git" is not installed`，安装直接失败。官方镜像（0.1.5560）就没有。
- magpie 所在机器要能访问 `github.com` 的 git 端点。有的网络只通 `api.github.com` 和 `codeload`，git 克隆仍然超时。
- Discover 的 GitHub 卡片还要能读 `raw.githubusercontent.com` 上的 `package.json`，读不到时卡片不显示。

打成 `.tgz` 再 `magpie plugin add <tgz>` 也不行：middleware-only 的包（没有 `main`、没有 `exports`）会被当成 OpenCode 插件加载，报 `exports no OpenCode plugin function`（2026-12-14 实测）。按名字安装只有两条路走得通：包在 npm 上，或者包属于 `@magpie-community/` scope 并进了社区仓库的 `dist` 分支。

以上都不满足时，就用下面的拷贝方式，效果一样：

```sh
docker cp hindsight-tools.middleware.js magpie:/config/hindsight-tools.middleware.js
docker exec magpie magpie plugin add /config/hindsight-tools.middleware.js
docker exec magpie magpie plugin     # 应列出它：gateway middleware  onRequest
```

用 GitHub 源安装时，装完最多一秒生效，不用重启。

- **更新**：`magpie plugin update` 会按仓库最新的 commit 重新装（GitHub 源）。
- **开关**：`magpie plugin off <spec>`，`on` 恢复，`rm` 删除。
- **选项**：`magpie plugin options <spec> '<json>'`，传 `off` 清除。

`<spec>` 就是安装时用的那个：`github:jojojonathan/magpie-hindsight-tools`，或拷贝方式里的文件路径。

## 选项

都写在 plugins.json 里这个插件的 `options` 下，不设就用默认值：

| 选项 | 默认 | 说明 |
|---|---|---|
| `agents` | `["hindsight"]` | 对哪些 magpie agent 生效，按 agent id |
| `debug` | `false` | 为 `true` 时每改一个请求往网关日志写一行 |
| `markers.free` | `Decide your next step: call exactly ONE of` | 自由轮次请求里的措辞 |
| `markers.closing` | ``Stop retrieving. Call the `done` tool`` | 收尾轮次请求里的措辞 |
| `markers.named` | ``Call `{name}` now`` | 具名轮次请求里的措辞，`{name}` 是函数名 |
| `markers.declarations` | `## Functions\n\nYou act by calling these functions:\n\n` | 系统提示里函数列表的标题 |

选项写错了形状时按默认值处理，不会让请求出错。

## 怎么确认它生效

1. **加载**：`docker exec magpie magpie plugin` 里它显示 `gateway middleware  onRequest`，没有加载错误。
2. **命中**：临时打开 `debug`，reflect 跑的时候网关日志里会出现 `hindsight-tools: free turn, offering …` 这样的行。
3. **效果**：hindsight 日志里不再出现内容是 DSML 文本的解析失败：

   ```sh
   docker logs hindsight --since 24h 2>&1 | grep -A3 'JSON parse error' | grep -c DSML
   ```

## 验证情况

2026-12-14 做了三层验证，前两层都过了：

- **单测**：29 个，`npm test`。覆盖三种轮次、schema 的四个位置、agent 过滤、选项、畸形请求和 1 MB 长消息的耗时。
- **一次性网关**：用与线上同版本的 magpie 镜像（0.1.5560）另起一个容器，上游换成固定返回“写进正文的调用”的假服务：

  | 请求 | 没装中间件 | 装了中间件 |
  |---|---|---|
  | 自由轮次，上游回 DSML 文本 | 文本原样穿过 | 上游收到 3 个 `tools`，网关回 `tool_calls: recall` |
  | 具名轮次 | — | 上游只收到 `search_observations`，回 `tool_calls: search_observations` |
  | 收尾轮次，上游回 Hermes 格式文本 | 文本原样穿过 | 上游只收到 `done`，回 `tool_calls: done` |
  | 同样的请求，调用方不是 hindsight | — | 不动，文本原样穿过 |

- **Hindsight 侧**：线上容器里 `tools_via_schema.py` 的校验和与 v1.3.2 源码一致；把网关回的那三种 `tool_calls` 交给 `native_call_reply`，读出的都是正确的 `{"call": {"name", "arguments"}}`。

**没有验证的部分：**

- **真实上游拿到 `tools` 之后的表现。** WorkBuddy、WorkBuddy AI、Trae CN 这三家的模型是改走原生工具调用，还是照旧回 JSON 文本，没有测过。这要花真实账号的额度，需要单独做。
- **插件型 provider 上的还原。** 一次性网关用的是 magpie 内置的 OpenAI 兼容 provider。magpie 自己的测试 `TestPluginTextWrittenCall` 覆盖了插件型 provider，但我只读了那个测试，没有跑。
- **线上的安装步骤。** 验证时中间件文件是只读挂载进一次性容器的另一个路径；`docker cp` 到数据卷再登记这一串没有实际走过。
- **对 reflect 耗时的影响**，以及装到线上网关之后的实际效果。

## 限制

- **依赖 Hindsight 的措辞。** Hindsight 升级后如果改了请求里的措辞或函数列表的标题，中间件会认不出工具轮次，表现为不动任何请求。升级后用 `debug` 看一眼还有没有命中。
- **只管 Chat API。** Hindsight 走的是 `/v1/chat/completions`；Responses、Messages 等不处理。
- **只解决 DSML 这一类。** 模型回 JSON 时多带尾巴、写到一半断掉、含控制字符，这几类不归它管。
- **不设 `tool_choice`。** 模型一次回多个调用时，Hindsight 只读第一个。

## 开发

```sh
npm test        # node --test，需要 Node 18 及以上（只在 24 上跑过）
```

中间件跑在 magpie 自带的 JS 引擎（moejs）里，不是 Bun 也不是 Node：

- 只能用标准 JavaScript。没有 `fetch`、定时器和 Node API。
- 只能 `import` 插件内的相对路径，所以这个文件必须自包含。
- 一个钩子最多 250 毫秒。

Hindsight 改了措辞时，改 `DEFAULTS.markers` 和 `test/fixtures.mjs`。对照的源码在 hindsight 仓库里：

- `hindsight-api-slim/hindsight_api/engine/reflect/tools_schema.py`：函数定义
- `…/providers/tools_via_schema.py`：函数声明、自由轮次的 schema、`native_call_reply`
- `…/engine/reflect/prompts.py`：收尾轮次的请求（`build_done_request_prompt`）

magpie 这边看 `internal/gateway/textcalls.go` 和 `docs/subsystems/gateway-middleware.md`。

---

Gives Hindsight's tool turns the `tools` declaration Hindsight doesn't send. Hindsight describes its functions in the prompt and asks for a JSON reply, so a DeepSeek now and then writes the call as DSML markup in plain text; magpie already turns a call written into the text into a real one, but only for a request that offered tools. The middleware reads the functions from the request itself (the system prompt's list, and the ones the turn allows from its schema), offers them as `tools` for Hindsight's tool turns alone, and sets no `tool_choice`. A single file, no dependencies: `magpie plugin add hindsight-tools.middleware.js`.
