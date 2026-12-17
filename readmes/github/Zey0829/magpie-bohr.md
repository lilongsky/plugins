<div align="center">

<img src="assets/icon.png" width="112" alt="玻尔·科学空间">

# 玻尔 · 科学空间 for magpie

### 402 的时候不用干等：7 个模型走玻尔桌面端的 Sigma 通道，同一模型名还能自动换通道。

[![version](https://img.shields.io/badge/version-0.3.12-111111)](CHANGELOG.md)
[![channel](https://img.shields.io/badge/channel-Sigma%20desktop-2f81f7)](#sigma-桌面通道)
[![models](https://img.shields.io/badge/models-7-6ea8fe)](#模型目录)
[![license](https://img.shields.io/badge/license-MIT-111111)](LICENSE)

<sub>私人仓库 · 仅限受邀成员使用 · 基于 <code>baijiu666/magpie-bohr</code> 0.3.8，参考上游 main 0.5.3 · 维护 <a href="https://github.com/Zey0829">Zey0829</a></sub>

</div>

---

> 非官方插件，与 Bohrium / DP Technology 没有隶属或合作关系。
> 私人仓库，请勿外传或公开分发。

把 [magpie](https://usemagpie.ai) 接到玻尔（Bohrium SciX）。Sigma 桌面通道提供 7 个聊天模型；API Key 账号和 `dp-kev` 决策模型走 openapi 模型网关。

## 通道

### Sigma 桌面通道

- 入口：`POST https://www.bohrium.com/bohrapi/v1/sigma-search/api/v1/scix/llm/chat/completions?tag=shrimp-brain-v2`
- 只有登录态里带 brmToken JWT（存放在 `refresh` 字段）的账号，并且请求的模型 id 命中 `src/sigma.mjs` 里的 `ROUTES` 路由表时，请求才会走这条通道。
- 请求头固定带鉴权用的 Bearer 令牌、运行标记 `x-scix-runtime: scix_local`、执行信封 `x-scix-execution` 和链路追踪头 `traceparent`；其中执行信封每次请求都会重新生成。
- 转发前会删除请求体里的四个路由或凭据字段：客户端自带的 API 密钥（`api_key`）、接口地址（`base_url`）、供应商（`provider`）和自定义请求头（`headers`），避免把客户端凭据带到上游。
- 双通道：4 个模型配置了同身份的备用通道（`app-audit-*`）。遇到网络错误，或上游返回 404、408、409、425、5xx 等可重试状态时，插件会切到备用通道，并为每次重试重新生成执行信封。遇到 400、401、402、403、422 时直接返回错误，不换通道。遇到 429 时也不换通道，原样透传 `Retry-After` 和限流响应头；如果错误体表示模型不可用（`allowed: false` 或 `model_not_allowed`），按 403 处理。换通道前会按 `Retry-After` 等待，超过 10 秒则不再等待。
- 响应里的模型字段 `model` 会改回请求的模型 id。SSE 流收到结束标记 `[DONE]` 后立即结束；遇到坏的 SSE 帧会返回错误事件。
- 并发与超时：

| 环境变量 | 默认 | 说明 |
|---|---|---|
| `MAGPIE_BOHR_SIGMA_CONCURRENCY` | `2` | 每账号并发 |
| `MAGPIE_BOHR_SIGMA_GLOBAL_CONCURRENCY` | `6` | 全局并发 |
| `MAGPIE_BOHR_SIGMA_MIN_INTERVAL_MS` | `1000` | 同账号请求起始间隔 |
| `MAGPIE_BOHR_SIGMA_JITTER_PCT` | `30` | 间隔抖动百分比 |
| `MAGPIE_BOHR_SIGMA_TIMEOUT_MS` | `300000` | 响应头超时 |
| `MAGPIE_BOHR_SIGMA_IDLE_TIMEOUT_MS` | `300000` | SSE 空闲超时 |

- 账号冷却：收到 402 后冷却 30 分钟；收到 403（模型不可用除外）后冷却 10 分钟；收到 429 后按 `Retry-After` 冷却，最短 1 秒、最长 30 分钟。账号冷却期间直接返回 429 和错误码 `account_cooldown`，不再向上游发请求。

### 模型网关

- 基址：`https://open.bohrium.com/openapi/model-gateway/v1`。
- API Key 支持按量的 `cpa_` 和套餐的 `cpk_` 两种；只用 API Key 登录的账号走网关。
- 没有命中 Sigma 路由的请求会转发到网关，并按以下规则处理：
  - 对于聊天、响应和消息三个接口（`chat/completions`、`responses`、`messages`），如果请求体顶层没有自动切换字段 `auto_fallback`，就补上 `true`（开启自动切换）；调用方显式传入的值保持不变。
  - 把宿主传入的会话头 `x-magpie-session` 映射为网关的会话头 `X-Model-Session-ID`；如果前者为空，则改用 `x-model-session-id` 的值。值不是 1–256 个可见 ASCII 字符时，改用它的 SHA-256 十六进制串。
  - 删除请求体里的四个路由或凭据字段：API 密钥（`api_key`）、接口地址（`base_url`）、供应商（`provider`）和自定义请求头（`headers`）。响应接口的后台运行参数 `background` 会原样保留。请求 URL 的查询参数只保留 `messages` 接口的 `beta=true` 开关，其它查询参数不转发。
  - 视频生成请求（`videos`）里的尺寸字段 `size` 会转换成网关需要的分辨率字段 `resolution`。
  - 转发遇到 401 或 402 时，重建的响应会删除旧的压缩响应头（`content-encoding`）和长度响应头（`content-length`）。401 的正文符合登录失效特征时，会标上登录状态头 `X-Magpie-Sign-In: expired`；402 一律标上 `X-Magpie-Sign-In: kept`。
  - 错误分类会把 HTTP 429 状态、限流错误文本 `rate_limit`、并发超限错误文本 `concurrency_limit` 以及中文「并发超限」都识别为限流。

## 模型目录

| 模型 id | 显示名 | Sigma 主通道 | 备用通道 |
|---|---|---|---|
| `deepseek-v4-pro-0813` | DeepSeek V4 Pro | `dspro-high` | `app-audit-dspro-high` |
| `deepseek-v4.1-flash-1214` | DeepSeek V4.1 Flash | `dsflash-high` | `app-audit-dsflash-high` |
| `glm-5.3-flash` | GLM-5.3-Flash | `glm-5.3f` | — |
| `glm-5.4` | GLM-5.4 | `glm-5.4` | — |
| `swe-2.1`（旧 id `kimi-k3` 仍兼容） | SWE-2.1 | `kimi-k3` | `app-audit-kimi-k3` |
| `kimi-k3.1-pro` | Kimi K3.1 Pro | `kimi-k3.1-pro` | `app-audit-kimi-k3.1-pro` |
| `qwen4-max` | Qwen4-Max | `qwen4-max` | — |

- 同时有 brmToken JWT 和网关 Key 的账号：插件先拉取网关目录，只保留上表的 7 个 Sigma 模型和 `dp-kev` 决策模型。随后再用 Sigma 实时 `/llm/models` 返回的输入模态、推理档位、上下文长度、最大输出和倍率字段校正这 7 个模型。
- 如果账号缺少网关 Key，或者网关目录读取失败，就回退到静态的 7 个 Sigma 模型列表。
- 只用 API Key 登录的账号会拿到网关的完整目录。
- 模型 `kimi-k3` 在列表里显示为 `swe-2.1` / `SWE-2.1`，旧请求 id `kimi-k3` 仍然兼容；指纹核对记录见 `CHANGELOG.md`。
- `provider.models` 钩子会把宿主传入的取消信号 `signal` 和强制刷新标记 `refresh` 传给目录读取逻辑。目录缓存 10 分钟，同账号的并发请求会合并，并支持宿主强制刷新。

## 登录与续期

`magpie plugin login bohr` 提供四种方式：

1. 浏览器登录：使用独立的临时配置目录，页面离开 `/login` 后才读取 `brmToken` Cookie。
2. 从本机导入：读取玻尔客户端保存的 `.cookies` 文件。
3. API Key：粘贴 `cpa_`（按量）或 `cpk_`（套餐）Key。
4. 粘贴 brmToken JWT 或整行 Cookie；如果误贴模型网关 Key，会直接给出提示。

- 网关 Key 的创建与轮换：优先逐个校验现有 Key，全部失效时才新建。网关 Key 不可用时，只要 brmToken 仍然有效，登录结果仍会保存。
- 自动续期：登录时把 brmToken JWT 里的过期时间 `exp` 写入账号的 `expires` 字段。到期前 24 小时，magpie 会调用 `/platform-gateway/v1/account/refresh_token` 续期；同一进程内的并发续期会合并成一次请求。旧账号缺少 `expires` 到期时间时，会在下次加载、读取用量或签到时补写。
- 账号显示名统一为 `昵称 (uid)`。

## 额度

- JWT 账号：读取额度、会员、邀请和积分流水。积分流水完整时，额度卡显示「限时光子（按到期）」与「光子明细」，并上报 `runsOutAt` 和 `runsOut`；流水不完整时回退到「本月套餐额度」与「额外光子」。
- 只用 API Key 登录的账号：调用网关余额接口 `GET /billing/balance`。额度卡会显示「账户余额」和「光子」；如果是套餐 Key，还会显示「套餐额度」（格式为 `plan_id · 剩余 N%`）和到期时间 `until`。
- 用量结果缓存 5 秒，并合并同一账号的并发请求。

## 签到与插件选项

所有开关默认关闭。全部关闭时，`checkin` 直接返回 `inactive`，不会发出请求。开启后各项按顺序依次执行，每项之间随机等待 800–2200 毫秒。

| 选项 | 作用 | 默认 |
|---|---|---|
| `invite` | 登录时绑定内置邀请码（不扫描账号池） | 关 |
| `auto-daily-tasks` | 签到时领取每日任务并读取状态（不发送伪造事件） | 关 |
| `auto-novice-tasks` | 签到时执行新手任务（含收藏、分享、提问等写操作） | 关 |
| `auto-rewards` | 登录后与签到时领取客户端注册赠送、学术写作赠送 | 关 |

- 每日任务不会自动发送 query-events，也不会伪造客户端对话。
- 邀请活跃档的自动补报已从签到流程中移除。
- provider 的并发上限字段 `maxConcurrency` 为 8，决策支持开关 `decide` 默认开启。

## 安装与测试

```bash
magpie plugin add github:Zey0829/magpie-bohr#v0.3.12
magpie plugin login bohr
```

仓库是私有的，本机 git 需要具备对应 GitHub 授权，例如先执行 `gh auth login`。

```bash
node --test
node --check index.mjs src/*.mjs
```

CI 在 `.github/workflows/test.yml` 中运行语法检查与 48 项离线 mock 测试。

## 目录结构

```text
index.mjs              auth、loader、usage、checkin、models 钩子
src/chat.mjs           请求转发、网关字段处理、Sigma 分流
src/sigma.mjs          Sigma 协议、双通道、并发/冷却、SSE/JSON 回显
src/models.mjs         网关目录、Sigma 实时目录、静态兜底与别名
src/quota.mjs          额度窗口与 API Key 余额
src/expiry.mjs         积分流水缓存与光子到期估算
src/login.mjs          登录方式、Key 轮换、brmToken 续期、登录导入
src/http.mjs           fetch 封装、错误分类、脱敏
src/config.mjs         接口路径
src/manifest.mjs       package.json 元数据与选项
src/browser-runtime.mjs  Chromium 登录窗口
src/rewards.mjs        每日任务与奖励
src/novice*.mjs        新手任务
src/openapi-tasks.mjs  任务接口
src/invite-chain.mjs / src/invite-activity.mjs  邀请链与邀请进度
src/academic-writing.mjs  学术写作赠送
src/export-accounts.mjs   导出账号
tests/plugin.test.mjs  离线 mock 测试
```

## 已知限制

- Sigma 分流只处理 `POST /chat/completions`；其它接口和未命中路由的模型会走网关转发。Sigma 通道只对带 brmToken JWT 的账号生效。
- 不接入 `agent.bohrium.com` 智能体平台，因为平台目录里的模型不能直接用 brmToken 作为 OpenAI 兼容聊天模型调用。
- 网关目录读取失败时，JWT 账号只显示静态的 7 个模型；只用 API Key 登录的账号会显示完整的网关目录。
- 只用 API Key 登录的账号读不到光子到期、任务和邀请信息，只能读取网关余额或套餐额度。
- 光子到期批次按「先到期先消耗」估算，不是官方财务值。流水缺到期日、页数超限或任一页失败时，会回退到原来的额度窗口。
- 自动续期和光子到期排序只经过离线 mock 验证；本机还没有触发过真实的到期前续期，也没有用真实账号验证到期路由排序。
- `cpk_` 套餐账号和网关的 `auto_fallback`、`X-Model-Session-ID` 行为只按上游文档对齐并做了离线 mock，未用真实 `cpk_` 账号验证。
- 浏览器登录使用独立临时配置；如果浏览器拦截调试登录，请改用「从本机导入」或「粘贴 brmToken」。
- 决策模型 `/systemone` 需要 magpie 0.1.6573 及以上版本。
- 新手任务里，只有会员场景 `novice_task_membership` 的 7 项可以通过动作上报完成；旧的 5 项场景不计入完成数。
- 平台协议来自桌面端静态分析与真机验证，上游变更可能导致失效。

## 许可与来源

MIT，见 [LICENSE](LICENSE)；修改与参考来源见 [NOTICE.md](NOTICE.md)。变更记录见 [CHANGELOG.md](CHANGELOG.md)。
