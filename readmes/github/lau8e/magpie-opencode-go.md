# OpenCode Go for Magpie

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

用 OpenCode Go 订阅在 Magpie 中调用编程模型，查看 **5 小时、每周、每月** 三个窗口的已用比例和重置时间。

[在 Magpie 中打开插件](https://usemagpie.ai/p/github/lau8e/magpie-opencode-go) · [OpenCode Go 官方说明](https://opencode.ai/docs/console/go/) · [报告问题](https://github.com/lau8e/magpie-opencode-go/issues)

## 安装

需要已开通 Go 的工作区和对应的 API Key。在 Magpie 的插件页添加 `github:lau8e/magpie-opencode-go`，或在终端运行以下命令。

```sh
magpie plugin add github:lau8e/magpie-opencode-go
magpie plugin login opencode-go-plan
magpie provider models opencode-go-plan
magpie quota opencode-go-plan
```

在登录提示出现后输入密钥。打开模型选择器，选 **OpenCode Go (Plan)** 下的模型，例如 `opencode-go-plan/kimi-k3`。已有的 OpenCode Go 预设和 Zen Free 插件可以保留，只有选用本插件的请求才会经过它。

如需测试实际生成，运行 `magpie provider test opencode-go-plan`。这会发出短请求，可能消耗额度。订阅用尽后是否动用余额取决于 OpenCode 控制台的 **Use balance** 设置。

## 模型与会话

- 从 [Go 模型目录](https://opencode.ai/inference/go/v1/models) 同步对话模型、上下文长度、推理档位和输入类型。未联网时先列出四个常用模型，刷新失败时保留上次列表。实际权限受订阅、地区和工作区设置影响。
- 优先使用模型推荐的 Chat Completions、Responses 或 Anthropic Messages 接口。其余对话模型通过 Go 的 Chat 兼容接口访问。当前不注册向量和决策模型。
- 默认只展示官方明确标为 `go.training: false` 的模型。愿意使用可能参与训练或政策未知的模型时，可在该插件的 options 中设置 `{"allowTraining":true}`，再刷新模型。该过滤只影响列表，不能代替工作区的隐私控制。
- Magpie 的 `chat.headers` 钩子将每段对话的 ID 传给 `x-opencode-session`。兼容客户端传来的会话标识。完全缺少标识时，以当前账号进程内的随机盐和首条用户消息计算临时标识。此时同一开场白可能共用标识，重启或截断历史也可能改变标识。没有消息的探测请求使用随机 ID。
- 使用独立的 User-Agent，保留请求正文、工具定义、流式响应和上游错误。插件不自动更换模型、不重试付费请求。

## 隐私与故障排查

密钥由 Magpie 管理，通常保存在本机 `~/.config/magpie/plugin-auth.json`，请按敏感文件保护。插件仅向 `https://opencode.ai/inference/go/` 下固定的推理和用量接口发送密钥，拒绝重定向。公开模型目录无需密钥。插件没有遥测，不另存密钥或对话内容。

| 现象 | 处理 |
| --- | --- |
| 401 | 检查密钥是否有效，重新登录插件。禁止使用 Zen Free 的 public 凭据。 |
| 403 | 确认工作区已订阅 Go、账号权限和模型地区限制。 |
| 429 | 用 `magpie quota opencode-go-plan` 查看各窗口的重置时间。 |
| MissingSessionID | 核对所选供应商 ID 是 `opencode-go-plan`。如有额外代理，检查其是否保留会话头。 |
| 可选模型少于同步数量 | 在 Magpie 的供应商模型列表中检查展示设置，刷新模型后重试。 |

## 和 Zen Free 有什么区别？

| 插件 | 使用凭据 | 适用场景 |
| --- | --- | --- |
| 本插件 `opencode-go-plan` | 已开通 Go 的工作区 API Key | 使用 Go 订阅模型，查看用量和重置时间 |
| [社区 Zen Free](https://github.com/magpie-community/plugins/tree/main/packages/zen-free) | 公开凭据 | 使用 Zen 当前免费开放的模型 |

两者可同时安装。选择模型时，请留意供应商名称。

## 开发

运行时无需第三方 npm 依赖。使用 Node.js 22 或更新版本运行 `npm test`，离线验证协议、会话、用量和错误处理。运行 `npm run check:catalog` 只查询公开模型目录，不需要密钥。开发时可在仓库上级目录运行 `magpie plugin add ./magpie-opencode-go`。

参考 [Magpie 供应商插件接口](https://usemagpie.ai/docs/zh/plugins) 和 [OpenCode Go 路由与用量规范](https://opencode.ai/docs/console/go/#where-can-i-use-it)。这是独立社区插件。提交问题前请移除密钥、账号、提示词和会话 ID。

## 许可

自 v0.1.1 起采用 [MIT + NO CLAUDE（MITNC-1.0）](LICENSE)，标识符为 `LicenseRef-MITNC-1.0`。该许可允许未被排除的用户商用，限制 Anthropic 及许可第 2 条列明的主体。再分发时须保留相关声明和限制。完整条件以 LICENSE 为准。

这是[源码可用许可](https://github.com/the-shop/mitnc)，不符合 OSI 开源定义。独立用户仍可为自己的非 Anthropic 目的选用工具和服务。此版本保留 Claude 模型接入。v0.1.0 按原 MIT 许可发布。
