# 02 · 设计系统（主线 index.html）

主线视觉沿用 `core-lab` 项目的设计 token：深色科技风、青色主色、网格光晕、发光描边。四套 v2 刻意脱离这套语言，见 [06 · 四套 v2 设计](06-v2-designs.md)。

## 设计来源

- 参考项目：`core-lab`，其 `docs/02-design-spec.md` 定义了原始 token（底色 #070B14、部件专属色、网格/光晕/发光描边、字体栈）。
- 本站是「公司介绍官网」，不是产品解剖页，因此只继承视觉语言（配色、网格、光晕、组件质感），不继承部件图鉴/启动链路等业务结构。

## 全局 token

```css
:root{
  --font-sans:"Noto Sans SC","PingFang SC","Microsoft YaHei",...system-ui,sans-serif;
  --font-mono:"Geist Mono","JetBrains Mono","SFMono-Regular",Consolas,...monospace;
  --maxw:1240px; --safe:100px; --r-card:16px; --r-step:14px;
  --ease:cubic-bezier(.22,.61,.36,1);
}
```

| token | 深色（默认） | 浅色 | 用途 |
|---|---|---|---|
| `--bg` | `#070B14` | `#F4F7FC` | 页面底色 |
| `--bg-soft` | `#0A1220` | `#FFFFFF` | 次级底 |
| `--card` / `--card-2` | `#0B1524` / `#0E1B2C` | `#FFFFFF` / `#F7FAFE` | 卡片 |
| `--line` / `--line-soft` | `rgba(53,230,255,.14)` / `rgba(120,160,200,.12)` | `rgba(11,132,196,.18)` / `rgba(16,36,58,.10)` | 描边 |
| `--text` / `--muted` / `--dim` | `#F2F7FF` / `#8FA3C0` / `#5F7392` | `#10243A` / `#4A6079` / `#6B7F96` | 文字层级 |
| `--cyan` | `#35E6FF` | `#0B84C4` | 主强调色（浅色降饱和避免刺眼） |
| `--blue` / `--purple` / `--green` / `--orange` | `#4C7DFF` / `#A78BFA` / `#3BE0A0` / `#FF9A4D` | 降明度提饱和版本 | 辅助色 |
| `--glow` | `0 0 26px rgba(53,230,255,.20)` | `none` | 发光（浅色关闭） |
| `--card-shadow` | `0 18px 48px rgba(0,0,0,.32)` | `0 8px 24px rgba(16,36,58,.09)` | 卡片投影 |
| `--grid-line` | `rgba(53,120,170,.075)` | `rgba(11,132,196,.065)` | 背景网格 |

**浅色版规则**（沿用 core-lab 画板 C）：去外发光改浅投影；霓虹青 `#35E6FF` → `#0B84C4`；主按钮墨色反转 `#04121A` → `#FFFFFF`；文字阴影全部去掉。

## 排版与栅格

- 内容宽度 `--maxw:1240px`，两侧安全边距 `--safe:100px`（小屏用媒体查询收窄）。
- `.section` 上下 padding `110px`；区块顶部分隔线为居中渐变（宽度 min(1100px,92%)）。
- 章节标题 `clamp(30px,3.2vw,46px)` / 700 / `-.02em`；Hero 主标题 `clamp(44px,4.6vw,68px)` / 800 / `-.03em`。
- 中文标题用无衬线，数字/编号/eyebrow 用等宽字体 `.mono` / `.eyebrow`。
- 字号体系：13（kicker/eyebrow）、14（正文基准）、16（hero-sub / 按钮）、30–68（标题）。
- 圆角：卡片 R16、步骤卡 R14、按钮 R10、小组件 R9。

## 关键组件

| 组件 | 类 | 要点 |
|---|---|---|
| 顶栏 | `.nav` | sticky 72px，`backdrop-filter:blur(18px)`，滚动加阴影；`.scroll-progress` 顶部 2px 渐变进度条 |
| 按钮 | `.btn-primary` / `.btn-ghost` | 48px 高，R10，hover 上浮 2px；主按钮青蓝渐变 + 发光 |
| 卡片 | `.card` 系 | 1px 细描边 + 投影 + hover 上浮；业务线卡可点击开弹层 |
| 图片容器 | `.figure .img-wrap` | **容器设 `aspect-ratio:16/9`，img 绝对定位 inset:0 填充**；不直接给 img 设 aspect-ratio（会被固有高度撑破） |
| Hero 视觉 | `.hero-visual` | 同上，`aspect-ratio:16/10`，img `object-fit:cover; object-position:center 48%` |
| 弹层 | `.modal` | 遮罩点击 / 关闭按钮 / ESC 三种关闭方式，焦点管理 |
| Tab | 场景区 | 键盘可切换，ARIA 属性齐全 |

## 背景与质感

- 全站背景网格：`body::before` 固定定位，80×80 网格，用 `mask-image` 从上到下渐隐。
- Hero 顶部径向光晕：`radial-gradient(ellipse at center, rgba(30,110,180,.20), transparent 68%)`。
- 区块顶部分隔线：`color-mix(in srgb, var(--cyan) 42%, transparent)` 的渐变。
- SVG 图标全部内联；favicon 用 `data:image/svg+xml` 内联，避免额外请求。

## 主题切换

- 根元素 `data-theme="dark|light"`，默认 dark；主题偏好存 `localStorage['corelab-theme']`（沿用 core-lab 的 key，与参考项目一致）。
- 切换用 `MutationObserver` 监听 `data-theme` 变化，重绘依赖主题的 Canvas 层。
- v2 各版使用独立 key：`v2-theme-editorial` / `v2-theme-brutal` / `v2-theme-scroll` / `v2-theme-glass`，避免互相冲突。

## 动效约束

- 统一缓动 `--ease:cubic-bezier(.22,.61,.36,1)`。
- `@media(prefers-reduced-motion:reduce)` 下把所有 animation/transition 压到 `.01ms`，只保留静态视觉。
- 入场动画用 `IntersectionObserver` 触发，不在滚动事件里做重计算。
- Canvas 动效按需启动：仅在对应背景方案激活时运行，离开时停止，避免常驻耗电。

## 复用清单

做新页面时建议直接复制 `index.html` 的 `<style>` 前 60 行（token + 基础组件），再按内容增删。改动 token 时**深浅两套必须同时改**，否则会出现主题切换后局部失色。
