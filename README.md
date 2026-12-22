# 艺术参考资料库

一个用于个人创作参考的艺术与设计视觉资料库。当前重点：按时代、地域、风格、门类、媒介、场景与服装要素，快速查找可参考的绘画、摄影、家具、建筑与服饰图像。

本仓库以 GitHub Pages 形式发布：  
`https://suuuuke.github.io/art-information001/`

> 说明：本资料库主要作为个人创作参考工具使用，公开访问是副产品。资料库中的内容不保证完整、准确或适用于任何特定目的，使用前请自行核实。

---

## 许可范围

本仓库采用**分层许可**。不同文件、不同内容适用不同许可，请勿把整个仓库简单理解为单一许可证。

| 文件 / 内容 | 适用许可 | 说明 |
| :--- | :--- | :--- |
| `index.html` 中的筛选、弹窗、布局、交互等代码逻辑 | **GPL v3.0** | 全文见根目录 `LICENSE` |
| `data.js` 中的 JavaScript 结构、加载方式、筛选/弹窗相关代码逻辑（如有） | **GPL v3.0** | 作为代码框架的一部分 |
| `data.js` 中的资料条目、标题、标签、描述、`note`、整理说明等数据内容 | **CC BY-NC 4.0** | 非商业使用，需署名 |
| `README.md` 等说明文字（除非另有注明） | **CC BY-NC 4.0** | 非商业使用，需署名 |
| `images/` 中的图片及外部引用图片 | **按每条资料的 `source` 与 `license` 字段为准** | 不适用上述统一许可；逐条核对原始许可 |

### 1. 代码部分：GPL v3.0

本仓库的代码框架，包括 `index.html` 中的筛选、弹窗、布局与交互逻辑，以及 `data.js` 中属于代码结构的部分，采用 **GNU General Public License v3.0**。

- 你可以为任何目的使用、修改和分发这些代码，包括商业用途。
- 如果你分发基于这些代码的修改版本，必须以 **GPL v3.0** 同样开源，并保留版权声明与 `LICENSE` 文件。
- 代码按“原样”提供，不提供任何明示或暗示的担保；作者不对使用代码造成的任何损害承担责任。
- GPL v3.0 全文见根目录 [`LICENSE`](./LICENSE)。

### 2. 内容与数据部分：CC BY-NC 4.0

本仓库中由项目维护者整理的内容与数据，包括 `data.js` 中的资料条目、标题、标签、描述、`note`、整理说明等，采用 **Creative Commons Attribution-NonCommercial 4.0 International（CC BY-NC 4.0）**。

- **允许**：为非商业目的复制、分享、改编、再组织这些内容与数据。
- **要求署名**：使用时请注明项目名、作者/用户名、原链接，并说明是否修改。
- **禁止商业使用**：未经单独许可，不得将这些内容与数据用于商业目的。
- **不适用于代码**：CC BY-NC 4.0 是内容许可证，不适用于本仓库的软件代码；代码部分适用 GPL v3.0。
- **不适用于图片**：图片许可按每条资料的 `source` 与 `license` 字段为准，不统一适用 CC BY-NC 4.0。

CC BY-NC 4.0 全文以 Creative Commons 官方文本为准：  
<https://creativecommons.org/licenses/by-nc/4.0/legalcode>

本地 `LICENSE-CONTENT.md` 待补充。

**建议署名格式**：

> 内容来自「艺术参考资料库」，作者：suuuuke，原链接：`https://suuuuke.github.io/art-information001/`，许可：CC BY-NC 4.0。如有修改，请注明“已修改”。

### 3. `data.js` 的边界说明

`data.js` 同时包含代码结构与整理数据，本仓库按以下方式区分：

- **数据内容**：资料条目中的 `title`、`period`、`continent`、`country`、`cultureArea`、`historicalEntity`、`style`、`category`、`medium`、`workDate`、`scene`、`costume`、`climate`、`source`、`license`、`note` 等字段中由维护者整理的文字与标签，适用 **CC BY-NC 4.0**。
- **代码结构**：`window.ART_DATA`、`window.ART_MOVEMENTS` 等 JavaScript 结构、加载方式，以及其中属于程序逻辑的部分，适用 **GPL v3.0**。

如果未来将纯数据拆分为 `data.json`，将代码逻辑拆分为 `app.js`，本 README 的许可范围将相应更新为：

- `app.js` 等代码文件：GPL v3.0；
- `data.json` 等数据文件：CC BY-NC 4.0；
- 图片：按每条 `source` 与 `license` 字段为准。

### 4. 图片与第三方素材

本仓库中的图片**不适用统一的 GPL 或 CC BY-NC 许可**。每张图片的许可状态以其资料条目中的 `source` 和 `license` 字段为准。

- 使用图片前，请逐条核对 `source` 与 `license`。
- 如果 `license` 标注为 `CC0`、`Public Domain`、`CC BY` 等，请遵守对应许可条件。
- 如果 `license` 标注为“待确认”或未标注，视为**仅限个人参考**，不授予公开再分发或商业使用许可。
- 引用外部图片 URL 不改变图片原来的许可状态；请勿移除水印、版权声明或来源信息。
- 如权利人认为某张图片的使用不当，请通过下方联系方式联系，我会尽快处理。

### 5. 商业使用与单独授权

- **代码商业使用**：可按 GPL v3.0 使用，但分发衍生代码时需遵守 GPL v3.0 的开源要求。
- **内容与数据商业使用**：CC BY-NC 4.0 禁止商业使用；如需商业使用，请单独联系获取许可。
- **图片商业使用**：请自行向图片权利人确认许可；本仓库不代为授予图片商业使用许可。

### 6. 免责声明

本资料库按“原样”提供，不保证内容的准确性、完整性、可用性或适合特定目的。资料库中的标签、年代、风格判断与来源信息仅作为创作参考，不构成法律意见或版权判断。使用者应自行核实图片与文字的版权状态，并自行承担使用风险。

### 7. 联系与贡献

- 项目维护者：suuuuke
- 联系方式：<https://github.com/suuuke/art-information001/issues>
- 如发现来源标注错误、许可信息有误或图片使用不当，请通过以上方式联系。
- 提交贡献或上传图片前，请确认你有权公开该素材，并注明来源与许可。

---

## 许可文件

- 代码许可：根目录 [`LICENSE`](./LICENSE)（GPL v3.0）
- 内容许可：Creative Commons 官方文本（CC BY-NC 4.0）；本地 `LICENSE-CONTENT.md` 待补充
- 图片许可：逐条见 `data.js` 中的 `source` 与 `license` 字段

最后更新：2026-12
