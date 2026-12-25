---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: c69cc6fc0d0661555331cd5c68f4e818_d9d489bf001e11f2a246525400de85a5
    ReservedCode1: NmFAkzcZJWGDOj+0dlCp40+pb6kHeUf3aJ3R8WPWOfQnVoseK4a3eVwg2SSePJ9Ct04WhEB8K8c9ouTsmWu1TomncYZHrCVmeT/P7HJtUydDHHtmG2hCJ0YFO4vGrdy+gtLUJVntsab0axSq+FKBBaUFmGoc7K08wwMztMVrFivlrVX/7WSqhZKG4fw=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: c69cc6fc0d0661555331cd5c68f4e818_d9d489bf001e11f2a246525400de85a5
    ReservedCode2: NmFAkzcZJWGDOj+0dlCp40+pb6kHeUf3aJ3R8WPWOfQnVoseK4a3eVwg2SSePJ9Ct04WhEB8K8c9ouTsmWu1TomncYZHrCVmeT/P7HJtUydDHHtmG2hCJ0YFO4vGrdy+gtLUJVntsab0axSq+FKBBaUFmGoc7K08wwMztMVrFivlrVX/7WSqhZKG4fw=
---

# Quote Card Studio · 金句卡片生成器

一个**零依赖、纯本地**的金句图文卡片批量生成工具。单文件 HTML，双击即用，不上传任何素材，不需要装环境、不需要命令行。

面向需要持续产出「文字 + 背景图」图文的公众号作者、内容创作者、读书博主。

---

## 为什么做这个

做金句图文时，最烦的不是写文案，是**重复排版**：一条文案开一次 PS、拖一次背景、调一次字、导一次图。做十条要花一两个小时。

这个工具把这件事压缩成三步：

1. 把文案按行粘贴进去（一行一条，几十条一起贴）
2. 选一批背景图（自动轮换）
3. 点「导出全部」

全部卡片按同一个视觉模板批量出图，PNG 格式，直接拖进公众号后台即可。

---

## 功能

- **批量文案**：一行一条金句，空行自动忽略，条数不限
- **背景轮换**：一次可选多张背景图，按顺序自动分配；不选背景时使用内置渐变
- **三种尺寸**：1080×1440（3:4 公众号首图）/ 1080×1920（9:16 竖版）/ 1080×1080（1:1 方图）
- **智能折行**：中文逐字测量折行，内容过长时自动缩小字号，不会溢出画面
- **可调参数**：字号、字体（雅黑 / 思源黑体 / 宋体 / 楷体 / 等线）、字重、文字颜色、背景压暗强度
- **底部署名**：可留空，留空则不绘制
- **批量导出**：一键导出全部卡片，文件名取金句前 14 字，便于后续对号入座
- **完全离线**：无网络请求、无 CDN、无追踪，图片读取走浏览器本地 `URL.createObjectURL`

---

## 使用方法

1. 下载本仓库，解压到任意文件夹
2. **双击 `index.html`**，用 Chrome / Edge 打开
3. 左上文本框粘贴金句（每行一条）
4. 点「选择图片」，可多选作为背景
5. 调字号、字体、压暗强度，右侧实时预览
6. 点「导出全部」，图片会进浏览器的默认下载目录

> 批量导出多张时，浏览器可能弹窗询问「是否允许下载多个文件」，点「允许」即可。

---

## 参数建议

| 场景 | 尺寸 | 字号 | 背景压暗 |
|---|---|---|---|
| 公众号首图 | 1080×1440 | 60–72 | 30–40 |
| 竖版短视频封面 | 1080×1920 | 70–90 | 40–55 |
| 朋友圈 / 九宫格 | 1080×1080 | 56–68 | 25–35 |

背景图偏亮（白墙、天空）时把压暗调高；背景本身已经偏暗时可降到 15 以下。

---

## 技术说明

- 纯原生 HTML + CSS + Canvas 2D，无框架、无构建步骤
- 文字折行基于 `CanvasRenderingContext2D.measureText` 逐字测量，对中英文混排做了保底处理
- 导出走 `canvas.toBlob('image/png')`，保留完整分辨率

---

## 已知限制

- 折行为逐字切分，超长英文单词不会被连字符断开（正常显示，只是不会在单词中间换行）
- 背景图仅存在内存中，刷新页面需重新选择
- 批量导出为主要浏览器的原生下载行为，若首次被拦截，需手动允许该站点多文件下载

---

## 贡献

欢迎提 Issue 和 PR。比较想要的方向：

- 文字描边 / 双色渐变字
- 底部进度点、二维码占位区
- 预设模板保存与导入（JSON）
- 导出 JPG 并压缩体积

---

## License

[MIT](./LICENSE)
*（内容由AI生成，仅供参考）*
