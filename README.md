<h1 align="center">👋 你好，我是外脑玩家（Haaper）</h1>

<p align="center"><strong>TALOS 创作者 · 个人知识管理与 AI 工作流</strong></p>

我做 TALOS 时，关心两个具体的问题：写方案时，能不能找回当初记下的原文？隔一段时间重开项目，能不能让 AI 接着上次的决定往下做？我用 Obsidian 和 Markdown 整理资料，再把实际用得上的方法做成模板和工具。

> I build TALOS to help people find the sources behind their notes and pick up work with AI where they left off.

## 2026 GitHub 年度回顾 / GitHub Wrapped

[![Hanhan758 的 GitHub Wrapped 2026](https://git-wrapped.com/api/github/wrapped-card?username=Hanhan758&theme=3)](https://git-wrapped.com/profiles/Hanhan758?theme=3)

## 外脑玩家 / Haaper 星链实验室 · Starlink Lab

2026 年 12 月起，我把正在推进的个人数据底座与 AI 工程项目开放出来，发起 **「外脑玩家 / Haaper 星链实验室」**——跟着真人一起做真项目，把方案讨论、真机实测与阶段成果公开沉淀，并通过三轨贡献墙（核心构建者 / 质量守门员 / 共建传播者）记录每一位参与者的贡献。[在线门户与贡献墙](https://hanhan758.github.io/haaper-starlink-portal/) · [门户源码](https://github.com/Hanhan758/haaper-starlink-portal)

### TalosBrain · 个人第二外脑全量通用部署包（主线旗舰 · v1.2.0）

一行命令在 **macOS / Windows / Linux** 搭出完整的本地个人第二外脑：8 大标准目录 + 11 套知识模板 + 4 大仿生引擎器官 + 10 大统一命令与本地 MCP + 跨 AI 适配层（Claude Code / Codex / Cursor / Antigravity）+ 预编译 Obsidian 驾驶舱插件，支持原地无损升级；同时合入本地前置端云异构双脑参考架构（`docs/sovereign-dual-brain/`）。[开源仓库与上手指南](https://github.com/Hanhan758/talosbrain) · [主权双脑架构 RFC](https://github.com/Hanhan758/talosbrain/tree/main/docs/sovereign-dual-brain) · [提交实测打卡](https://github.com/Hanhan758/talosbrain/issues/new/choose)

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/Hanhan758/talosbrain/main/install.sh | bash
```

```powershell
# Windows (PowerShell)
irm https://raw.githubusercontent.com/Hanhan758/talosbrain/main/install.ps1 | iex
```

- **卫星 01 · TalosBrain（现已开源）**：个人第二外脑基础包，10 分钟跑通「建库 → 写笔记 → 检索」最小闭环；
- **卫星 02 · MCP Lab（随后接力）**：全开源 MCP 标准协议跨宿主兼容测试套件与基准报告；
- **卫星 03 · TALOS GEB（内测筹备）**：基于 Rust + Tauri v2 的多终端智能体统一调度桌面。

## 开源协作 / Open source

### Magpie · 第 0853 号贡献者「供应商外交官」

<a href="https://raw.githubusercontent.com/Hanhan758/Hanhan758/main/assets/cards/magpie-0853.webp"><img src="assets/cards/magpie-0853.webp" alt="Magpie 官方贡献者金属卡，No. 0853，Hanhan758，供应商外交官" width="720"></a>

我的 GLM Coding Pro 套餐还在有效期内，Magpie 却显示「没有套餐」。我查到 ZCode 3.15 更改了套餐密钥的存放位置，把线索反馈给维护者 @yetone。修复发布后，我在 Magpie v0.1.1234 上复测，确认 5 小时额度和每周额度都恢复显示。[我的官方贡献卡](https://usemagpie.ai/c/hanhan758?lang=zh) · [排查与复测记录 #2130](https://github.com/yetone/magpie/issues/2130)

## 精选项目 / Selected projects

两张 TALOS 金属卡取自 2026 年 12 月 2 日的立项卡组，卡面保留了当时的项目状态。点击卡面可查看 4K 原图。

### TALOS 超级大脑 · 在 Mac 上试用资料库

<a href="https://raw.githubusercontent.com/Hanhan758/Hanhan758/main/assets/cards/talos-superbrain-0002.webp"><img src="assets/cards/talos-superbrain-0002.webp" alt="TALOS 超级大脑框架，No. 0002 黑金项目卡" width="720"></a>

可以从空白库开始，也可以把已有的 Obsidian 库或 Markdown 文件夹复制到新库。第一次试用，建议先在一篇笔记里写下一个独特的词，更新本地索引，再搜索这个词、点回原文。建库和本地检索都可以在没有模型 API 密钥的情况下使用。

早期 `candidate.22` 八插件测试包（原 `talos-superbrain-releases`，已归档）现已正式演进为全平台通用部署包 **TalosBrain v1.2.0**，支持 macOS、Windows 与 Linux 一行命令部署与原地无损升级。[前往 TalosBrain 主仓库](https://github.com/Hanhan758/talosbrain) · [下载最新全量包](https://github.com/Hanhan758/talosbrain/releases/latest)

### TALOS for Obsidian · 给已有笔记库加一个工作台

<a href="https://raw.githubusercontent.com/Hanhan758/Hanhan758/main/assets/cards/talos-plugin-0036.webp"><img src="assets/cards/talos-plugin-0036.webp" alt="TALOS Plugin，No. 0036 金色项目卡" width="720"></a>

在 Obsidian 桌面端查看待整理的资料、项目和任务，也可以从同一个工作台进入 AI 对话和「屈原」语音助手。**v0.4.22** 提供 macOS 和 Windows 安装包，源码按个人非商业许可开放。[插件与界面预览](https://github.com/WAINAO-Haaper/talos-plugin) · [下载安装包](https://github.com/WAINAO-Haaper/talos-plugin/releases/latest)

### TALOS Framework · 从一份模板看懂四层协同栈

如果想先看看 TALOS 怎样组织上下文与多智能体协作，可以打开基础模板，看看个人偏好、当前目标和项目笔记分别放在哪里。仓库统一收录了 Agent OS 核心宣言、系统关系图与最新发布的 **v0.7 正式版文稿**（双向认知对齐与四层协同栈），解释了背后的设计以及哪些决定应当由人来做。[v0.7 中文文稿](https://github.com/Hanhan758/talos-framework/blob/main/whitepaper/TALOS_Manifesto_v0.7.md) · [系统与应用关系](https://github.com/Hanhan758/talos-framework/blob/main/docs/agent-os/system-map.md) · [基础模板](https://github.com/Hanhan758/talos-framework/tree/main/template/minimal-talos) · [框架仓库](https://github.com/Hanhan758/talos-framework)

### TALOS Orbit · 给 Apple Silicon Mac 做的 AI 时代系统管家

用 AI 和多语言工具开发一段时间后，Cursor、Claude、Codex、Antigravity、Xcode 和各类包管理器的缓存会分散吃掉几十 GB 空间，但它们又和本地模型权重、记忆库、对话历史混在一起，不敢随便交给黑箱清理工具。**v2.5.1** 用 SwiftUI + Rust 单二进制原生引擎实现（约 6.1 MB，零 Python/Bash/Go 运行时依赖），提供空间气泡清理、AI 资产全景体检、孤立残留扫描、磁盘旭日轮盘、代码仓构建产物雷达、本地开发/Agent 端口雷达与 `orbit` 终端 CLI；所有清理都走硬编码 AI 资产黑名单、HMAC 签名计划和系统废纸篓可恢复，支持 Homebrew 一行安装，源码按个人非商业许可开放。[项目与实机截图](https://github.com/Hanhan758/talos-orbit) · [下载 v2.5.1](https://github.com/Hanhan758/talos-orbit/releases/latest)

### TALOS Antigravity 桌面工作台 · 在 Mac 和 Windows 上切换界面语言和主题

在 Mac 或 Windows 上安装官方 Google Antigravity 后，可以用这个非官方启动器切换中英文界面和工作台主题，也能在对话区查看上下文用量。[工作台截图与安装说明](https://github.com/Hanhan758/talos-antigravity-workbench)

### ArchPilot · 学会看懂 AI 的架构方案

这是一门面向零基础读者的独立六周课程。你可以跟着 TALOS-Lite 教学示例练习审阅 AI 提交的方案，再用配套清单检查自己的项目。[在线课程](https://hanhan758.github.io/arch-pilot/) · [课程仓库](https://github.com/Hanhan758/arch-pilot)

### TALOS DSH Plugins · DeepSeek Harness 公开插件合集

统一维护面向 DeepSeek Harness 的公开插件、开发规范与发布索引，包含「TALOS 教学画笔（`teaching-pen`）」语音白板插件（支持语音画图、课堂实时转写与多页 Excalidraw 画布）。[插件合集仓库](https://github.com/Hanhan758/talos-dsh-plugins) · [教学画笔子包](https://github.com/Hanhan758/talos-dsh-plugins/tree/main/packages/teaching-pen)

### GitHub Recap Video · 3D 项目年报视频生成 Skill

读取 GitHub 公开贡献数据或本地 JSON，自动生成 3D 项目年度回顾视频、原创卡点配乐与逐镜画面质检报告的 Agent Skill。[项目仓库与用法](https://github.com/Hanhan758/github-recap-video)

## 技术与交流 / Toolbox & contact

邮箱：[han747266@gmail.com](mailto:han747266@gmail.com) · 微信：`wadeonly`

常用工具：Obsidian · Markdown · Swift · Rust · Python · JavaScript · HTML · CSS

公众号「外脑玩家」。如果你也在用自己的资料和 AI 协作，欢迎带一个具体例子来聊：你当时想找什么、手头有什么资料、在哪一步卡住了？[项目讨论](https://github.com/Hanhan758/talos-framework/issues)
