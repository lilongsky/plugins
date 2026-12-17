# OpenAstra for Magpie

在 Magpie 里为多个 OpenAstra 账号自动签到、查看余额和当天奖励。签到只需每个账号的个人访问令牌（PAT）。这是独立开发的第三方插件。

## 安装

[在 Magpie 中打开并安装 OpenAstra](https://usemagpie.ai/p/github/mushao1/magpie-openastra)

打开 Magpie 的「插件 → 发现 → 非官方插件 · GitHub」，搜索 **OpenAstra**，选择 `mushao1/magpie-openastra`。也可将 `github:mushao1/magpie-openastra` 粘贴到插件安装框，或执行以下命令。

```sh
magpie plugin add github:mushao1/magpie-openastra
```

Windows 用户如果尚未将 Magpie 加入 PATH，可在 PowerShell 执行以下命令。

```powershell
& "$env:LOCALAPPDATA/Programs/Magpie/magpie.exe" plugin add github:mushao1/magpie-openastra
```

## 添加多个账号

1. 依次登录要签到的 OpenAstra 账号，在「安全设置 → 访问令牌」为每个账号创建一枚个人访问令牌。选择合适的有效期，勾选 `profile:read`（读取个人资料）、`wallet:read`（查询签到状态）和 `wallet:write`（领取签到奖励）。创建时复制完整的 `nap_` 令牌。[打开安全设置](https://www.openastra.cloud/security)
2. 打开 Magpie 的「供应商 → 添加供应商」，搜索 **OpenAstra**，选择「仅签到和查余额」，在密码框中粘贴第一个账号的令牌。
3. 在 OpenAstra 供应商的账号列表点「从文件导入账号…」，直接在文本框粘贴其余账号的令牌，每行一个，点击「导入」。也可选择 `.txt` 文件。每批最多 100 个账号，导入结果会标出需要修正的条目。
4. 在「供应商 → OpenAstra → 编辑 → 高级 → 签到」开启「每日自动签到」。时间默认跟随 Magpie 全局设置。要当天马上执行，可在 OpenAstra 的签到区点「立即签到」，在「用量」页查看各账号结果。

添加账号时，插件会核对个人资料和签到状态。每天从设定时间起，运行中的 Magpie 在调度检查时为各个启用的账号签到。电脑需要开机联网，Magpie 网关可在托盘运行。插件会跳过当天已签的账号。提交后如果连接中断，插件会查询签到记录确认结果。

## 批量导入格式

下面每行代表一个账号，请把占位内容换成完整令牌。第一行只签到和查余额，第二行还可调用同一账号的模型。

```text
nap_第一个账号的个人访问令牌
nap_第二个账号的个人访问令牌 | sk-第二个账号的模型密钥
```

插件按 OpenAstra 用户 ID 识别签到账号。同一批中多次出现相同 ID 时保留第一条有效记录。以后重新导入同一 ID 会更新该账号的整套配置，如需保留模型功能，请同时填入模型密钥。令牌和密钥由 Magpie 的本地账号存储保存，请只在自己的 Magpie 窗口中填写。

要使用模型，也可以在添加时选「签到和模型」，填写该账号的个人访问令牌和模型密钥。「仅使用模型」只需要 `sk-` 密钥，此方式添加的账号只参与模型调用。模型列表来自 `/v1/models`，聊天使用 `/v1/chat/completions`。[获取模型密钥](https://www.openastra.cloud/keys)

## 需要处理的提示

- **令牌已失效或缺少权限**　按提示在安全设置中更新令牌，重新添加对应账号，再点「立即签到」。首次领取时才能核对写入权限。
- **需要人机验证**　用对应账号在网页完成验证和当天签到。[打开个人资料](https://www.openastra.cloud/profile)
- **当天尚未签到**　检查 Magpie 网关、OpenAstra 供应商和该账号是否已启用，并查看「每日自动签到」的开始时间和账号开关。

## Quick start

Install with `magpie plugin add github:mushao1/magpie-openastra`. In Magpie, add OpenAstra and select the first sign-in method for check-in and balance. For each account, create a personal access token with `profile:read`, `wallet:read` and `wallet:write`. [OpenAstra security settings](https://www.openastra.cloud/security)

Use **Import accounts from a file** to paste one token per line. Append ` | sk-…` to also use the same account for chat. Importing an existing user ID replaces that account’s configuration. Enable **Daily check-in** in the provider settings and leave the Magpie gateway running. If the site requests verification, finish that day's check-in on the [OpenAstra profile page](https://www.openastra.cloud/profile).

Magpie stores credentials locally. This plugin sends the personal access token to OpenAstra’s profile and check-in endpoints, and the optional model key to its model catalog and chat endpoints. All requests go to `https://www.openastra.cloud`.

## 离线测试

在源码目录用 Node.js 22 或更高版本执行 `node --test`。测试使用模拟账号和模拟响应。

MIT
