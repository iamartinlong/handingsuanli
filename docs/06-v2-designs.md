# 06 · 四套 v2 设计

用户要求「脱离当前主风格，做全新炫酷版本，内容一样、只换展现形式」。四套方向全做，均为单文件、零依赖、10 区块、深浅双主题、1440/768/390 响应式。

## 设计研究结论

WebSearch 2026 Awwwards / 设计趋势：获奖站已从「堆粒子」转向「一种视觉语言讲一个故事」——动态排版、触觉粗野主义、滚动叙事是主流，通用粒子背景被判过时。主线正是深色科技 + 粒子路线，所以 v2 必须换视觉语言，而不是加倍堆动效。

## 四套对照

| 版本 | 视觉语言 | 主色 | 字体 | 特征 |
|---|---|---|---|---|
| `v2-editorial.html` | 米白编辑部大字叙事 | 米白 `#F4F1EA` / 墨 `#141414` / 青绿 `#0E6E60` | 无衬线 + 衬线斜体关键词 + 等宽 | 视口级 800 字重标题、SVG 噪点、竖线分栏、硬阴影 `8px 8px 0`、杂志图版 |
| `v2-brutal.html` | 触觉粗野主义 | 黑 `#0B0B0B` + 荧光黄绿 `#D8FF3E` | 全等宽 | 直角 1px 线、反色硬切 hover、跑马灯横带、无圆角 |
| `v2-scroll.html` | 满屏滚动叙事 | `#07080D` / 冰蓝 `#7CC8FF` | 无衬线 + 等宽编号 | 满屏章节、左侧 CHAPTER 进度点、逐行淡入、图片视差 |
| `v2-glass.html` | 液态玻璃 Bento | 浅 `#EEF2F8` / 深 `#0E1420` | 无衬线 + 等宽 | 青紫粉流动色块、`backdrop-filter` 玻璃卡、Bento 网格、高光扫过 |

## 设计 token 对照

**editorial**
```css
--bg:#F4F1EA; --paper:#FCFAF5; --ink:#141414; --accent:#0E6E60;
--shadow:8px 8px 0 var(--line);
--serif:Georgia,"Songti SC",serif;
/* 深色：--bg:#14110F; --accent:#63D2BC */
```

**brutal**
```css
--bg:#0B0B0B; --panel:#131312; --fg:#F5F5F0; --accent:#D8FF3E;
--on-accent:#0B0B0B; --mono:ui-monospace,...;
/* 浅色：--bg:#F5F5F0; --fg:#0B0B0B; --accent-text:#4B5C00 */
```

**scroll**
```css
--bg:#07080D; --bg-soft:#0C0E16; --ink:#EAF1FA; --ice:#7CC8FF; --cyan:#63E6D6;
--glow:rgba(124,200,255,.13); --shadow:0 24px 70px rgba(0,0,0,.5);
/* 浅色：--bg:#EEF1F6; --ink:#121A26; --ice:#2E6FA8 */
```

**glass**
```css
--bg:#EEF2F8; --ink:#182238; --glass-bg:rgba(255,255,255,.55);
--glass-border:rgba(255,255,255,.72); --accent:#2E7F92; --r-lg:24px;
/* 深色：--bg:#0E1420; --glass-bg:rgba(255,255,255,.06); --accent:#7ED8E8 */
```

## 共用约定

- **文案逐字一致**：内容来自 `.workbuddy/tmp/v2-content.md`，四版与主线不得出现措辞差异。
- **主题 key 独立**：`v2-theme-editorial` / `v2-theme-brutal` / `v2-theme-scroll` / `v2-theme-glass`，避免与原版 `corelab-theme` 冲突。
- **图片共用**：都引用同级 `assets/` 的 5 张图，不额外出图。
- **图片容器模式**：同样遵守「容器 aspect-ratio + img 绝对填充」，img 带 `loading="lazy"` 与 `width/height`。
- **交互齐全**：业务线弹层（三种关闭方式 + 焦点管理）、场景 Tab（键盘可切）、锚点平滑滚动、移动端菜单、ESC 兜底监听。
- **动效降级**：`prefers-reduced-motion` 下停动画。

## 分支与上线状态

- 四套文件在 `v2-preview` 分支（从 main 分出），**main / GitHub Pages 不含这些文件**。
- 推送命令：`git push gitea main v2-preview`（Gitea 两分支都有）；GitHub 因 schannel 问题，main 走 REST API 同步，v2-preview 通过 API 创建。
- 未上线：用户明确「推送，不用上线」。要上线需把选定版本合并进 main 或单独部署。

## 选择建议

| 场景 | 推荐 |
|---|---|
| 想做品牌官网、强调内容 | editorial |
| 想做技术/极客品牌、强记忆点 | brutal |
| 产品故事强、想要沉浸感 | scroll |
| 想保留科技感但更柔和现代 | glass |

四套都是完整可运行页面，选定后建议先做一轮真实设备测试再上线。
