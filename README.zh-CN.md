<p align="center">
  <img src="./docs/images/readme-cover.webp" alt="PPT Skill Gallery：投出光束的幻灯机" width="100%">
</p>

# PPT Skill Gallery

[English](README.md) · **中文**

**有主见的演示文稿 Skill。**

AI 做的幻灯片，大多看不出有人做过选择。这里的每个 Skill 只做一种风格，把让它成立的规则写清楚，再给 Agent 配好版式和检查工具，让它守得住。

## 01 · 黑场，电影感，近乎无声

<p align="center">
  <img src="./docs/images/demo-deck.webp" alt="六张黑色海洋主题幻灯片。封面写着 Restraint，其余依次是一张大幅照片、三个大数字、五个步骤、六图网格和一张简洁的表格。" width="100%">
</p>

<sub>真实输出。六张幻灯片全部用这个 Skill 自带的版式和照片制作：<a href="docs/demo/deck.html">查看源文件</a>。</sub>

[`spacex-ppt-skill`](spacex-ppt-skill/) 的灵感来自航天公司的路演：纯黑背景，一次一张照片，数字大到可以独自撑起一页。它适合发布会、融资和主题演讲，让观众听你说，而不是忙着读字。

**它不会打破的规则**

- **黑就是黑。** `#000`，不用深灰。
- **没有强调色。** 所有颜色都来自照片。
- **标题轻而疏朗。** 细体、宽字距，从不加粗。
- **一个主题贯穿到底。** 海洋、沙漠或夜空，选定就不换。
- **文字落在黑色上。** 照片在文字开始之前就已淡出。

**你的 Agent 会得到**

- **13 种可直接复制的版式：** 封面、数据、表格、图表、图片网格等。
- **统一的照片：** 从 Pexels 取图，再压暗、降饱和，看起来像同一组拍摄。
- **溢出检查：** 逐页指出被裁掉的文字，在你看到之前就能改好。

## 做一份

```bash
npx skills add https://github.com/MavCui/ppt-skill-gallary
```

```text
用 spacex-ppt-skill 把这份大纲做成 10 页发布会幻灯片。
主题用冰川，每页不超过 20 个字。
```

你会得到一份 PDF、每页一张 4K 图片，以及背后的 HTML 源文件。获取新照片需要免费的 Pexels 密钥；仓库已附六张海洋照片，可以先用起来。

<details>
<summary><strong>环境要求与手动安装</strong></summary>

- **Chrome 或 Edge**，会自动查找；找不到时设置 `CHROME_PATH`。
- **Python 3** 和两个依赖：`pip install -r spacex-ppt-skill/requirements.txt`
- **免费的 [Pexels API 密钥](https://www.pexels.com/api/)**，用于获取新照片。放在 `spacex-ppt-skill/scripts/pexels_key.txt`，Git 会忽略这个文件。

手动安装时，把 `spacex-ppt-skill/` 复制到 Agent 的 Skill 目录，例如 `~/.codex/skills/`。

自己渲染这份演示：

```bash
python3 spacex-ppt-skill/scripts/render_deck.py docs/demo/deck.html --out out
```

</details>

## 它适合你的演示吗

**适合：** 幻灯片用来配合演讲，故事可以靠几个词和有力的数字讲清楚。

**不适合：** 同事需要在 PowerPoint 里继续编辑。输出是 PDF 和图片，不是 `.pptx`。信息密集的报告也不合适。

中文会使用系统里的细体字，请在实际渲染的电脑上确认效果。

---

独立项目，与 SpaceX 没有从属或授权关系。使用下载的照片时，请保留随附的 `CREDITS.txt`。

## 许可证

采用 [PolyForm Noncommercial 1.0.0](LICENSE) 许可：可用于个人、研究和教育等非商业用途，**禁止商用**。

自带的 Archivo 和 Saira 字体沿用各自的 [SIL Open Font License](spacex-ppt-skill/assets/fonts/)。照片遵循其来源的条款，不在本许可证范围内。
