# presentation-md

**Ask your AI agent for a slide deck. Pick a look from real previews. Get a deck you can present in the browser and edit in PowerPoint.**

[![npm version](https://img.shields.io/npm/v/@presentation-md/core)](https://www.npmjs.com/package/@presentation-md/core)
[![CI](https://github.com/isatimur/presentation-md/actions/workflows/ci.yml/badge.svg)](https://github.com/isatimur/presentation-md/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

<p align="center">
  <img src="docs/hero-demo.gif" alt="Decks made with presentation-md: a pitch, a brand story, a pricing deck and a keynote" width="820" />
</p>

🌐 **[See the gallery](https://presentation-md.vercel.app)** · **[Open Studio](https://presentation-md.vercel.app/studio)** (free editor in your browser, no install)

## What it does

You describe the talk. Your agent writes the deck.

- **Pick by looking, not by name.** The agent shows you three looks for your deck. You choose one.
- **75 themes.** From quiet editorial and Swiss grids to neon, retro and bold poster styles.
- **Real PowerPoint.** Export a `.pptx` where every text box stays editable. It also opens in Keynote and Google Slides.
- **Works in the agent you already use.** Claude Code, Cursor, Codex, Copilot and Gemini CLI.
- **Bring what you have.** Convert an old PowerPoint or a Markdown file. Turn your company's PowerPoint template into a theme.

## Install

One command. Pick your agent:

```bash
npx @presentation-md/install claude-code
# or: cursor | copilot | codex | gemini-cli | cli
```

In Claude Code you can also install it as a plugin. Send these as two separate messages:

```text
/plugin marketplace add isatimur/presentation-md
```

```text
/plugin install presentation-md@presentation-md
```

Restart your agent after you install.

## Make a deck

Ask in plain words:

```text
Make a Series A pitch deck for our AI infrastructure startup. Bold, not corporate.
```

Or type `/slides` and your brief in Claude Code.

The agent will:

1. Ask a few short questions about your talk, if it needs to.
2. Show you three looks: one safe, one bold, one surprising.
3. Build the deck in the look you pick.
4. Check it for overflow, contrast and weak slides, and fix what it finds.
5. Give you a link that opens the deck in Studio, where you can edit, present or download it.

## Convert a PowerPoint

```text
Turn board-deck.pptx into a presentation-md deck in a cleaner theme.
```

The agent imports your slides, text, images and speaker notes. Then you pick a new look.

## Themes

<p align="center">
  <img src="web/previews/wall/monolith-seriesa-title.png" alt="Monolith deck in the brutalist-acid theme" width="260" />
  <img src="web/previews/wall/atelier-brand-title.png" alt="Atelier No. 9 deck in the heritage-editorial theme" width="260" />
  <img src="web/previews/wall/gridsystems-studio-title.png" alt="Grid Systems deck in the swiss-typographic theme" width="260" />
  <br/>
  <img src="web/previews/wall/bounce-launch-title.png" alt="Bounce deck in the genz-bento theme" width="260" />
  <img src="web/previews/wall/retronet-demo-title.png" alt="RetroNet deck in the crt-terminal theme" width="260" />
  <img src="web/previews/wall/jellybean-launch-title.png" alt="Jellybean deck in the candy-pop theme" width="260" />
</p>

See all 75 themes, with example decks, in the [gallery](https://presentation-md.vercel.app/#gallery).

## Studio

[Studio](https://presentation-md.vercel.app/studio) is a free editor in your browser. Open an example or your agent's link, edit the slides, present full screen, and download HTML or PowerPoint. Nothing to install.

## For developers

Packages, the Deck JSON format, the MCP tools, adapters, import and export: see [docs/developers.md](docs/developers.md).

How it compares with other tools: [vs frontend-slides](https://presentation-md.vercel.app/vs/frontend-slides) · [vs Hallmark](https://presentation-md.vercel.app/vs/hallmark).

## More agent skills

Same idea, other documents. Each one is open source and works in the agent you already use.

- [menu-md](https://github.com/isatimur/menu-md): a print menu and a phone menu for your restaurant, café or bar.
- [invoice-md](https://github.com/isatimur/invoice-md): invoices and quotes you can print to PDF, with exact totals.
- [certificate-md](https://github.com/isatimur/certificate-md): a certificate for every name on your list.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT. See [LICENSE](LICENSE).
