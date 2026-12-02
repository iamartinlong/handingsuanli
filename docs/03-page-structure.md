# 03 · 页面结构与交互

所有版本（主线 + 4 套 v2）共用同一套 10 区块结构，差异只在视觉语言。本文描述结构语义与交互约定，具体实现以 `index.html` 为准。

## 结构骨架

```html
<div class="scroll-progress">           <!-- 顶部 2px 阅读进度 -->
<nav class="nav">                        <!-- sticky 顶栏 + 锚点 + 主题切换 + 汉堡菜单 -->
<section class="hero">                   <!-- 1 Hero -->
  <div class="hero-bg">                  <!-- 可切换背景层（见 05 文档） -->
  <div class="hero-inner">               <!-- 左文案 + 右主视觉 -->
  <div class="vs-switcher">              <!-- 方案切换器（主线特有） -->
<section class="stats">                  <!-- 2 数字带 -->
<section class="position">               <!-- 3 定位陈述 -->
<section id="business">                  <!-- 4 三条业务线（卡片 → 弹层） -->
<section id="machine">                   <!-- 5 算力整机 -->
<section id="deploy">                    <!-- 6 本地化部署 -->
<section id="edge">                      <!-- 7 边缘智能终端 -->
<section id="scenario">                  <!-- 8 应用场景（Tab） -->
<section id="delivery">                  <!-- 9 交付流程 -->
<section class="cta" id="contact">       <!-- 10 CTA（带背景回声） -->
<footer>                                 <!-- 页脚 -->
<div class="modal">                      <!-- 业务线详情弹层 -->
```

## 导航与锚点

| 锚点 | 对应区块 |
|---|---|
| `#business` | 三条业务线 |
| `#machine` | 算力整机 |
| `#deploy` | 本地化部署 |
| `#edge` | 边缘智能终端 |
| `#scenario` | 应用场景 |
| `#contact` | CTA / 联系方式 |

- `html{scroll-behavior:smooth; scroll-padding-top:88px}`——锚点跳转为平滑滚动，并留出顶栏高度避免标题被遮挡。
- 滚动时用 `IntersectionObserver` 判断当前区块，给对应导航链接加 `.active`（青色 + 2px 下划线）。
- 顶栏在滚动后加阴影；移动端（≤767px）导航链接收进汉堡菜单，点击展开。

## 交互组件

### 业务线弹层

- 触发：点击三条业务线任一卡片。
- 内容：kicker / title / 大图 / desc / 4 组 specs（数据见 [01 文档](01-content-source.md)）。
- 关闭：① 点遮罩 ② 点关闭按钮 ③ 按 ESC ④ 打开时记录触发元素、关闭后焦点归还。
- 滚动锁：打开时给 `body` 加 `.is-locked`（`overflow:hidden`），关闭时移除。
- 踩坑：`v2-brutal` 初版 ESC 只绑在 modal 元素上，document 派发事件无法触发；已改为 document 级兜底监听。新版本务必把 ESC 绑在 document 上。

### 场景 Tab

- 两个 tab：AI 工作室与漫剧团队 / 零售·餐饮·工厂。
- 支持键盘左右方向键切换，带 `role="tab"` / `aria-selected` 等属性。
- 每个 tab 有独立配图与脚注，切换时同步更新。

### 主题切换

- 按钮在顶栏右侧，图标为内联 SVG（太阳/月亮）。
- 切换 `data-theme`，写入 localStorage；主线 key `corelab-theme`，v2 各版独立 key。
- 依赖主题的 Canvas 动效通过 `MutationObserver` 重绘，见 [05 文档](05-hero-variants.md)。

### 阅读进度条

- `.scroll-progress` 固定在顶部，width 随滚动百分比变化，颜色青→蓝→紫渐变 + 发光。

## 响应式断点

| 断点 | 处理 |
|---|---|
| ≥1440 | 完整布局，容器 1240px，两侧安全边 100px |
| 1024–1439 | 缩小安全边距，标题字号随 vw 收缩 |
| 768–1023 | 双栏改单栏或收窄，网格列数减少 |
| ≤767 | 导航收为汉堡菜单；Hero 上下堆叠；卡片单列；切换器默认折叠（避免挡图）；安全边降到 20–24px |

**验收标准**：1440 / 768 / 390 三档零横向溢出（`document.documentElement.scrollWidth <= clientWidth`）。

## 无障碍

- 所有按钮有 `aria-label` 或可读文本；图标按钮补充文字说明。
- `:focus-visible` 统一 2px 青色描边 + 3px offset。
- 装饰性元素（背景层、光晕）加 `aria-hidden="true"`。
- 仅视觉动画、`prefers-reduced-motion` 下全部停用。
- 弹层打开时焦点移入，关闭后归还原触发元素。
