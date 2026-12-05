# magpie-key-usage · Key 用量

[Magpie](https://usemagpie.ai) 插件：按**网关 Key** 统计 Token 用量，每个 Key 都能展开看它用了哪些模型。**今天**、**近 7 天**、**本月**三列并排，每列都和上一个同等时段比涨跌。

![预览](docs/preview.png)

## 页面内容

- **三张汇总卡**：今天、近 7 天、本月。每张卡都有总 Token 和同期对比（今天对比昨天同一时刻，近 7 天对比再往前 7 天，本月对比上月同期），一条 **Token 构成条**（输入、输出、缓存读、缓存写），调用次数、费用和缓存命中率，以及一条走势小图。本月卡还会按当前节奏预测月底总量，设了预算的话再显示预算进度。
- **时间范围条**（吸顶）：快捷选择今天 / 近 7 天 / 近 14 天 / 近 30 天 / 近 90 天 / 全部，也可以点开日历选任意两天（昨天、本月、上月也在里面）。每次打开页面都从**今天**开始，不记住上次的选择。选好后，下面所有面板都跟着变，条幅右侧同时给出「所选范围」的汇总和环比。
- **异常提醒**：某个 Key 或模型今天的用量达到平时同一时刻的 3 倍以上（和前 7 天各自到同一时刻的平均值比，且至少 10 万 Token、占今天的 5%），页面顶部会提示，可以点「知道了」关掉。
- **实时模式**：点右上角「实时」开启，每 5 秒刷新一次：今天累计的 Token 数字滚动上涨，近 5 分钟每分钟烧多少 Token，近 60 分钟的分钟柱状图，新调用进来时在列表顶部闪一下。
- **用量趋势折线图**：横轴自动按范围选粒度——3 天内按小时、120 天内按天、再长按周；总数实线，虚线是上一个同等时段。可以切换「累计」，也可以按合计、**Token 构成**（堆叠面积）、网关 Key、模型、上游账号或 Agent 拆分。鼠标悬停显示十字线和数值，点图例可隐藏某条线。
- **Token 构成**：输入、输出、缓存读、缓存写各多少、各占多少，以及范围内每个时间点的构成柱状图。
- **占比环形图**：按 Key、模型、上游账号或 Agent，跟随所选范围。
- **洞察**：范围内用得最多的 Key 和模型、增长最快的 Key、最忙的一天/时段、缓存命中率、错误率、平均每次调用、日均用量；只看一天时显示「最晚的一次」调用。
- **趣味换算**：把所选范围的 Token 换算成几套《三体》、一个人要读多久、几杯咖啡、几篇万字论文等，点「换一批」轮换（粗略换算，1 Token 约等于 1 个汉字）。
- **调用名人堂**：所选范围内最贵、Token 最多的 10 次调用。
- **明细表**：按网关 Key → 模型、模型 → Key、上游账号 → 模型、Agent → 模型查看。**所选范围、今天、近 7 天、本月**四列并排（范围列带环比），点列头排序，每行带走势小图，鼠标悬停单元格看完整构成。
- **最近调用**：所选范围内最近 120 次调用，可以按 Key 过滤；另有调用时段热力图。
- **打卡日历**：近 53 周每天的用量格子图（跟随顶部指标），以及当前连续使用天数、最长连续、活跃天数和最忙的一天。
- **成就徽章**：按近一年的真实数据点亮 15 枚徽章，例如夜猫子（凌晨 0–5 点调用 10 次）、缓存大师（命中率 90%）、破亿俱乐部、七天打卡、巨无霸（单次调用超过 100 万 Token）；未解锁的显示进度，悬停看条件。
- **回顾**：右上角「回顾」把所选范围做成几页翻页故事：总量、最常用的模型、最忙的一天、最晚的一次调用、最贵的一次调用、你的「Agent 人格」，最后一页可以直接生成分享卡。自动翻页，也可以用左右方向键。
- **打印**：右上角「打印」菜单可以生成七种图，都能「保存 PNG」或「复制图片」，还可以**指定只打印某个 Key、某个模型，或两者组合**：
  - **小票**：热敏纸风格的收银小票，按 Key 和模型逐项列出，带条形码和波浪撕口；
  - **账单**：正式的对账单，每个 Key、每个模型一行，列出 Token、调用次数、金额和「已结清」印章；
  - **分享卡**：适合发朋友圈的卡片，大号总量数字、走势曲线、四个关键指标和 Top Key / Top 模型；
  - **登机牌**：每个 Key 一张，从网关「飞往」它最常用的模型，Token 就是里程；
  - **体检报告**：缓存命中、错误率、单次成本、日用量波动、夜间调用等逐项给出结果、参考范围和提示，附综合评分和医生建议（仅供娱乐）；
  - **奖状**：给所选范围里最能聊的 Key 颁奖，附荣誉榜（缓存之王、勤劳小蜜蜂、最省钱 Key、最受欢迎模型）和印章；
  - **台历**：一页台历，每天的 Token 和当天用得最多的模型，标出峰值日。
- 顶部可以切换指标：**总 Token**、输入+输出、调用次数、费用。另有数字单位、每月预算和 CSV 导出。

## Token 的统计口径

编程 Agent 的大部分 Token 是**从缓存读回的提示词**。每次调用都会把整个对话重新发一遍，命中缓存的部分就记为「缓存读」。例如一次调用可能只有 84 个新输入和 6.6 万个输出，却有 1072 万缓存读。

- **总 Token**（默认）= 输入 + 输出 + 缓存读 + 缓存写，也就是模型实际读写的全部 Token。每一项都要计费（缓存读的单价更低），ccusage 等用量工具也是这样合计的。
- **输入+输出**：不含缓存部分。Magpie 自带的用量页和 `magpie usage` 显示的是这个数（例如 `5.1M tokens … cache read 33M`）。

两个口径都可以在顶部切换，汇总卡和明细里也始终同时显示四个部分。

## 数字单位、币种、时区跟随 Magpie 的设置

插件读取 Magpie 自己的设置（优先用 `magpie settings list --json`，不行再读 `settings.json`）：

| Magpie 设置 | 作用 |
|---|---|
| `chineseUnits`（中文单位） | 开启时显示 万 / 亿，关闭时显示 K / M / B。这个开关和界面语言无关，中文界面也可以显示 2.55M |
| `currency` / `totalCurrency` | 美元或人民币（人民币按 Magpie 缓存的汇率换算） |
| `timeZone` | 「今天」「本月」从哪个时区的零点算起；留空时用运行 Magpie 的那台机器的时区 |
| `lang` | 页面语言 |

页面右上角的「显示」菜单可以临时改数字单位，插件选项里也可以固定下来（见下文）。

> **服务器上需要注意时区**：服务器通常是 UTC，而你在东京（UTC+9）。如果 Magpie 的 `timeZone` 没有设置，「今天」会按 UTC 零点（东京时间上午 9 点）开始算，和本机看到的数字对不上。可以在服务器上执行 `magpie settings set timeZone Asia/Tokyo`，或者在插件选项里设置 `"timeZone": "Asia/Tokyo"`。页脚会显示当前用的是哪个时区、来自哪里。

## 数据从哪里来

1. 首选 `magpie usage --csv --days N`。这是 Magpie 自己导出的账本，计数规则和价格都和 Magpie 一致，每一行都带调用时用的网关 Key（`caller_key_id`、`caller_key_name`）。
2. 如果找不到可执行文件，就直接读 `~/.config/magpie/usage.jsonl`。这时网关调用没有价格，费用会标为「无价格」，不会算成 0。

插件只读数据，不改 Magpie 的配置和账本，也不读取任何凭据。

## 安装

在运行 Magpie 的那台机器上（本机或服务器），用运行 Magpie 的那个用户执行：

```sh
magpie plugin add github:YyAdnBug/magpie-key-usage
```

装好后侧边栏「插件」下面会多一个 **Key 用量**。之后用 `magpie plugin update` 更新。仓库里已经带了构建好的 `dist/`，服务器上不需要 Node 构建环境。

如果这台机器连不上 GitHub，或者想先检查一遍，可以用仓库里的脚本。它会自己找 magpie 的位置、检查运行用户，并在装完后自检：

```sh
git clone https://github.com/YyAdnBug/magpie-key-usage.git /tmp/magpie-key-usage
cd /tmp/magpie-key-usage
CHECK_ONLY=1 bash scripts/install-on-server.sh   # 只检查，不做改动
bash scripts/install-on-server.sh                # 正式安装
```

在浏览器里打开 magpie web 时，页面通过 Magpie 转发访问插件服务（`magpie.page.service`）。插件服务只监听 127.0.0.1，不需要对外开端口。如果服务器上的 Magpie 版本较旧、不会转发插件服务，可以在本机开一个隧道：`ssh -L 3517:127.0.0.1:3517 <服务器>`。

## 选项（Plugins › 本插件 › Options）

```json
{ "port": 3517, "magpie": "", "dir": "", "currency": "auto", "units": "auto", "timeZone": "auto", "allowHosts": "", "trustProxy": true }
```

- `port`：本机服务的端口，只监听 127.0.0.1。
- `magpie`：magpie 可执行文件的路径，留空时自动查找。
- `dir`：Magpie 配置目录，只在回退读取 `usage.jsonl` 和 `settings.json` 时用到。
- `currency`：`auto` 跟随 Magpie，也可以写 `usd` 或 `cny`。
- `units`：`auto` 跟随 Magpie 的中文单位开关，`zh` 固定显示 万 / 亿，`en` 固定显示 K / M / B。
- `timeZone`：`auto` 跟随 Magpie，也可以写 IANA 时区名，例如 `Asia/Tokyo`。
- `allowHosts`：除 127.0.0.1 之外还允许的 Host，用逗号分隔（例如你自己的反向代理域名）。
- `trustProxy`：是否接受 Magpie 本机代理转发的请求（来源是 127.0.0.1 且带 `X-Forwarded-For`），magpie web 需要这一项。

## 技术栈与结构

目录结构参照 [magpie-community/plugins](https://github.com/magpie-community/plugins) 里 React 页面插件的官方做法：插件的宿主部分用 TypeScript，页面用 Vite 构建，产物都在 `dist/`。

- **页面**：React 19 + TypeScript + Vite，UI 用 [shadcn/ui](https://ui.shadcn.com)（Radix + Tailwind CSS v4，组件由 `shadcn` CLI 生成在 `web/src/components/ui/`，尺寸整体调小了一档以适配密集看板）。主题变量对接 Magpie 窗口传入的 `--magpie-*` 颜色，浅色和深色都能跟随。
- **图表**：自己写的 React + SVG 组件（`web/src/charts/`：折线和堆叠面积图、环形图、热力图、走势小图、构成条），没有用任何图表库（也没有用 ECharts / Recharts）。
- **打印件**：`web/src/print/` 用 Canvas 画出小票、账单、分享卡、登机牌、体检报告、奖状和台历（`draw.ts`、`more.ts`）；在 Magpie 窗口里通过 `magpie.image.save` / `image.copy` 交给 Magpie 保存或复制（沙箱页面自己不能下载），单独打开时用浏览器下载。

```
src/            插件宿主部分（TypeScript，esbuild 构建为 dist/plugin.js）
  plugin.ts       Magpie 插件入口，启动本机服务
  server.ts       本机服务：页面、数据接口、token 校验、沙箱跨域、magpie web 代理
  source.ts       读取 magpie usage --csv 或 usage.jsonl
  settings.ts     读取 Magpie 的单位、币种、时区、语言设置
  aggregate.ts    按时区、时间窗口和维度聚合
  range.ts        时间范围解析：预设、日历自选、图表粒度
  fun.ts          打卡日历和徽章用的一年数据（/api/year）、实时模式（/api/live）
  shared/         前后端共用：类型、口径、数字格式、时区计算
web/            页面（React + shadcn/ui，Vite 构建为 dist/ui）
page/           Magpie 沙箱里的启动页：读取主题和端口，然后跳转到本机服务
docs/           预览截图
tests/          vitest 测试
```

## 开发

```sh
npm install
npm run check        # 类型检查 + 测试 + 构建
npm run build        # 构建 dist/
node dist/serve.js   # 单独运行，浏览器打开 http://127.0.0.1:3517/?lang=zh
```

改完代码要提交 `dist/`，Magpie 是直接从仓库加载 `dist/plugin.js` 的。

## License

[MIT](LICENSE)
