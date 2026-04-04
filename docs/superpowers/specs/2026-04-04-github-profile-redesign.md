# GitHub Profile Redesign — Design Spec

## Overview

Redesign the `martintsan` GitHub profile README to reflect Ningfu's identity as an AI-native engineer with an altruistic mission: helping non-technical people master AI-era tools. The redesign adopts a clean, minimal, sectioned-scroll layout with theme-adaptive rendering (light/dark based on visitor's system preference).

## Identity & Tone

- **Identity**: AI-native engineer (not front-end engineer)
- **Tone**: Altruistic, approachable — not technically boastful
- **Tagline**: "Helping everyone build in the AI era" (or similar)
- **Core belief**: Technology should serve everyone, not just developers

## Layout: Sectioned Scroll

Vertical flow with clearly separated sections. Clean and minimal — whitespace does the work.

### Section 1: Hero

- **Name**: Ningfu.Z (h1, left-aligned)
- **Tagline**: "AI-Native Engineer · Helping everyone build in the AI era"
- **Visitor counter**: Right-aligned badge (komarev.com or similar)
- **Social links row**: Icon links with spacing
  - X (https://x.com/ningfudev)
  - LinkedIn (https://www.linkedin.com/in/martintsan)
  - Medium (https://medium.com/@nfzhde)
  - Personal website (https://ningfu.dev/)
  - Zhihu (https://www.zhihu.com/people/martinnett)
  - Juejin (https://juejin.cn/user/3781967736474477)
- **Removed**: Bilibili, WeChat QR, "Say HI" GIF, code.gif, GitHub issues CTA

### Section 2: About

Short paragraph (~2-3 sentences):
> I'm an AI-native engineer who believes technology should serve everyone, not just developers. With 10+ years of experience across full-stack development, blockchain, and Web3, I now focus on helping non-technical people master the tools and methods of this AI era.

### Section 3: Projects

Three equally featured project cards displayed in a table row:

| Project | Type | Description | Link |
|---------|------|-------------|------|
| X-Image | Open Source | Self-hosted AI image generation — "WordPress but for AI images." FastAPI + Next.js, text-to-image/image-to-image/inpainting | https://github.com/martintsan/X-Image |
| Memoher | Product | AI companion with persistent memory and evolving relationships, inspired by the movie Her | https://www.memoher.com/ |
| SlideStage | Product | Browser-based tool for recording professional course videos with slides, webcam, and annotations | https://www.slidestage.app/ |

### Section 4: Tech Stack

Three groups displayed as pill-style badges or icon rows:

**AI & Engineering:**
- Claude Code, Context Engineering, Harness Engineering, Skills, MCPs, Cursor, Prompt Engineering

**Languages & Frameworks:**
- TypeScript, React, Next.js, Python, FastAPI, Tailwind CSS

**Tools & Infra:**
- Docker, PostgreSQL, Vercel, Supabase, GitHub Actions, n8n, Obsidian

Note: HTML, CSS, JavaScript are implicit and omitted to keep it focused. Ruby on Rails, Surge, Adobe XD, Ubuntu, VSCode removed.

### Section 5: Experience

Compact, single-line format:
- 🏢 TheNetCircle · Wanxiang Blockchain · JD.com · DiningCity
- 🎓 Part-time instructor at Le Wagon

### Removed Elements

- GitHub streak stats widget
- "Say HI" greeting GIF (Giphy)
- code.gif animation
- GitHub issues CTA ("say 'hi'")
- Bilibili social link
- WeChat QR code display

## Theme Adaptation (Light/Dark)

The profile must render well in both light and dark GitHub themes, adapting to the visitor's system preference.

### Implementation approach:

1. **Text content**: Automatically handled by GitHub — no special markup needed.

2. **SVG social icons**: Provide two variants per icon (light/dark foreground colors), use `<picture>` with `prefers-color-scheme` media queries:
   ```html
   <picture>
     <source media="(prefers-color-scheme: dark)" srcset="images/icon-dark.svg">
     <source media="(prefers-color-scheme: light)" srcset="images/icon-light.svg">
     <img src="images/icon-light.svg" alt="icon" width="28">
   </picture>
   ```

3. **Badges/visitor counter**: Use theme-aware badge URL parameters where available.

4. **Alternative for simple cases**: Use `#gh-dark-mode-only` / `#gh-light-mode-only` image suffixes.

## Social Icons

### Keep (with updated SVGs for light/dark):
- LinkedIn (existing SVG, needs light/dark variants)
- Zhihu (existing SVG, needs light/dark variants)
- Juejin (existing SVG, needs light/dark variants)

### Add new:
- X (Twitter/X icon SVG, light/dark variants)
- Medium (Medium icon SVG, light/dark variants)
- Personal website / globe icon (SVG, light/dark variants)

### Remove:
- Bilibili (SVG can stay in images/ but won't be linked)
- WeChat (QR code image stays but won't be displayed)

## Tech Stack Badge Implementation

Use shields.io badges or simple text/image badges for the tech stack pills. Each badge should work in both themes. Options:

1. **shields.io badges**: `![Claude Code](https://img.shields.io/badge/Claude_Code-blue?style=flat-square)` — automatically theme-neutral
2. **Simple text in markdown table**: Lower maintenance, works in both themes automatically
3. **Custom SVG badges**: Most control, most maintenance

**Decision**: Use shields.io badges (`?style=flat-square`) for a clean, consistent look with minimal maintenance. These are theme-neutral by default.

## File Changes

### Modified:
- `README.md` — Complete rewrite with new layout and content

### Added:
- `images/x-dark.svg` — X icon for dark theme
- `images/x-light.svg` — X icon for light theme
- `images/medium-dark.svg` — Medium icon for dark theme
- `images/medium-light.svg` — Medium icon for light theme
- `images/globe-dark.svg` — Website icon for dark theme
- `images/globe-light.svg` — Website icon for light theme
- Light/dark variants for existing icons (linkedin, zhihu, juejin)

### Kept as-is:
- `images/martin-wechatqr.jpg` — Not displayed but preserved
- `images/bilibili.svg` — Not linked but preserved

### Can be removed (optional):
- `images/code.gif` — No longer used in layout
- `images/wechat.svg` — No longer used in layout
