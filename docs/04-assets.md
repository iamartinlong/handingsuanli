# 04 · 素材规范

## 图片清单

`assets/` 下 5 张 PNG，均由 ImageGen 生成，尺寸 1536×1024：

| 文件 | 内容 | 用在哪 |
|---|---|---|
| `hero-rack.png` | GPU 机架主视觉（深色底） | Hero 右侧主视觉 |
| `server.png` | 算力整机 | 业务线卡 1 / 弹层 1 / 整机区 |
| `deploy.png` | 私有化部署机房 | 业务线卡 2 / 弹层 2 / 部署区 |
| `edge.png` | 边缘智能终端小盒子 | 业务线卡 3 / 弹层 3 / 边缘区 |
| `studio.png` | AI 创作工作室 | 场景 Tab1 |

图注编号约定：`FIG. 02 — ON-PREMISE`、`FIG. 03 — EDGE BOX`、`FIG. 04 — AI STUDIO`（Hero 与整机不标 FIG.）。

## 构图约束（重要）

- 出图要求**横向构图**，主体落在**垂直中间带**——卡片图片位是宽幅 FILL 裁切（约 16:9），竖构图会被裁成一条。
- 统一风格：深色 `#070B14` 背景、青/蓝轮廓光、细网格地面反射、主体居中留白。
- 宽幅显示时右下角会露水印，已用本地 PNG 脚本按邻近像素覆盖处理（见下）。

## 图片比例修复模式（踩坑）

**错误做法**：给 `img` 直接设 `aspect-ratio:16/9`——img 有固有高度 1024，会被撑破，实际渲染成竖版。

**正确做法**：容器设比例，img 绝对填充：

```css
.figure .img-wrap{position:relative;aspect-ratio:16/9;overflow:hidden}
.figure .img-wrap img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover}

.hero-visual{position:relative;aspect-ratio:16/10;overflow:hidden}
.hero-visual img{position:absolute;inset:0;width:100%;height:100%;object-fit:cover;object-position:center 48%}
```

所有 `<img>`（首屏 Hero 除外）必须写 `loading="lazy"` 和 `width="1536" height="1024"`——后者是给浏览器预留布局空间，防跳版。

## 去水印记录

- 云去水印依赖安装失败，改用本地脚本 `.workbuddy/tmp/erase-watermark.mjs`（复用 Node PNG 编解码）。
- 水印 bbox：`(1415,963)–(1525,1013)`，用邻近像素覆盖，视觉无痕。
- 原图备份：`.workbuddy/tmp/hd-erased/backup/`。
- 若后续重新生成图片，需重新检查右下角并视情况处理。

## 换图/补图流程

1. 用 ImageGen 生成 1536×1024 横构图、深色底、主体居中的渲染图。
2. 检查右下角水印，必要时去水印。
3. 替换对应文件；若内容语义变了，同步更新 [01 文档](01-content-source.md) 的图片映射。
4. 用 CDP 在 1440 / 390 两档实测裁切效果（见 [07 文档](07-validation.md)），确认主体没被裁掉。
5. 四套 v2 与主线共用 `assets/`，换图会同时影响所有版本。
