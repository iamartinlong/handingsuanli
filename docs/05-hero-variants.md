# 05 · Hero 背景与动效

主线 `index.html` 内置 8 套可切换 Hero 背景方案，用户可在页面右下角切换器中选择，偏好存 localStorage。这是主线区别于 v2 预览版的特色功能。

## 方案清单

| 键 | 标号 | 名称 | 表现 |
|---|---|---|---|
| `flow` | A | 数据流网络 | Canvas 粒子连线流动（默认） |
| `grid` | B | 全息网格扫描 | 透视网格 + 扫描线 |
| `telemetry` | C | 示意遥测仪表 | HUD 仪表、跳变数字、波形 |
| `converge` | D | 粒子汇聚 | 粒子向中心聚拢 |
| `aurora` | E | 极光流场 | Perlin 流场极光 |
| `band` | F | 极光色带 | 三色 blob 缓动漂移 |
| `cursor` | G | 光标光斑 | 跟随鼠标的柔光 + 视差 |
| `chromatic` | H | 色差波动 | 色差 RGB 偏移波动 |

## 实现机制

```js
var VALID=['flow','grid','telemetry','converge','aurora','band','cursor','chromatic'];
// 初始化：读 localStorage['hd-hero-variant']，不在白名单则回退 flow
heroBg.setAttribute('data-variant',current);
ctaEl.setAttribute('data-variant',current);   // CTA 回声联动
syncOpts();
// 切换：更新两个元素的 data-variant + 写 localStorage
```

- CSS 用 `.hero-bg[data-variant="X"] .layer-X{opacity:1}` 控制显示，各 layer 有 `transition:opacity .9s var(--ease)` 平滑淡入淡出。
- 8 个 layer 全部预置在 DOM 中，只切 opacity，不动态创建——切换瞬时、无布局抖动。
- 只在激活对应方案时启动 Canvas 绘制循环，离开时停，避免常驻耗电。

## 联动设计（关键决策）

用户要求「除了 Hero，其它版块是否需要同步优化」的结论：**做轻量回声，不全文重做**。三处联动：

1. **CTA 回声**：`#contact` 带同样的 `data-variant`，内部 `.cta-echo` 按方案显示对应简化视觉（echo-flow / echo-grid / …）。浅色主题下统一降饱和 + 固定 opacity `.5`，避免抢文案。
2. **数字带流线**：数字带加 `@keyframes hd-statflow` 横向流光，呼应数据流方案。
3. **section 过渡**：区块顶部分隔线用青色渐变，与 Hero 的青色语言一致。

这样整页视觉连贯，但不把 8 套动效铺到每个区块（会过载、也违背 core-lab「一种视觉语言讲一个故事」的判断）。

## 主题与动效降级

- `MutationObserver` 监听 `data-theme`，切换主题时重绘 Canvas（深浅色用不同色值，如 cursor 光斑深色 `rgba(53,230,255,…)` / 浅色 `rgba(11,132,196,…)`）。
- `prefers-reduced-motion:reduce` 下所有 animation / transition 压到 `.01ms`，Canvas 动效不启动。
- G（光标光斑）在静止时也要可见：加常驻柔光 `::before`，鼠标移动时增强视差；后来补了 `.active-cursor` 类控制显隐。

## 方案迭代记录

- A–D 第一批：flow / grid / telemetry / converge。C 方案 HUD 初版与 badge 重叠，把 `.hud-1` 调到 `top:6%` 解决。
- E–H 第二批（用户要「更炫酷」）：aurora / band / cursor / chromatic。G 方案初版静止时不可见，补常驻柔光与视差。
- 移动端切换器默认折叠（加 `.collapsed`），避免展开挡住图片。

## 新增方案的步骤

1. 在 HTML 的 `.hero-bg` 里加 `<div class="layer layer-XXX">` 及内部元素。
2. CSS 加 `.hero-bg[data-variant="XXX"] .layer-XXX{opacity:1}`；浅色主题下补对应色值。
3. JS 的 `VALID` 数组加 `'XXX'`；切换器加一个 `<button data-variant="XXX">`。
4. CTA 回声加 `.echo-XXX` 并在 `.cta[data-variant="XXX"]` 规则里显示。
5. 若需 Canvas，在绘制函数里按 `current` 分支启动/停止。
6. 用 CDP 在深浅主题 × 1440/390 下实测（见 [07 文档](07-validation.md)）。
