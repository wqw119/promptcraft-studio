# PromptCraft Studio

A lightweight, zero-dependency AI visual and video prompt workbench designed for rapid prototyping and structured **xAI Grok API / Imagine** workflows.

**[Live Demo](https://YOUR_USERNAME.github.io/promptcraft-studio/)** *(Replace with your GitHub Pages URL)*

---

## Why I Built This

Iterating on image and video generation prompts often turns into messy, unstructured text blocks. **PromptCraft Studio** provides a clean, single-file dark-mode studio to compose structured prompts, inspect real-time API JSON payloads, and organize shots into exportable storyboards—without any build step or heavy dependencies.

## Features

- **Structured Prompt Builder**: Combine core subjects with curated visual style presets, multi-select camera/motion cues, lighting moods, aspect ratios, and negative prompts.
- **Live xAI Grok API JSON Preview**: Automatically compiles your prompt settings into a syntax-highlighted JSON payload tailored for `/v1/images/generations` and video shot workflows.
- **Built-in Curated Examples**: Cycle through ready-to-use presets (Cyberpunk Tokyo Rain, Minimalist Product Ad, 35mm Sci-Fi Short) with one click.
- **Local Storyboard & Markdown Export**: Save favorite prompt configurations to browser `localStorage`, reload them anytime, or export the entire shot list as a clean `.md` storyboard.
- **Zero-Dependency Single-File Build**: Pure HTML, CSS, and vanilla JavaScript in a single `index.html`. Instant load, easy to fork and deploy anywhere.

## Quick Start

1. Clone or download this repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/promptcraft-studio.git
   ```
2. Open `index.html` directly in any modern browser—no `npm install` or build tools required.

### Deploy to GitHub Pages
1. Push `index.html` and `README.md` to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select `Deploy from a branch` and choose `main` (`/root`).
4. Save and visit your live URL in about a minute.

## Roadmap

- [ ] Direct **xAI Grok API** integration (BYOK) for live image/video generation previews inside the workbench.
- [ ] AI-assisted prompt expansion and shot-list breakdown using **Grok** text models.
- [ ] Shareable URL state encoding for collaborating on prompt presets.

## License

MIT License — feel free to use, modify, and build upon it.