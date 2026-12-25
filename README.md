<div align="center">

# Quote Card Studio · 金句卡片生成器

**纯前端 · 零依赖 · 完全离线** — 批量把文字和背景图变成可直接发布的图文卡片

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![No Dependencies](https://img.shields.io/badge/dependencies-0-brightgreen.svg)]()
[![Single File](https://img.shields.io/badge/build-none-blue.svg)]()
[![Offline](https://img.shields.io/badge/offline-100%25-orange.svg)]()

[快速开始](#-快速开始) · [功能](#-功能) · [在线体验](#-在线体验) · [使用技巧](#-使用技巧) · [贡献](#-贡献)

</div>

---

---

## 界面预览

![界面截图](screenshots/preview-ui.png)

<table>
<tr>
<td align="center"><img src="screenshots/card-classic.png" width="260"><br><sub>经典模板</sub></td>
<td align="center"><img src="screenshots/card-film.png" width="260"><br><sub>胶片模板</sub></td>
<td align="center"><img src="screenshots/card-warm.png" width="260"><br><sub>暖白模板</sub></td>
</tr>
</table>

## 这是什么

一个**双击就能用**的金句卡片生成器：左边粘贴文案（一行一条），右边选几张背景图，点一下批量导出 PNG/JPG。适合公众号图文、朋友圈、小红书、短视频封面等"文字 + 配图"的排版场景。

整个项目只有 `index.html` 一个文件——没有 npm、没有构建、没有后端、没有 CDN 请求。**图片和文字只在自己的浏览器里处理，不会上传到任何服务器。**

## 在线体验

已经启用 GitHub Pages，无需下载：

**https://zhuyanquan666-cell.github.io/quote-card-studio/**

> 手机浏览器同样可用，导出图片直接存到相册。

## 快速开始

```bash
git clone https://github.com/zhuyanquan666-cell/quote-card-studio.git
cd quote-card-studio
# 直接双击 index.html
```

也可以只下载 `index.html`，双击打开。无需安装任何东西。

## 功能

### 文案与输出
- **批量生成**：文案一行一条，一次导出全部卡片
- **背景轮换**：可选多张背景图，按顺序自动与文案一一配对，避免重复
- **四种画布尺寸**：1080×1440（3:4 公众号首图）、1080×1920（9:16 竖版）、1080×1080（1:1 方图）、1080×608（16:9 横版封面）
- **导出格式**：PNG（无损）/ JPG（可调质量，体积更小）
- **导出文件名**：自动取文案前 14 字 + 序号，便于批量归档

### 排版
- 中文**逐字折行**，不会把词从中间劈开
- 文字超长时**自动缩小字号**，并自动增加行距，保证不出界
- 6 款字体（微软雅黑 / 思源黑体 / 宋体 / 楷体 / 等线）
- 3 档字重、字色自选、居中或左对齐
- **文字描边**：颜色与粗细可调，适合压在高对比背景上
- 底部署名（如 `@老王讲道理`），可留空

### 背景处理
- **背景压暗** 0–85 级，保证文字在任何照片上都清晰
- **背景虚化** 0–20 px，让背景不过度抢戏
- 无背景图时自动生成一套深色渐变底
- **拖拽上传**：把图片直接拖到右侧画布即可

### 效率
- **4 套风格模板**：经典 / 暖白 / 胶片 / 喜庆，一键切换整套配色排版
- **设置持久化**：点"保存设置"写入 localStorage，下次打开自动恢复（含文案）
- **角标位**：上传二维码或 Logo，自动放在右下角
- 键盘 ← → 切换文案预览
- 实时预览，所见即所得

## 使用技巧

| 场景 | 建议参数 |
| --- | --- |
| 公众号首图 | 1080×1440，字号 64–76，压暗 40–55 |
| 中老年向金句图 | 字号 72–90，压暗 50+，加 4px 描边 |
| 文艺暖色调 | 暖白模板，字号 56–66，压暗 0–15，字体宋体 |
| 短视频竖版 | 1080×1920，压暗 45，背景虚化 6–10 |

- 批量导出时浏览器可能弹出"是否允许多个文件下载"，选择**允许**才能一次全部导出（个别浏览器需在地址栏图标处手动允许）
- JPG 质量 92 是体积与画质较平衡的值；低于 75 会出现明显色块
- 背景图建议准备 5–10 张同风格图片，轮换后整个图文系列观感统一

## 项目结构

```
quote-card-studio/
├── index.html                  # 全部功能，单文件实现
├── README.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── LICENSE
├── screenshots/                # 界面与成品卡片预览图
└── samples/
    ├── quotes-sample.txt       # 示例文案
    └── backgrounds/            # 3 张示例背景图（可直接试用）
```

## 技术说明

- 原生 HTML + CSS + Canvas 2D，无框架、无构建步骤
- 文字排版基于 `ctx.measureText` 逐字测量实现折行
- 图片通过 `URL.createObjectURL` 本地读取，`canvas.toBlob` 本地导出，全程不联网
- 兼容 Chrome / Edge / Firefox / Safari 的现代版本（需支持 Canvas 2D `filter`）

## 已知限制

- 不支持富文本（加粗片段、行内换行样式）
- 背景虚化依赖 Canvas `filter`，极老版本浏览器可能不生效
- 一次导出数量过多（>100 张）时部分浏览器可能限流

## 贡献

欢迎提交 Issue 与 Pull Request。开发前请先看 [CONTRIBUTING.md](CONTRIBUTING.md)。

想加的功能方向：

- [ ] 文字渐变 / 双色填充
- [ ] 一次批量导出 ZIP 打包
- [ ] 自定义模板的导入与导出（JSON）
- [ ] 九宫格拼图预览
- [ ] 简繁转换与竖排文字

## License

[MIT](LICENSE) © 2026 zhuyanquan666-cell
