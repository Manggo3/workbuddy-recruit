<div align="center">

# WorkBuddy · 个人工作台

**把日常事务、生活记录与校招进度集中在一个轻量级 Web 工作台中。**

[![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript)
[![Node.js](https://img.shields.io/badge/Node.js-20-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![HTML5](https://img.shields.io/badge/HTML5-CSS3-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/zh-CN/docs/Web/HTML)
[![GitHub Actions](https://github.com/Manggo3/workbuddy-recruit/actions/workflows/recruit-daily.yml/badge.svg)](https://github.com/Manggo3/workbuddy-recruit/actions/workflows/recruit-daily.yml)

[功能介绍](#功能介绍) · [快速开始](#快速开始) · [云端自动更新](#云端自动更新) · [技术架构](#技术架构) · [常见问题](#常见问题)

</div>

---

## 项目简介

WorkBuddy 是一个面向学生、求职者及个人效率管理场景的轻量级个人工作台。项目以原生 HTML、CSS 和 JavaScript 构建前端，结合 Node.js 实现招聘信息采集与管理，并通过 GitHub Actions 支持云端定时更新。

日常事务数据保存在浏览器本地；校招模块则可根据使用场景选择本地后端或云端 JSON 数据源。无需引入大型前端框架或额外数据库，即可搭建独立运行的个人工作台。

## 功能介绍

| 模块 | 核心功能 |
| :--- | :--- |
| 🏠 工作台概览 | 集中展示今日待办、日程、快捷入口及提醒 |
| 📅 日程管理 | 月 / 周 / 日视图，单次与每周重复日程，分类与时间管理 |
| 💰 财务记账 | 收入、支出与账户间转账，账户余额、月度明细和支出分类 |
| 💪 健身打卡 | 记录运动类型、时长、日期及备注 |
| 🍎 饮食记录 | 按日期、餐次记录食物及热量 |
| ✅ 待办管理 | 每日任务、完成状态、拖拽排序，并支持与日程关联 |
| 🎓 校招追踪 | 招聘信息汇总、城市和来源筛选、截止日期提醒、感兴趣及已投递标记 |

此外，工作台支持深色 / 浅色主题、导航排序、卡片折叠及 JSON 数据备份与恢复。

### 校招追踪

- **多来源采集：** 支持 RSS 源以及代码中预留的 Bing Web Search 接口。
- **信息整理：** 提取标题、公司、城市、原始链接和截止日期，按链接进行去重，并支持城市过滤。
- **投递管理：** 手动添加招聘信息，标记感兴趣或已投递状态，筛选待投递记录。
- **截止提醒：** 按截止日期排序，突出显示未来 14 天内即将截止的信息及已截止状态。
- **双数据源：** 本地 Node.js 服务或 GitHub 托管的 JSON 文件，可通过页面切换。

> 招聘信息为公开来源的辅助整理结果，自动提取可能存在遗漏或误差。实际岗位、招聘要求及投递截止时间以企业官方招聘页面为准。

## 快速开始

### 1. 环境准备

推荐使用 **Node.js 20**（与当前 GitHub Actions 工作流一致）及现代浏览器。当前项目后端使用 Node.js 内置模块，无需执行 `npm install`。

### 2. 获取代码并启动

```bash
git clone https://github.com/Manggo3/workbuddy-recruit.git
cd workbuddy-recruit

node server.js
```

浏览器访问：

**[http://localhost:8080](http://localhost:8080)**

默认启动本地后端，提供静态页面和校招管理 API。即使尚未配置招聘采集源，也可使用日常管理模块及手动录入招聘信息。

同一可信局域网内的手机可尝试使用电脑的局域网 IP 与相同端口访问，需确保防火墙允许连接。服务未实现用户认证，不建议直接暴露到公网。

### 3. 配置招聘来源（可选）

编辑根目录的 [`config.json`](config.json)，以下为配置示例：

```json
{
  "port": 8080,
  "query": "2027 秋招 校招 网申 截止 投递",
  "bingKey": "",
  "bingEndpoint": "https://api.bing.microsoft.com/v7.0/search",
  "rssFeeds": [],
  "cityFilter": ["上海", "深圳", "杭州"],
  "fetchOnStart": true,
  "fetchHour": 8
}
```

| 参数 | 说明 |
| :--- | :--- |
| `port` | 本地服务端口，默认 8080 |
| `query` | Bing 搜索关键词，可按届别、行业或岗位调整 |
| `bingKey` / `bingEndpoint` | 现有 Bing 接口配置，留空时跳过 Bing 采集；使用前需确认服务可用性 |
| `rssFeeds` | RSS 源地址数组，支持 URL 字符串或包含 `name`、`url` 的对象 |
| `cityFilter` | 城市白名单，空数组表示不限；未识别出城市的记录仍会保留 |
| `fetchOnStart` | 是否在后端启动时执行一次采集 |
| `fetchHour` | 每日自动采集的小时数，使用服务所在机器的本地时间，默认 8 |

RSS 配置项格式为 `{"name": "来源名称", "url": "实际 RSS 地址"}`，请使用真实可访问、允许获取的订阅源。

修改后重启本地服务生效。也可以通过命令直接执行一次采集：

```bash
node server.js fetch
```

> **配置提醒：** 当前仓库默认未配置实际 RSS 源或 Bing 密钥，因此自动采集可能没有新增记录。旧版 Bing Web Search 接口的可用性取决于服务供应商，建议优先使用有效 RSS 源。不要将真实 API 密钥提交到公开仓库，也不要向不可信网络开放包含敏感配置的本地服务。

## 云端自动更新

项目内置 [GitHub Actions 工作流](.github/workflows/recruit-daily.yml)，用于在不依赖个人电脑持续开机的情况下定时采集招聘数据。

### 1. 配置 GitHub Actions

1. Fork 本仓库（仓库所有者可直接使用当前仓库）。
2. 在 `config.json` 中添加有效 RSS 源，并按需调整城市和搜索关键词。
3. 在仓库 **Actions** 页面启用工作流。
4. 如需且具备可用的兼容 Bing 接口凭据，在 **Settings → Secrets and variables → Actions** 中创建名为 `RECRUIT_BING_KEY` 的 Repository secret。
5. 进入 **Actions → 秋招每日抓取 → Run workflow**，手动运行并检查结果。

工作流使用 Node.js 20，执行 `scripts/fetch-recruit.mjs`，将采集结果写入仓库根目录的 `recruit.json`，并提交发生变化的数据文件。

| 调度方式 | 触发时间 |
| :--- | :--- |
| 定时运行 | 每日 UTC 01:00（北京时间 09:00） |
| 手动运行 | GitHub Actions 的 Run workflow |

定时任务的实际开始时间受 GitHub Actions 调度情况影响。

### 2. 在前端使用云端数据

在工作台的 **秋招 → ⚙️ 数据源** 中选择云端 JSON 模式，并填写数据地址：

```text
https://raw.githubusercontent.com/Manggo3/workbuddy-recruit/main/recruit.json
```

也可以使用 CDN 地址（可能存在缓存延迟）：

```text
https://cdn.jsdelivr.net/gh/Manggo3/workbuddy-recruit@main/recruit.json
```

Fork 后请将地址替换为自己的 GitHub 用户名及仓库名。

云端模式下，感兴趣、已投递、手动新增及隐藏记录等个人操作保存在当前浏览器，不会直接修改 GitHub 上的公共数据文件。

### 3. 可选：部署静态前端

也可以在仓库 **Settings → Pages** 中选择从分支部署（Deploy from a branch），指定 `main` 分支及根目录 `/ (root)`，发布后使用 GitHub 提供的 Pages 地址访问。

GitHub Pages 仅托管静态前端，不运行 `server.js`，因此使用秋招模块时需要切换到云端 JSON 模式。是否已启用 Pages 及实际访问地址以仓库设置为准。

## 技术架构

项目采用原生前端与可选本地后端相结合的结构，将个人数据管理与招聘数据采集分开。

```mermaid
flowchart TD
    A["WorkBuddy Web 工作台"] --> B["日程 / 财务 / 健身 / 饮食 / 待办"]
    B --> C[("浏览器 localStorage")]
    A --> D["校招追踪模块"]
    D --> E{"数据源选择"}
    E -->|本地模式| F["Node.js HTTP API"]
    F --> G[("本地 recruit.json")]
    H["本地定时采集 / 命令行采集"] --> G
    E -->|云端模式| I["GitHub Raw / CDN"]
    I --> J[("仓库 recruit.json")]
    K["GitHub Actions"] --> L["招聘采集脚本"]
    L --> J
    M["RSS / 可用的搜索接口"] --> H
    M --> L
    D -->|云端个人标记| C
```

### 技术栈

| 层级 | 技术与实现 |
| :--- | :--- |
| 前端 | HTML5、CSS3、原生 JavaScript |
| 后端 | Node.js、内置 HTTP / HTTPS / File System 模块 |
| 数据存储 | localStorage、JSON 文件 |
| 自动化 | GitHub Actions、Cron 调度、自动提交 |
| 数据来源 | RSS、可选的 Bing Web Search 接口 |
| 部署方式 | 本地 Node.js 服务、可选 GitHub Pages 静态托管 |

### 项目结构

```text
workbuddy-recruit/
├── index.html                 # 工作台页面及模块结构
├── styles.css                 # 界面样式、主题与响应式布局
├── app.js                     # 前端交互、数据存储与渲染
├── server.js                  # 本地 HTTP 服务及招聘采集
├── config.json                # 服务及招聘来源配置
├── recruit.json               # 招聘信息数据文件
├── scripts/
│   └── fetch-recruit.mjs      # 独立云端采集脚本
├── .github/
│   └── workflows/
│       └── recruit-daily.yml  # 云端定时采集工作流
└── README.md
```

### 本地 API

| 方法 | 路径 | 功能 |
| :--- | :--- | :--- |
| GET | `/api/recruit` | 获取招聘列表 |
| POST | `/api/recruit` | 手动添加招聘信息 |
| PATCH | `/api/recruit/:id` | 更新指定招聘记录 |
| DELETE | `/api/recruit/:id` | 删除指定招聘记录 |
| POST | `/api/recruit/fetch` | 触发一次招聘采集 |

以上接口仅由本地 Node.js 后端提供，静态托管模式不提供这些接口。

## 数据与隐私

- **日常数据：** 日程、财务、健身、饮食及待办保存在当前浏览器的 localStorage 中，不会自动同步到其他设备。
- **备份范围：** 页面支持上述五类日常数据的 JSON 导出与恢复；招聘数据、云端个人标记和界面设置不包含在当前备份文件内。
- **本地招聘数据：** 招聘记录和投递标记保存至本地 `recruit.json`，如向公开仓库提交该文件，个人标记也可能随之公开。
- **云端招聘数据：** 公共 JSON 可以被仓库访问者读取，个人操作仅保存在当前浏览器。
- **安全限制：** 当前本地 HTTP 服务没有认证与多用户隔离，仅适合个人或可信环境使用。不要在公开配置、招聘记录或提交历史中保存密钥、联系方式、私人备注等敏感信息。

## 常见问题

**Q：为什么校招列表没有数据？**

默认配置没有启用实际采集来源，仓库中的招聘列表也可能为空。请配置有效 RSS 源，执行 `node server.js fetch` 或手动运行 GitHub Actions，然后刷新页面。也可以直接手动添加记录。

**Q：为什么静态页面提示后端未连接？**

默认数据源为本地后端。请通过 `http://localhost:8080` 访问已启动的 Node.js 服务，或将数据源切换为可访问的云端 JSON。

**Q：点击刷新后为什么没有新增招聘信息？**

页面刷新主要读取当前数据源中的已有记录，不等同于重新采集。请先运行采集命令或 GitHub Actions，再刷新列表；使用 CDN 时还需考虑缓存延迟。

**Q：更换浏览器或设备后，原来的数据在哪里？**

日常数据和云端个人标记依赖浏览器本地存储，不会自动跨设备同步。更换设备前请导出日常数据，并单独备份本地招聘数据。

## 反馈与维护

欢迎通过 [Issues](https://github.com/Manggo3/workbuddy-recruit/issues) 提交问题、功能建议及改进意见。提交时建议附上复现步骤、运行环境和相关错误信息，避免包含个人数据及 API 密钥。

当前仓库尚未提供独立的 LICENSE 文件；代码的使用与再分发权限以仓库所有者后续声明为准。

---

<div align="center">

**WorkBuddy — 让日常安排与求职进度更加清晰。**

</div>
