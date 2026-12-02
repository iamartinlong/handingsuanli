# 07 · 验证方法

站点是单文件 HTML，没有构建步骤，验证靠「静态校验 + 无头浏览器实测」两层。脚本散落在 `.workbuddy/tmp/`（`verify-hd.mjs`、`cdp-hd-*.mjs`、`verify-v2.mjs`、`cdp-v2-*.mjs` 等），本文提炼可复用的检查项。

## 第一层：静态校验

用 Node 读 HTML 源码逐项检查，不启动浏览器：

| 检查项 | 方法 |
|---|---|
| JS 语法 | 提取每段 `<script>`，用 `new vm.Script(code)` 逐块编译 |
| CSS 括号平衡 | 数 `{` 与 `}` 数量是否一致 |
| 图片引用 | 正则提取 `src="assets/*.png"`，逐个检查文件存在 |
| 区块数量 | 数 `<section>` 或关键 id，确认 10 个区块齐全 |
| 文案齐全 | 检查关键文案存在（注意标签拆分误报，见下） |
| 硬约束 | 不含团队姓名/职务；联系方式保持占位；不含外部 CDN（`http://` / `https://` 资源引用） |
| 图片属性 | `loading="lazy"`（首屏除外）+ `width="1536" height="1024"` |
| 容器比例 | 图片外层有 `aspect-ratio` 且 img 绝对定位 |

> 静态校验脚本必须逐块编译 JS——整段 HTML 里曾漏写一个 `</script>`，只有逐块 `vm.Script` 才准确定位。

## 第二层：CDP 无头浏览器实测

用 Chrome DevTools Protocol 驱动无头浏览器，在 1440 / 768 / 390 三档视口检查：

| 检查项 | 判据 |
|---|---|
| 横向溢出 | `document.documentElement.scrollWidth <= clientWidth` |
| 图片加载 | `img.complete && naturalWidth > 0`；失败时强制 `img.decode()` 再判 |
| 主题切换 | 点主题按钮后 `data-theme` 变化，localStorage 写入正确 key |
| Tab 切换 | 点击/键盘切换后内容面板 hidden 状态正确 |
| 弹层 | 卡片点击打开；遮罩 / 关闭按钮 / ESC 三种方式都能关；焦点归还 |
| 移动端菜单 | ≤767px 汉堡可展开/收起；切换器默认折叠不挡图 |
| 滚动进度 | 滚动后进度条 width > 0 |
| 锚点高亮 | 滚动到区块后对应导航链接有 active 类 |
| 动效降级 | 模拟 `prefers-reduced-motion:reduce` 后无动画运行 |

## 常见误报（别被脚本骗了）

| 现象 | 真相 |
|---|---|
| `10 年+` 报缺失 | HTML 写成 `10<em> 年+</em>`，文本被标签拆开 |
| `先聊场景` 报缺失 | 同样被 `<em>` 拆分 |
| `一键` 报缺失 | 内容清单里本就没有这个词 |
| `img.complete=false` 但 `naturalWidth=1536` | headless 懒加载解码时序问题，强制 `decode()` 后全部可解码 |
| 后台 git 任务 `status=failed` | stdout 明确 `EXIT:0` 且分支 `[new branch]` 成功时要以 stdout 为准 |

## 交付前自检清单

```
[ ] 静态校验通过（JS 语法 / CSS 括号 / 图片存在 / 10 区块 / 硬约束）
[ ] 1440 / 768 / 390 三档零横向溢出
[ ] 深浅主题切换正常、各自 key 持久化
[ ] 弹层三种关闭方式 + 焦点管理
[ ] Tab 键盘可切换
[ ] 移动端菜单 / 切换器折叠
[ ] 图片主体未被裁掉（尤其宽幅裁切）
[ ] prefers-reduced-motion 下静态可用
[ ] 文案与 01 文档逐字一致
```

## 关键 bug 修复记录

- **图片渲染成竖版**：img 直接设 `aspect-ratio` 被固有高度撑破 → 改容器设比例、img 绝对填充（见 [04 文档](04-assets.md)）。
- **Hero 插入漏 `</script>`**：逐块语法校验才发现。
- **C 方案 HUD 与 badge 重叠**：`.hud-1` 调到 `top:6%`。
- **G 光标光斑静止不可见**：加常驻柔光 + 增强视差。
- **v2-brutal ESC 无效**：只绑在 modal 元素上，document 派发无法触发 → 加 document 级兜底监听。
