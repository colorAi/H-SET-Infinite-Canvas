# H-SET Infinite Canvas

> A closed-source desktop workspace for AI visual production, storyboard planning, asset management, and node-based image/video generation.

[中文文档](docs/zh-CN/README.md) · [Preview Gallery](docs/previews/README.md) · [Releases](https://github.com/colorAi/H-SET-Infinite-Canvas/releases)

**Repository version:** 2.1.2

![H-SET Infinite Canvas workspace](docs/previews/images/00-workbench-overview.png)

## Overview

H-SET Infinite Canvas helps creative teams move from an idea to a visual production plan inside one desktop workspace. It brings script writing, storyboard breakdown, media assets, AI prompts, image generation, video generation, team material libraries, and project archives into a zoomable canvas.

This repository is used for client distribution, product screenshots, and download notes. It is not an open-source code repository. Source code, internal implementation details, and commercial logic are not published here. The source may become public someday; stay tuned. Individuals or teams who want to modify H-SET Infinite Canvas into their own product can contact the author to purchase a license.

## What It Is For

- AI short films, commercials, music videos, and storyboard-heavy visual work
- E-commerce teams producing product images, detail pages, lifestyle shots, and campaign visuals
- Brand and design teams that need reusable characters, products, scenes, references, and visual styles
- Studios that want one interface for multiple AI providers, ComfyUI workflows, and shared asset libraries
- Teams that need local project control while still using managed cloud generation and shared storage

## Core Capabilities

### Visual Production Canvas

Create scripts, split storyboards, collect references, write prompts, generate images, generate videos, and keep the results connected on one infinite canvas. Nodes make the production chain visible, reusable, and easier to review with a team.

### Phantom AI Assistant

The built-in assistant can help draft scripts, break scripts into shots, extract assets, create prompt nodes, and assemble canvas workflows after user confirmation. It is designed to reduce repetitive setup while keeping creative control in the user’s hands.

### Local And Cloud Asset Libraries

Use local libraries for personal projects and offline organization, or use team cloud libraries for shared images, videos, audio, text, products, references, and project assets. Assets can be tagged, reused, and imported back into the canvas as generation inputs.

### Managed Cloud Generation

Administrators can configure AI providers, model lists, pricing, service endpoints, and cloud storage from the backend. Frontend users can then submit image, video, and text generation tasks without manually managing every provider API.

### E-Commerce Visual Production

Generate product hero images, detail-page visuals, lifestyle images, model shots, packaging images, infographics, social posts, and livestream materials. The workflow supports category-specific visual templates, style directions, and batch production.

### Courses And Learning Center

The client includes a film-industry learning center with structured courses, chapters, and production knowledge for teams that want to improve storyboard, shot design, and visual production methods while working.

### Admin And Team Operations

The backend supports account login, team creation, member management, generation logs, model/provider configuration, storage setup, and usage visibility. This makes it easier for studios and internal teams to control cost, access, and shared assets.

## Typical Workflow

1. Configure AI providers, model options, pricing, accounts, and object storage in the backend.
2. Sign in to the desktop client and create or join a team.
3. Create a project and import scripts, images, videos, products, or cloud assets.
4. Organize scripts, shots, prompts, references, and generated results on the canvas.
5. Generate images, videos, e-commerce visuals, or storyboard references with local or cloud services.
6. Save final materials to the local or cloud asset library for reuse.
7. Archive the project with its canvas, assets, scripts, shots, and generated outputs.

## Technical Snapshot

- **Desktop client**: Tauri 2, React, TypeScript, Vite
- **Workspace**: Infinite canvas, node workflows, media previews, project archives
- **Local storage**: Project directories, asset folders, local data persistence
- **Backend services**: Node.js services for accounts, teams, generation tasks, admin settings, and logs
- **Database**: SQLite for lightweight deployment and maintenance
- **AI integration**: Configurable text, image, and video providers, including custom endpoints and ComfyUI workflows

## Download

Download the latest client from [GitHub Releases](https://github.com/colorAi/H-SET-Infinite-Canvas/releases), or use the Quark Cloud Drive mirror when GitHub downloads are inconvenient.

- macOS and Windows builds are provided according to each release.
- Install the client following your operating system prompts.
- On first launch, configure your project directory, asset library directory, and AI service settings.
- Quark Cloud Drive: [https://pan.quark.cn/s/57af0a307540](https://pan.quark.cn/s/57af0a307540)
- Extraction code: `4BUA`

## Documentation

- [中文说明](docs/zh-CN/README.md)
- [Preview Gallery](docs/previews/README.md)
- [Version](VERSION)

## Community

Join the QQ group to discuss workflows, product usage, AI visual production, and release updates with other users.

<img src="docs/community/qq-group.png" alt="H-SET Infinite Canvas QQ group QR code" width="260">

## License And Source Code

H-SET Infinite Canvas is closed-source client software. This repository is used only for client releases, product screenshots, and download notes. The source code, internal implementation, and commercial logic are not published here yet.

The source may become public someday; stay tuned. For secondary modification, commercial licensing, source-code licensing, or turning H-SET Infinite Canvas into your own product, please find the author information inside the application and contact the author to purchase authorization.
