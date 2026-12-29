<p align="center">
  <img src="./docs/images/readme-cover.webp" alt="PPT Skill Gallery: a slide projector throwing light" width="100%">
</p>

# PPT Skill Gallery

**English** · [中文](README.zh-CN.md)

**Presentation skills with a point of view.**

Most generated decks look like nobody chose anything. Each skill here commits to one visual style, writes down the rules that make it work, and gives your agent the layouts and checks to hold to them.

## 01 · Black, cinematic, almost silent

<p align="center">
  <img src="./docs/images/demo-deck.webp" alt="Six black slides with ocean photography. The cover reads Restraint, a deck about its own rules. The others show one large photograph, three big numbers, five steps, a six-photo grid and a plain table." width="100%">
</p>

<sub>Real output. All six slides were built from this skill's own layouts and photos: <a href="docs/demo/deck.html">see the source</a>.</sub>

[`spacex-ppt-skill`](spacex-ppt-skill/) takes its cues from aerospace roadshows: pure black, one photograph at a time, and numbers large enough to carry a slide alone. It suits launches, fundraising and keynotes, where people should be listening to you instead of reading.

**The rules it won't break**

- **Black means black.** `#000`, never dark gray.
- **No accent color.** Every color comes from a photograph.
- **Light, wide capitals.** Headlines never go bold.
- **One theme, start to finish.** Ocean, desert or night sky. Pick one and stay there.
- **Words sit on black.** Photos fade out before the text begins.

**What your agent gets**

- **13 layouts to copy:** cover, statistics, tables, charts, image grids and more.
- **Matched photography:** pictures from Pexels, darkened and muted so they look like one shoot.
- **An overflow check:** clipped text is reported slide by slide, so it can be fixed before you see it.

## Make one

```bash
npx skills add https://github.com/MavCui/ppt-skill-gallary
```

```text
Use spacex-ppt-skill to turn this outline into a 10-slide launch deck.
Theme: glaciers. Keep every slide under 20 words.
```

You get a PDF, a 4K image of each slide, and the HTML behind them. Fetching new photos needs a free Pexels key; six ocean photos are included to start with.

<details>
<summary><strong>Requirements and manual setup</strong></summary>

- **Chrome or Edge**, found automatically. Set `CHROME_PATH` if it isn't.
- **Python 3** with two packages: `pip install -r spacex-ppt-skill/requirements.txt`
- **A free [Pexels API key](https://www.pexels.com/api/)** to fetch new photos. Keep it in `spacex-ppt-skill/scripts/pexels_key.txt`, which Git ignores.

To install by hand, copy `spacex-ppt-skill/` into your agent's skills directory, such as `~/.codex/skills/`.

Render the demo deck yourself:

```bash
python3 spacex-ppt-skill/scripts/render_deck.py docs/demo/deck.html --out out
```

</details>

## Is it right for your deck?

**Yes**, if the slides support a speaker, and the story fits in a few words and strong numbers.

**No**, if colleagues need to edit it in PowerPoint. The output is PDF and images, not `.pptx`. Dense reports are a poor fit too.

Chinese text uses a light font from your system, so check the result on the computer that renders it.

---

An independent project, not affiliated with or endorsed by SpaceX. Keep the `CREDITS.txt` that comes with downloaded photos.

## License

Source-available under [PolyForm Noncommercial 1.0.0](LICENSE). Personal, research and educational use is allowed; **commercial use is not**.

The bundled fonts, Archivo and Saira, keep their own [SIL Open Font License](spacex-ppt-skill/assets/fonts/). Photos stay under the terms of their source and are not covered by this license.
