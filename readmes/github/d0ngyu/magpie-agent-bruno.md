[简体中文](README.md) | [English](README.en.md)

# Bruno · Magpie Agent

让 **Bruno 4.x** 的 AI 功能直接使用 Magpie 网关和模型列表。安装插件后，Magpie 的 Agents 页会出现 **Bruno**；选择一个模型，插件会把它写入 Bruno 真正读取的 `preferences.json`。断开连接时只回滚插件改过的那部分配置。

目标版本：**Bruno 4.0+**（已在 Windows 的 Bruno 4.4.0 上验证）。支持 macOS / Windows / Linux。

---

## 特性

- **写入 Bruno 真正读取的配置**：`preferences.json` 里的 `ai.openaiCompatibleEndpoints`、`ai.providers`、`ai.defaultModel`，不改 Bruno 源码。
- **只管理自己的 endpoint**：固定 id 为 `magpie`，不会覆盖你已有的其他 OpenAI-compatible endpoint、模型开关或密钥。
- **完整模型列表**：把 Magpie 当前全部模型同步为 Bruno 可选模型，并保留已有模型的内部 UUID，刷新时不会丢选择状态。
- **默认连通聊天与自动补全**：把当前选中的 Magpie 模型设为 Bruno 的默认模型和自动补全模型。
- **断开即还原**：首次接管前记录原 AI 开关、endpoint、provider、默认模型和自动补全模型；断开后按快照恢复。
- **不碰密钥**：Magpie 本机网关支持无鉴权访问，插件不读取、不写入 `ai-keys.json`。
- **跨平台数据目录**：Windows `%APPDATA%\bruno`、macOS `~/Library/Application Support/bruno`、Linux `$XDG_CONFIG_HOME/bruno`（默认 `~/.config/bruno`）。
- **写入前备份**：第一次修改前把原 `preferences.json` 备份到 `~/.config/magpie/bruno-backups/`。

> Bruno 目前没有第三方桌面插件 API。因此这里沿用 Magpie Agent Plugin 机制：由 Magpie 提供 Agents 页面和模型选择，插件把配置安全地合并进 Bruno。

---

## 安装

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/d0ngyu/magpie-agent-bruno/main/install.sh | sh
```

```powershell
# Windows
powershell -c "irm https://raw.githubusercontent.com/d0ngyu/magpie-agent-bruno/main/install.ps1 | iex"
```

也可以在 Magpie → **Plugins** 里添加：

```text
github:d0ngyu/magpie-agent-bruno
```

或者：

```bash
magpie plugin add github:d0ngyu/magpie-agent-bruno
```

---

## 前置条件

- 已安装 **Magpie**，本机网关 `http://127.0.0.1:3425/v1` 可访问。
- 已安装 **Bruno 4.x**，并至少打开过一次，确保存在 `preferences.json`。
- Magpie 中至少有一个可用模型。
- Node.js ≥ 22.5（仅体检、测试和本地开发需要；插件运行在 Magpie 自带的 Bun 宿主中）。

---

## 快速上手

1. **体检（可选）**

   ```bash
   node tools/doctor.mjs
   ```

   确认能读到 Bruno 的 `preferences.json`。

2. **安装插件**，然后打开或重启 Magpie。插件加载时会创建：

   ```text
   ~/.config/magpie/bruno-home -> Bruno 用户数据目录
   ```

   `magpie ls` 应能看到 **Bruno**。

3. **建议先完全退出 Bruno**（避免 Bruno 退出时用内存中的旧配置覆盖刚写入的文件），然后在 Magpie 的 **Agents → Bruno** 页面选择模型。

4. 等待约 2 秒，让插件写入配置，然后重新打开 Bruno。

5. 打开 Bruno → **Preferences → AI → Configuration**，应能看到：
   - AI Features 已开启；
   - **Magpie** endpoint 已启用；
   - 模型列表来自 Magpie；
   - 默认模型/自动补全模型是你在 Magpie 里选中的模型。

6. 断开：`magpie bruno default`，然后重启 Bruno。

---

## 常用命令

| 操作 | 命令 |
| :--- | :--- |
| 安装前体检 | `node tools/doctor.mjs` |
| 查看体检 JSON | `node tools/doctor.mjs --json` |
| 安装插件 | `magpie plugin add github:d0ngyu/magpie-agent-bruno` |
| 查看已检测到的 agent | `magpie ls` |
| 查看 / 切换 Bruno 模型 | `magpie bruno` / `magpie bruno <model>` |
| 断开并还原 | `magpie bruno default` |
| 删除插件 | `magpie plugin rm magpie-agent-bruno` |
| 运行测试 | `npm test` |

---

## 架构

```text
index.mjs（Magpie 的 Bun 插件宿主）
    │  查找 Bruno 用户数据目录并维护
    │  ~/.config/magpie/bruno-home -> <Bruno userData>
    ▼
Magpie Agents → Bruno → 选择模型
    │
    ▼
bruno.agent.mjs（Magpie agent 沙箱，只返回 JSON）
    │  gateway.url / gateway.key / model / models
    ▼
~/.config/magpie/bruno-agent.json
    │
    ▼
index.mjs（约 2s 轮询）
    │  只合并插件自己的 endpoint/provider/model 字段
    ▼
Bruno preferences.json
  ai.enabled = true
  ai.openaiCompatibleEndpoints[] += {
    id: "magpie",
    name: "Magpie",
    baseURL: "http://127.0.0.1:3425/v1",
    models: [...]
  }
  ai.providers["openai-compatible:magpie"].enabled = true
  ai.defaultModel = <当前 Magpie 模型>
  ai.autocomplete.model = <当前 Magpie 模型>
    │
    ▼
重启 Bruno 后从 preferences.json 加载
    ▼
Magpie 本机网关 http://127.0.0.1:3425/v1
```

断开时：

- 删除或恢复 id 为 `magpie` 的 endpoint；
- 恢复 `openai-compatible:magpie` provider 的原值；
- 若默认模型/自动补全模型仍指向插件写入的模型，则恢复原值；
- 仅当 AI 开关是插件打开时，才恢复为关闭；
- 清理插件接管过的模型开关；
- 删除插件状态文件；Magpie 可能保留一个空的选择文件桩（`{"gateway":{}}`），插件会把它视为断开。

---

## 跨平台数据目录

| 平台 | Bruno 用户数据 |
| :--- | :--- |
| Windows | `%APPDATA%\bruno` |
| macOS | `~/Library/Application Support/bruno` |
| Linux | `$XDG_CONFIG_HOME/bruno`，默认 `~/.config/bruno` |

自定义目录：

```bash
BRUNO_DATA_DIR=/path/to/bruno-user-data
```

也兼容 Bruno 开发模式使用的 `ELECTRON_USER_DATA_PATH`。请把环境变量设置给 **Magpie 进程**，只在当前终端 export 不会被 Magpie 继承。

---

## 故障排查

- **`magpie ls` 没有 Bruno**：先打开/重启 Magpie，让插件创建 `~/.config/magpie/bruno-home`；再运行 `node tools/doctor.mjs` 检查。
- **Bruno 里没有 Magpie**：完全退出并重启 Bruno。Bruno 在启动时加载 AI 配置。
- **刚选完模型就被旧配置覆盖**：选模型前先退出 Bruno，等待约 2 秒后再打开。
- **Magpie endpoint 被禁用**：在 Magpie 重新选一次模型，插件会重新启用自己的 provider。
- **端口不是 3425**：插件使用 Magpie Agents 页面传入的网关地址，不需要手改 endpoint。
- **想手工恢复**：查看 `~/.config/magpie/bruno-backups/` 下最新目录里的 `preferences.json`；正常断开请优先使用 `magpie bruno default`。
- **不要同时运行多个 Magpie 实例**：避免两个宿主同时轮询并写同一份配置。

---

## 安全说明

- 插件只修改 Bruno 用户数据目录下的 `preferences.json`。
- 不写 collection、环境变量或 Git 文件。
- 不读取/写入 Bruno 的 `ai-keys.json`；Magpie 本机网关无需 API Key。
- 所有写入先写临时文件再原子替换；首次修改前生成备份。
- Magpie 网关只监听本机时，请求不会离开本机。

---

## 开发与验证

```bash
npm test
npm run check
npm run doctor
```

测试覆盖：跨平台路径、JSON 合并/幂等、模型内部 id 保留、断开还原、损坏配置保护、Magpie selection 双格式解析。

---

## 许可

MIT。Bruno 名称与图标归 Bruno 项目所有；图标取自 Bruno 官方仓库（MIT）。

