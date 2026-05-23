# H-SET Infinite Canvas / 幻影片场 2.0

[中文](#中文) | [English](#english) | [示例截图](#示例截图--screenshots)

## 中文

H-SET Infinite Canvas（幻影片场 2.0）是一款面向 AI 影像创作、分镜设计和素材管理的无限画布客户端。它把剧本、角色资产、分镜、提示词、图片生成、视频生成和工作流节点放在同一张可缩放画布上，让创作过程可以像搭建一条视觉生产线一样被组织、追踪和复用。

> 本仓库不是开源代码仓库。这里仅用于发布客户端、展示产品截图和提供下载说明。H-SET Infinite Canvas 的源代码、内部实现和商业逻辑不会在此仓库公开。

### 下载与安装

请前往本仓库的 [Releases](https://github.com/colorAi/H-SET-Infinite-Canvas/releases) 页面下载最新客户端安装包。

- macOS / Windows 客户端会按实际发布情况提供。
- 下载后按系统提示安装即可。
- 首次使用建议先在设置中配置项目目录、素材库目录和需要使用的 AI 服务接口。

### 主要能力

- **无限画布创作**：在同一张无限画布中组织剧本、分镜、图片、视频、参考素材和生成节点。
- **节点式工作流**：通过上传节点、分镜节点、提示词节点、图片生成节点、视频生成节点、素材节点等模块串联创作流程。
- **幻影 AI 助手**：可以根据创作需求自动拆解任务，生成剧本、拆分分镜、提取资产、创建生图节点，并在画布中搭建创作链路。
- **素材库管理**：支持把图片、视频、音频和文本素材整理到本地素材库，并按项目、标签和类型管理。
- **多模型接入**：支持配置不同的文本、图像和视频生成接口，适配多种 AI 创作服务。
- **本地项目管理**：项目、封面、生成结果和素材可保存到本地目录，方便长期整理和继续创作。

### 适合谁使用

H-SET Infinite Canvas 适合需要把 AI 生成能力嵌入实际创作流程的人：

- AI 短片、广告片、MV、剧情分镜创作者
- 需要管理角色、场景、道具、镜头参考的视觉团队
- 希望把剧本到分镜再到图像/视频生成串起来的创意工作者
- 使用 ComfyUI、图像模型、视频模型或自定义 API 的工作流用户

### 工作方式

你可以从一个剧本、一个创意 brief、一批参考图，或一个已有项目开始。H-SET 会把创作内容沉淀为画布上的节点：脚本可以拆成分镜，分镜可以生成提示词，提示词可以连接到图片或视频生成节点，生成结果又可以继续作为后续参考素材。

画布不是一次性聊天窗口，而是一个可以反复回看、继续编辑、整理和扩展的创作现场。

### 技术概览

H-SET Infinite Canvas 是一个桌面客户端应用，整体采用现代前端技术与本地桌面能力结合的方式构建：

- **桌面框架**：Tauri 2
- **界面框架**：React、TypeScript、Vite
- **画布与交互**：节点式画布、图像画布、3D/时间线相关能力
- **状态与本地工作流**：本地项目管理、素材目录管理、自动保存与本地文件读写
- **AI 接入**：支持配置文本、图像、视频生成服务，以及自定义接口

### 使用说明

1. 在 Releases 页面下载并安装客户端。
2. 打开应用后，先设置本地项目目录。
3. 如需整理素材，设置素材库目录。
4. 在设置中配置需要使用的 AI 服务商、接口地址和 API Key。
5. 新建项目，进入画布，开始创建节点或让幻影 AI 帮你搭建流程。

### 授权说明

本项目为闭源客户端软件。本仓库中的截图、说明文档、安装包和相关品牌内容仅供下载、展示和使用说明，不代表源代码开放授权。

如需二次开发、商用授权或源码授权，请在程序内获取作者信息并联系作者。

## English

H-SET Infinite Canvas is a closed-source desktop client for AI visual creation, storyboard planning, asset organization, and node-based generation workflows.

This repository is not an open-source code repository. It is used only for public client distribution, product screenshots, and usage notes. The source code, internal implementation, and commercial logic of H-SET Infinite Canvas are not published here.

### Download

Download the latest client from [GitHub Releases](https://github.com/colorAi/H-SET-Infinite-Canvas/releases).

- macOS / Windows clients are provided according to each release.
- Install the client following your operating system prompts.
- On first launch, configure your project directory, asset library directory, and AI service settings as needed.

### Features

- **Infinite canvas**: Organize scripts, storyboards, images, videos, references, and generation nodes in one zoomable workspace.
- **Node-based workflow**: Connect upload nodes, storyboard nodes, prompt nodes, image generation nodes, video generation nodes, and asset nodes into a reusable creative pipeline.
- **Phantom AI assistant**: Break down creative requests, draft scripts, split storyboards, extract assets, create image-generation nodes, and build canvas workflows.
- **Asset library**: Manage images, videos, audio, and text assets locally by project, tag, and type.
- **Multi-model integration**: Configure text, image, and video generation services through supported AI providers or custom endpoints.
- **Local project management**: Save projects, covers, generated outputs, and assets to local directories for long-term creative work.

### Technology Overview

H-SET Infinite Canvas is a desktop client that combines modern frontend technology with local desktop capabilities:

- **Desktop framework**: Tauri 2
- **UI stack**: React, TypeScript, Vite
- **Canvas and interaction**: Node-based canvas, image canvas, 3D/timeline-related capabilities
- **Local workflow**: Local project management, asset directories, autosave, and local file access
- **AI integration**: Configurable text, image, and video generation services, including custom endpoints

### License And Source Code

H-SET Infinite Canvas is closed-source client software. The screenshots, documents, installers, and brand materials in this repository are provided only for download, display, and product usage reference.

For secondary development, commercial licensing, or source-code licensing, please find the author information inside the application and contact the author.

## 示例截图 / Screenshots

### 启动页 / Launch Screen

![幻影片场 2.0 启动页](./1.png)

### 项目首页与素材库 / Project Home And Asset Library

![项目首页与素材库](./2.png)

### 画布与幻影 AI 自动执行 / Canvas And Phantom AI Automation

![画布与幻影 AI 自动执行](./3.png)
