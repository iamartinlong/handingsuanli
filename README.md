# 汉鼎算力 · 公司官网

> **把大模型算力落到每一间工作室和每一家门店。**

汉鼎算力公司介绍官网。基于《汉鼎算力公司介绍.pdf》梳理内容，采用单文件 HTML 实现，零外部依赖，可直接双击打开或用任意静态服务器托管。

## 页面一览

| 文件 | 风格 | 说明 |
|---|---|---|
| `index.html` | 青色科技风（主线） | 正式对外版本。10 个区块：导航 / Hero / 数字带 / 定位 / 业务线 / 整机 / 部署 / 边缘 / 场景 / 交付 CTA + 页脚。内置 **8 套可切换 Hero 背景**与 CTA 回声联动，偏好存本地。 |
| `v2-editorial.html` | 米白编辑部大字叙事 | 视口级大字标题、衬线斜体关键词、SVG 噪点、杂志式图版。 |
| `v2-brutal.html` | 触觉粗野主义 | 黑底 + 荧光黄绿、全等宽字、直角硬切、跑马灯横带。 |
| `v2-scroll.html` | 满屏滚动叙事 | 全屏章节、左侧 CHAPTER 进度点、逐行淡入、图片视差。 |
| `v2-glass.html` | 液态玻璃 Bento | 青紫粉流动色块、backdrop-filter 玻璃卡、Bento 网格。 |

四套 v2 为同一内容的不同展现形式预览版，未上线；主线内容以 `index.html` 为准。所有页面均**不含团队信息**。

## 目录结构

```
.
├── index.html            # 主线官网（线上版本）
├── v2-*.html             # 四套全新风格预览版
├── assets/               # 5 张 AI 渲染配图（PNG）
│   ├── hero-rack.png
│   ├── server.png
│   ├── deploy.png
│   ├── edge.png
│   └── studio.png
└── README.md
```

## 本地预览

直接双击 `index.html` 即可，或在仓库根目录起一个静态服务器：

```bash
# Python
python -m http.server 8080
# Node
npx serve .
```

浏览器打开 `http://localhost:8080/`，需要看其它版本就访问对应文件名（如 `/v2-glass.html`）。

## 线上地址

- GitHub Pages：<https://iamartinlong.github.io/handingsuanli/>（部署在 `main` 分支根目录）
- Gitea 镜像：<http://gitea.kankanba.top:18443/handing/website.git>

> 注意：`main` 分支推送会触发 GitHub Pages 重新构建。四套 v2 预览版在 `v2-preview` 分支，不上线。

## 技术实现

- **单文件 HTML**：CSS / JS / SVG 全部内联，无 CDN、无构建步骤、无运行时依赖。
- **响应式**：1440 / 768 / 390 三档断点实测无溢出。
- **双主题**：深浅主题各自独立 token，可切换。
- **动效**：Canvas 数据流 / 粒子汇聚 / 极光丝带等背景方案，IntersectionObserver 入场动画，`prefers-reduced-motion` 降级。
- **交互**：锚点高亮、滚动进度、Tab 切换、详情弹层。

## 内容来源

文案整理自《汉鼎算力公司介绍.pdf》，围绕三条业务线（AI 算力整机、本地化私有部署、边缘智能终端）与 4 步交付流程展开。配图为 AI 生成渲染图。
