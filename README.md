<p align="center">
  <img src="https://img.shields.io/badge/Version-v1.0.0-blue?style=for-the-badge" alt="Version">
  <img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" alt="License">
  <img src="https://img.shields.io/badge/Zero_Dependencies-✓-success?style=for-the-badge" alt="Zero Dependencies">
  <img src="https://img.shields.io/badge/Platform-Cross--Platform-orange?style=for-the-badge" alt="Cross Platform">
</p>

<h1 align="center">💰 AgentCostLens</h1>

<p align="center">
  <strong>轻量级 AI Agent Token 成本实时可视化与智能优化仪表盘</strong><br>
  <em>Lightweight AI Agent Token Cost Real-time Visualization & Intelligent Optimization Dashboard</em>
</p>

<p align="center">
  <a href="#-项目介绍">简体中文</a> ·
  <a href="#-專案介紹">繁體中文</a> ·
  <a href="#-project-introduction">English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/🤖_AI_Models-7-blue">
  <img src="https://img.shields.io/badge/📊_Modules-8-purple">
  <img src="https://img.shields.io/badge/🎨_Themes-2-cyan">
  <img src="https://img.shields.io/badge/📱_Responsive-✓-green">
</p>

---

## 🎉 项目介绍

**AgentCostLens** 是一款专为 AI Agent 开发者和用户打造的 **Token 成本实时可视化与智能优化仪表盘**。在 AI Agent 多轮对话场景中，Token 消耗往往不可见、成本难以预估，AgentCostLens 通过实时可视化、智能预测和优化建议，帮助你 **全面掌控每一分 AI 开支**。

### 💡 灵感来源

随着 GPT-4o、Claude-3.5、GLM-5.1 等大模型的普及，AI Agent 的使用成本成为开发者和企业日益关注的问题。然而，市面上缺少一款轻量级、零依赖、开箱即用的成本管理工具。AgentCostLens 应运而生，填补了这一空白。

### ✨ 自研差异化亮点

- 🚀 **零依赖** — 纯 HTML/CSS/JS，单文件即可运行，无需安装任何环境
- 📊 **原生 Canvas 图表** — 不依赖 Chart.js 等第三方库，手绘所有可视化图表
- 🧠 **智能优化建议** — 基于实际使用模式，从 7 个维度自动生成优化方案
- 🌙 **亮色/暗色双主题** — CSS 变量管理，一键切换，所有图表自动适配
- 💾 **本地持久化** — 所有数据使用 localStorage 存储，隐私安全
- 📱 **响应式设计** — 完美适配桌面和移动端

---

## ✨ 核心特性

| 模块 | 功能描述 |
|------|---------|
| 📈 **实时 Token 流** | 模拟 AI Agent 多轮对话，动态折线图展示输入/输出/缓存 Token 实时流动 |
| 💰 **成本计算器** | 支持 **7 大模型**（GPT-4o、Claude-3.5-Sonnet、GLM-5.1、DeepSeek-V3 等）定价配置与实时成本计算 |
| 📋 **会话追踪** | 记录每次会话的 Token 消耗和成本，支持历史会话柱状图对比 |
| 📊 **成本预测** | 内置 **3 种预测算法**（线性回归、移动平均、指数平滑），预测未来成本趋势 |
| 💡 **优化建议** | 从模型选择、缓存利用、输出精简等 **7 个维度** 自动生成优化方案 |
| 📺 **模型对比** | 同一 Prompt 在不同模型下的成本/速度/质量一键对比 |
| 💳 **预算管理** | 设置每日/每月预算上限，实时进度条 + 超限告警 |
| 💾 **数据导出** | 支持 **CSV/JSON** 格式导出成本报告 |

---

## 🚀 快速开始

### 📋 环境要求

- 🌐 任何现代浏览器（Chrome 80+、Firefox 75+、Safari 14+、Edge 80+）
- 📡 **无需网络连接**（离线可用）
- 📦 **无需安装任何依赖**

### 🔧 安装步骤

**方式一：直接打开（推荐）**

```bash
# 克隆仓库
git clone https://github.com/gitstq/AgentCostLens.git

# 直接在浏览器中打开
open index.html
# 或
xdg-open index.html   # Linux
start index.html       # Windows
```

**方式二：本地服务器**

```bash
# 使用 Python
cd AgentCostLens
python3 -m http.server 8080

# 使用 Node.js
npx serve .

# 使用 PHP
php -S localhost:8080
```

然后访问 `http://localhost:8080` 即可。

### 🎯 一键运行

```bash
git clone https://github.com/gitstq/AgentCostLens.git && cd AgentCostLens && python3 -m http.server 8080
```

---

## 📖 详细使用指南

### 1️⃣ 实时 Token 流模拟

1. 在左侧面板选择要测试的 AI 模型
2. 在输入框中输入消息，点击「发送」
3. 观察右侧实时图表中 Token 消耗的动态变化
4. 也可使用 **快速测试** 按钮一键模拟不同场景：
   - 🧪 **简单问答** — 短文本对话
   - 📄 **长文本分析** — 大量 Token 消耗场景
   - 🔄 **多轮对话** — 自动模拟 4 轮连续对话

### 2️⃣ 成本计算器

1. 切换到「成本计算器」选项卡
2. 在左侧表格中配置各模型的 Token 单价（美元/百万 Token）
3. 在右侧快速计算面板中输入 Token 数量
4. 即时查看各模型的成本明细

### 3️⃣ 预算管理

1. 切换到「预算管理」选项卡
2. 设置每日和每月的预算上限
3. 系统会实时显示预算消耗进度
4. 超过 80% 显示橙色警告，超过 100% 显示红色告警

### 4️⃣ 数据导出

1. 切换到「数据导出」选项卡
2. 选择导出格式（CSV 或 JSON）
3. 选择导出范围（会话记录 / 每日汇总 / 全部数据）
4. 点击导出按钮即可下载

---

## 💡 设计思路与迭代规划

### 🎨 设计理念

AgentCostLens 遵循 **「轻量至上、隐私优先」** 的设计哲学：

- **零依赖架构** — 不引入任何第三方库，减少供应链风险
- **纯本地运行** — 所有数据存储在浏览器本地，不上传任何信息
- **渐进式体验** — 从简单的成本计算到复杂的预测优化，按需使用

### 🔧 技术选型

| 技术 | 选型原因 |
|------|---------|
| HTML5/CSS3/ES6+ | 零构建、零编译、浏览器原生支持 |
| Canvas API | 原生图表绘制，无需第三方图表库 |
| CSS Variables | 主题管理，支持亮色/暗色模式无缝切换 |
| localStorage | 本地数据持久化，隐私安全 |

### 🗺️ 后续迭代规划

- [ ] 🔗 **真实 API 对接** — 支持接入 OpenAI/Claude/GLM 等 API，实时获取实际 Token 消耗
- [ ] 📊 **更多图表类型** — 热力图、桑基图等高级可视化
- [ ] 🔔 **浏览器通知** — 预算超限桌面通知
- [ ] 🌐 **PWA 支持** — 离线安装为桌面应用
- [ ] 📈 **团队协作** — 多人共享成本数据
- [ ] 🔌 **插件系统** — 支持自定义模型定价和优化规则

---

## 📦 部署指南

### GitHub Pages 部署

```bash
# 仓库已配置 GitHub Pages
# 访问 https://gitstq.github.io/AgentCostLens/ 即可
```

### 任意静态托管

本项目为纯静态文件，可部署到任何静态托管服务：

- **Vercel** / **Netlify** — 直接拖拽上传
- **Nginx** / **Caddy** — 放入 `html` 目录即可
- **Cloudflare Pages** — 连接 GitHub 仓库自动部署

---

## 🤝 贡献指南

我们欢迎任何形式的贡献！🎉

### 📝 提交规范

请遵循 [Angular 提交规范](https://github.com/angular/angular/blob/master/CONTRIBUTING.md)：

```
feat: 新增功能
fix: 修复问题
docs: 文档更新
style: 样式调整
refactor: 代码重构
perf: 性能优化
test: 测试相关
chore: 构建/工具链
```

### 🐛 反馈问题

1. 在 [Issues](https://github.com/gitstq/AgentCostLens/issues) 中搜索已有问题
2. 如未找到，创建新 Issue 并附上：
   - 问题描述
   - 复现步骤
   - 浏览器版本
   - 截图（如有）

### 🔀 提交 PR

1. Fork 本仓库
2. 创建特性分支：`git checkout -b feature/amazing-feature`
3. 提交更改：`git commit -m 'feat: 新增某功能'`
4. 推送分支：`git push origin feature/amazing-feature`
5. 提交 Pull Request

---

## 📄 开源协议

本项目基于 [MIT License](LICENSE) 开源。

```
MIT License

Copyright (c) 2025 AgentCostLens

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.
```

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/gitstq">gitstq</a>
</p>

---

## 🇹🇼 專案介紹

**AgentCostLens** 是一款專為 AI Agent 開發者與使用者打造的 **Token 成本即時視覺化與智慧優化儀表板**。在 AI Agent 多輪對話場景中，Token 消耗往往不可見、成本難以預估，AgentCostLens 透過即時視覺化、智慧預測與優化建議，幫助你 **全面掌控每一分 AI 開支**。

### 💡 靈感來源

隨著 GPT-4o、Claude-3.5、GLM-5.1 等大模型的普及，AI Agent 的使用成本成為開發者與企業日益關注的問題。然而，市面上缺少一款輕量級、零依賴、開箱即用的成本管理工具。AgentCostLens 應運而生，填補了這一空白。

### ✨ 自研差異化亮點

- 🚀 **零依賴** — 純 HTML/CSS/JS，單檔案即可運行，無需安裝任何環境
- 📊 **原生 Canvas 圖表** — 不依賴 Chart.js 等第三方庫，手繪所有視覺化圖表
- 🧠 **智慧優化建議** — 基於實際使用模式，從 7 個維度自動生成優化方案
- 🌙 **亮色/暗色雙主題** — CSS 變數管理，一鍵切換，所有圖表自動適配
- 💾 **本地持久化** — 所有資料使用 localStorage 儲存，隱私安全
- 📱 **響應式設計** — 完美適配桌面與行動裝置

---

## ✨ 核心特性

| 模組 | 功能描述 |
|------|---------|
| 📈 **即時 Token 流** | 模擬 AI Agent 多輪對話，動態折線圖展示輸入/輸出/快取 Token 即時流動 |
| 💰 **成本計算器** | 支援 **7 大模型**（GPT-4o、Claude-3.5-Sonnet、GLM-5.1、DeepSeek-V3 等）定價配置與即時成本計算 |
| 📋 **會話追蹤** | 記錄每次會話的 Token 消耗與成本，支援歷史會話柱狀圖對比 |
| 📊 **成本預測** | 內建 **3 種預測演算法**（線性回歸、移動平均、指數平滑），預測未來成本趨勢 |
| 💡 **優化建議** | 從模型選擇、快取利用、輸出精簡等 **7 個維度** 自動生成優化方案 |
| 📺 **模型對比** | 同一 Prompt 在不同模型下的成本/速度/品質一鍵對比 |
| 💳 **預算管理** | 設定每日/每月預算上限，即時進度條 + 超限告警 |
| 💾 **資料匯出** | 支援 **CSV/JSON** 格式匯出成本報告 |

---

## 🚀 快速開始

### 📋 環境需求

- 🌐 任何現代瀏覽器（Chrome 80+、Firefox 75+、Safari 14+、Edge 80+）
- 📡 **無需網路連線**（離線可用）
- 📦 **無需安裝任何依賴**

### 🔧 安裝步驟

```bash
# 克隆倉庫
git clone https://github.com/gitstq/AgentCostLens.git

# 直接在瀏覽器中開啟
open index.html
```

### 🎯 一鍵運行

```bash
git clone https://github.com/gitstq/AgentCostLens.git && cd AgentCostLens && python3 -m http.server 8080
```

---

## 📖 詳細使用指南

### 1️⃣ 即時 Token 流模擬

1. 在左側面板選擇要測試的 AI 模型
2. 在輸入框中輸入訊息，點擊「發送」
3. 觀察右側即時圖表中 Token 消耗的動態變化
4. 也可使用 **快速測試** 按鈕一鍵模擬不同場景

### 2️⃣ 成本計算器

1. 切換到「成本計算器」分頁
2. 在左側表格中配置各模型的 Token 單價
3. 在右側快速計算面板中輸入 Token 數量
4. 即時查看各模型的成本明細

### 3️⃣ 預算管理

1. 切換到「預算管理」分頁
2. 設定每日和每月的預算上限
3. 系統會即時顯示預算消耗進度
4. 超過 80% 顯示橙色警告，超過 100% 顯示紅色告警

---

## 💡 設計思路與迭代規劃

### 🎨 設計理念

AgentCostLens 遵循 **「輕量至上、隱私優先」** 的設計哲學。

### 🗺️ 後續迭代規劃

- [ ] 🔗 **真實 API 對接** — 支援接入 OpenAI/Claude/GLM 等 API
- [ ] 📊 **更多圖表類型** — 熱力圖、桑基圖等進階視覺化
- [ ] 🔔 **瀏覽器通知** — 預算超限桌面通知
- [ ] 🌐 **PWA 支援** — 離線安裝為桌面應用

---

## 🤝 貢獻指南

我們歡迎任何形式的貢獻！🎉

### 📝 提交規範

```
feat: 新增功能
fix: 修復問題
docs: 文件更新
style: 樣式調整
refactor: 程式碼重構
```

### 🐛 回報問題

在 [Issues](https://github.com/gitstq/AgentCostLens/issues) 中建立新 Issue。

---

## 📄 開源協議

本项目基於 [MIT License](LICENSE) 開源。

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/gitstq">gitstq</a>
</p>

---

## 🇬🇧 Project Introduction

**AgentCostLens** is a **real-time Token cost visualization and intelligent optimization dashboard** built for AI Agent developers and users. In multi-turn AI Agent conversations, Token consumption is often invisible and costs are hard to estimate. AgentCostLens helps you **take full control of every cent of AI spending** through real-time visualization, intelligent prediction, and optimization suggestions.

### 💡 Inspiration

With the widespread adoption of models like GPT-4o, Claude-3.5, and GLM-5.1, AI Agent usage costs have become a growing concern for developers and enterprises. However, there's a lack of lightweight, zero-dependency, ready-to-use cost management tools. AgentCostLens was created to fill this gap.

### ✨ Differentiated Highlights

- 🚀 **Zero Dependencies** — Pure HTML/CSS/JS, runs from a single file, no installation needed
- 📊 **Native Canvas Charts** — All visualizations hand-drawn using Canvas API, no third-party chart libraries
- 🧠 **Smart Optimization** — Auto-generates optimization suggestions from 7 dimensions based on usage patterns
- 🌙 **Light/Dark Themes** — CSS variable management, one-click toggle, all charts auto-adapt
- 💾 **Local Persistence** — All data stored in localStorage, privacy-first
- 📱 **Responsive Design** — Perfectly adapts to desktop and mobile devices

---

## ✨ Core Features

| Module | Description |
|--------|-------------|
| 📈 **Real-time Token Flow** | Simulate AI Agent multi-turn conversations with dynamic line charts showing input/output/cache Token flow |
| 💰 **Cost Calculator** | Pricing configuration for **7 major models** (GPT-4o, Claude-3.5-Sonnet, GLM-5.1, DeepSeek-V3, etc.) with real-time cost calculation |
| 📋 **Session Tracking** | Record Token consumption and cost per session, with historical session bar chart comparison |
| 📊 **Cost Prediction** | Built-in **3 prediction algorithms** (linear regression, moving average, exponential smoothing) for cost trend forecasting |
| 💡 **Optimization Tips** | Auto-generate optimization suggestions from **7 dimensions** including model selection, cache utilization, and output refinement |
| 📺 **Model Comparison** | One-click comparison of cost/speed/quality across different models for the same prompt |
| 💳 **Budget Management** | Set daily/monthly budget limits with real-time progress bars and over-limit alerts |
| 💾 **Data Export** | Export cost reports in **CSV/JSON** format |

---

## 🚀 Quick Start

### 📋 Requirements

- 🌐 Any modern browser (Chrome 80+, Firefox 75+, Safari 14+, Edge 80+)
- 📡 **No internet connection required** (works offline)
- 📦 **No dependencies to install**

### 🔧 Installation

**Option 1: Direct Open (Recommended)**

```bash
# Clone the repository
git clone https://github.com/gitstq/AgentCostLens.git

# Open directly in your browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

**Option 2: Local Server**

```bash
cd AgentCostLens

# Using Python
python3 -m http.server 8080

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8080
```

Then visit `http://localhost:8080`.

### 🎯 One-Line Quick Start

```bash
git clone https://github.com/gitstq/AgentCostLens.git && cd AgentCostLens && python3 -m http.server 8080
```

---

## 📖 Detailed Usage Guide

### 1️⃣ Real-time Token Flow Simulation

1. Select the AI model to test in the left panel
2. Type a message in the input box and click "Send"
3. Watch the dynamic Token consumption changes in the real-time chart on the right
4. Or use **Quick Test** buttons to simulate different scenarios:
   - 🧪 **Simple Q&A** — Short text conversation
   - 📄 **Long Text Analysis** — High Token consumption scenario
   - 🔄 **Multi-turn Dialogue** — Automatically simulate 4 consecutive turns

### 2️⃣ Cost Calculator

1. Switch to the "Cost Calculator" tab
2. Configure Token unit prices for each model in the left table (USD per million Tokens)
3. Enter Token counts in the quick calculation panel on the right
4. View instant cost breakdowns for each model

### 3️⃣ Budget Management

1. Switch to the "Budget Management" tab
2. Set daily and monthly budget limits
3. The system displays real-time budget consumption progress
4. Orange warning at 80%+, red alert at 100%+

---

## 💡 Design Philosophy & Roadmap

### 🎨 Design Philosophy

AgentCostLens follows a **"Lightweight First, Privacy First"** philosophy:

- **Zero-dependency architecture** — No third-party libraries, reduced supply chain risk
- **Pure local execution** — All data stored locally in the browser, nothing uploaded
- **Progressive experience** — From simple cost calculation to complex prediction and optimization

### 🗺️ Roadmap

- [ ] 🔗 **Real API Integration** — Connect to OpenAI/Claude/GLM APIs for actual Token tracking
- [ ] 📊 **Advanced Charts** — Heatmaps, Sankey diagrams, and more
- [ ] 🔔 **Browser Notifications** — Desktop alerts for budget overruns
- [ ] 🌐 **PWA Support** — Install as a desktop app for offline use
- [ ] 👥 **Team Collaboration** — Shared cost dashboards for teams
- [ ] 🔌 **Plugin System** — Custom model pricing and optimization rules

---

## 📦 Deployment Guide

### GitHub Pages

The repository is configured for GitHub Pages deployment.

Visit: **https://gitstq.github.io/AgentCostLens/**

### Any Static Hosting

This project consists of pure static files and can be deployed to any static hosting service:

- **Vercel** / **Netlify** — Drag and drop upload
- **Nginx** / **Caddy** — Place in `html` directory
- **Cloudflare Pages** — Connect GitHub repo for auto-deployment

---

## 🤝 Contributing Guide

We welcome contributions of all kinds! 🎉

### 📝 Commit Convention

Follow the [Angular Commit Convention](https://github.com/angular/angular/blob/master/CONTRIBUTING.md):

```
feat: new feature
fix: bug fix
docs: documentation update
style: styling adjustment
refactor: code refactoring
perf: performance optimization
test: testing related
chore: build/toolchain
```

### 🐛 Report Issues

1. Search for existing issues in [Issues](https://github.com/gitstq/AgentCostLens/issues)
2. If not found, create a new Issue with:
   - Problem description
   - Steps to reproduce
   - Browser version
   - Screenshots (if applicable)

### 🔀 Submit PR

1. Fork this repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Commit changes: `git commit -m 'feat: add some feature'`
4. Push branch: `git push origin feature/amazing-feature`
5. Submit a Pull Request

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/gitstq">gitstq</a>
</p>
