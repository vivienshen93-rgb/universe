# 系统架构

## 总览

当前应用是静态客户端网页：浏览器加载 HTML、CDN 脚本和仓库内音乐文件；Three.js 在本地设备渲染场景，MediaPipe 在浏览器侧提供手部识别。仓库没有应用服务端或数据库。

```mermaid
flowchart LR
    Visitor[访客浏览器] --> Pages[GitHub Pages 静态托管]
    Pages --> HTML[index.html / particle-universe.html]
    HTML --> CDN[外部 CDN：Three.js 与手部识别依赖]
    HTML --> Music[仓库内 MP3 音乐文件]
    HTML --> Camera[用户授权的摄像头]
    HTML --> GPU[浏览器 WebGL / GPU 渲染]
    Camera --> Hands[浏览器端手部识别]
    Hands --> UI[手势状态与控制逻辑]
    UI --> GPU
    UI --> Music
```

## 技术栈

| 层次 | 当前实现 |
| --- | --- |
| 页面 | HTML、CSS、原生 JavaScript |
| 3D 渲染 | Three.js 与 WebGL |
| 手部识别 | HTML 中引用的 MediaPipe Hands 相关脚本 |
| 托管 | GitHub Pages |
| 数据持久化 | 未配置数据库或应用后端 |
| 依赖管理 | 无 package.json；部分运行时依赖通过 CDN 加载 |

## 目录结构

```text
/
├── index.html
├── particle-universe.html
├── music interstellar/
│   ├── 02 Cornfield Chase.mp3
│   ├── 04 Day One.mp3
│   ├── 05 Stay.mp3
│   └── 15 S.T.A.Y..mp3
└── docs/
    ├── PRD.md
    ├── ROADMAP.md
    ├── ARCHITECTURE.md
    ├── AGENTS.md
    ├── PROJECT_STATUS.md
    └── DECISIONS.md
```

## 主要数据流

1. GitHub Pages 返回静态 HTML。
2. 页面加载 CDN 上的 3D 与手势识别依赖。
3. Three.js 创建场景、粒子几何、材质和渲染循环。
4. 用户选择的形态、滑块、摄像头识别结果进入页面交互状态。
5. 页面更新粒子位置/颜色并由 WebGL 绘制。
6. 用户点击音乐控件后，浏览器从仓库相对路径加载相应 MP3。

## 部署方式

- 正式静态入口：仓库根目录的 `index.html`。
- 当前 GitHub Pages URL：<https://vivienshen93-rgb.github.io/universe/>
- 仓库历史记录显示 Pages 构建和部署由 GitHub Actions 托管工作流完成；静态站点无需自建服务器。
- 修改发布源文件后，Pages 会按仓库当前设置重新发布。具体分支和源目录以 GitHub 仓库 Settings → Pages 为准。
- 本地可使用任意静态 HTTP 服务器预览；请见根目录 README。

## 安全、隐私与外部依赖

- 摄像头访问由浏览器权限控制；页面功能应在用户授权后运行。
- 页面引入的第三方 CDN 脚本需要网络可达；其可用性和版本由外部服务影响。
- 音乐资源从仓库公开路径提供；上传或分发前应确认版权和许可。
- 仓库是公开的，因此源码和仓库资源可被访客读取。
