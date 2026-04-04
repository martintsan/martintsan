# GitHub Profile Redesign Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Redesign the GitHub profile README to present Ningfu as an AI-native engineer with clean, minimal, theme-adaptive layout.

**Architecture:** Single README.md rewrite with SVG icon assets for social links (light/dark variants per icon). Tech stack uses shields.io badges. Theme adaptation via `<picture>` + `prefers-color-scheme` media queries.

**Tech Stack:** GitHub-flavored Markdown, HTML, SVG, shields.io badges

---

### Task 1: Clean Up — Remove Unused Assets

**Files:**
- Delete: `images/bilibili.svg`
- Delete: `images/wechat.svg`
- Delete: `images/martin-wechatqr.jpg`
- Delete: `images/code.gif`

- [ ] **Step 1: Delete the four unused files**

```bash
git rm images/bilibili.svg images/wechat.svg images/martin-wechatqr.jpg images/code.gif
```

- [ ] **Step 2: Commit**

```bash
git commit -m "chore: remove unused bilibili, wechat, and code.gif assets"
```

---

### Task 2: Create Light/Dark SVG Icon Variants for Existing Icons

**Files:**
- Modify: `images/linkedin.svg` → rename to `images/linkedin-light.svg`
- Create: `images/linkedin-dark.svg`
- Modify: `images/zhihu.svg` → rename to `images/zhihu-light.svg`
- Create: `images/zhihu-dark.svg`
- Modify: `images/juejin.svg` → rename to `images/juejin-light.svg`
- Create: `images/juejin-dark.svg`

The existing icons use brand-specific colors that work on light backgrounds. For dark mode, we need lighter/white versions for visibility.

- [ ] **Step 1: Rename existing icons to -light variants**

```bash
cd /Users/ningfu/Develop/martintsan
git mv images/linkedin.svg images/linkedin-light.svg
git mv images/zhihu.svg images/zhihu-light.svg
git mv images/juejin.svg images/juejin-light.svg
```

- [ ] **Step 2: Create linkedin-dark.svg**

Copy `linkedin-light.svg` and change the blue background fill `#007BB5` to `#0A66C2` (standard LinkedIn blue, works on dark) and keep white logo paths as-is. The icon is already a white-on-blue logo, which works on both themes. So actually the LinkedIn icon works on both — create the dark variant as a copy with identical content since the icon is self-contained with its own background:

Write `images/linkedin-dark.svg` with the same content as `images/linkedin-light.svg` (the icon has its own blue background so it's theme-independent).

```bash
cp images/linkedin-light.svg images/linkedin-dark.svg
```

- [ ] **Step 3: Create zhihu-dark.svg**

The existing zhihu.svg uses fill `#0E87EA` which is invisible on dark backgrounds. Create a white variant for dark mode.

Write `images/zhihu-dark.svg`: copy of zhihu-light.svg with fill changed from `#0E87EA` to `#FFFFFF`.

```bash
sed 's/fill="#0E87EA"/fill="#FFFFFF"/' images/zhihu-light.svg > images/zhihu-dark.svg
```

- [ ] **Step 4: Create juejin-dark.svg**

The existing juejin.svg uses fill `#006CFF` — not visible on dark backgrounds. Create a white variant.

Write `images/juejin-dark.svg`: copy of juejin-light.svg with fill changed from `#006CFF` to `#FFFFFF`.

```bash
sed 's/fill="#006CFF"/fill="#FFFFFF"/g' images/juejin-light.svg > images/juejin-dark.svg
```

- [ ] **Step 5: Verify all 6 icon files exist**

```bash
ls -la images/linkedin-*.svg images/zhihu-*.svg images/juejin-*.svg
```

Expected: 6 files (3 light, 3 dark).

- [ ] **Step 6: Commit**

```bash
git add images/
git commit -m "feat: add light/dark variants for linkedin, zhihu, juejin icons"
```

---

### Task 3: Create New Social Icons (X, Medium, Globe)

**Files:**
- Create: `images/x-light.svg`
- Create: `images/x-dark.svg`
- Create: `images/medium-light.svg`
- Create: `images/medium-dark.svg`
- Create: `images/globe-light.svg`
- Create: `images/globe-dark.svg`

- [ ] **Step 1: Create x-light.svg (black X logo for light mode)**

Write `images/x-light.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 1024 1024">
  <path d="M609.9 428.4L893.3 96h-67.1L579.8 384.6 378.3 96H96l297.1 432.4L96 880h67.1l259.6-301.8L633.7 880H916L609.9 428.4zm-91.9 106.8l-30.1-43-239.3-342.3h103.1l193.2 276.4 30.1 43 251.1 359.1H722.9L518 535.2z" fill="#14171A"/>
</svg>
```

- [ ] **Step 2: Create x-dark.svg (white X logo for dark mode)**

Write `images/x-dark.svg`: same path, fill `#FFFFFF`.

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 1024 1024">
  <path d="M609.9 428.4L893.3 96h-67.1L579.8 384.6 378.3 96H96l297.1 432.4L96 880h67.1l259.6-301.8L633.7 880H916L609.9 428.4zm-91.9 106.8l-30.1-43-239.3-342.3h103.1l193.2 276.4 30.1 43 251.1 359.1H722.9L518 535.2z" fill="#14171A"/>
</svg>
```

- [ ] **Step 3: Create medium-light.svg (black Medium logo for light mode)**

Write `images/medium-light.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 1024 1024">
  <path d="M576.6 512c0 159.1-128.9 288-288 288S0.6 671.1 0.6 512s128.9-288 288-288 288 128.9 288 288zm316.2 0c0 149.8-64.5 271.2-144 271.2S604.8 661.8 604.8 512s64.5-271.2 144-271.2 144 121.5 144 271.2zm125.2 0c0 134.2-22.7 243-50.6 243-28 0-50.6-108.8-50.6-243s22.7-243 50.6-243c28 0 50.6 108.8 50.6 243z" fill="#242424"/>
</svg>
```

- [ ] **Step 4: Create medium-dark.svg (white Medium logo for dark mode)**

Write `images/medium-dark.svg`: same path, fill `#FFFFFF`.

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 1024 1024">
  <path d="M576.6 512c0 159.1-128.9 288-288 288S0.6 671.1 0.6 512s128.9-288 288-288 288 128.9 288 288zm316.2 0c0 149.8-64.5 271.2-144 271.2S604.8 661.8 604.8 512s64.5-271.2 144-271.2 144 121.5 144 271.2zm125.2 0c0 134.2-22.7 243-50.6 243-28 0-50.6-108.8-50.6-243s22.7-243 50.6-243c28 0 50.6 108.8 50.6 243z" fill="#FFFFFF"/>
</svg>
```

- [ ] **Step 5: Create globe-light.svg (dark globe icon for light mode)**

Write `images/globe-light.svg`:

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 1024 1024">
  <path d="M512 64C264.6 64 64 264.6 64 512s200.6 448 448 448 448-200.6 448-448S759.4 64 512 64zm0 820c-205.4 0-372-166.6-372-372 0-89.2 31.3-171.1 83.5-235.3C271.4 336 344.5 376 428 376c46.2 0 89.4-12.4 126.7-34 37.3 21.6 80.5 34 126.7 34 83.5 0 156.6-40 204.5-99.3C938 340.9 884 448.4 884 512c0 205.4-166.6 372-372 372zm0-692c-45.8 0-88.5 12.2-125.5 33.5C421.7 258 470.8 280 524 280c49.5 0 95.4-19.2 129.5-49.5C618.5 204.2 568 192 512 192zm0 640c176.7 0 320-143.3 320-320S688.7 192 512 192 192 335.3 192 512s143.3 320 320 320z" fill="#24292f"/>
  <path d="M512 280c-128.1 0-232 103.9-232 232s103.9 232 232 232 232-103.9 232-232-103.9-232-232-232zm-156 232c0-20.1 3.8-39.3 10.7-57L472 560.3V620c0 22.1 17.9 40 40 40v73.5C410.3 718.2 356 642.1 356 512zm196 221.5V700c22.1 0 40-17.9 40-40v-40l100.7-100.7c2.1 13.5 3.3 27.3 3.3 41.4 0 118.3-66 221-156 260.8z" fill="#24292f"/>
</svg>
```

- [ ] **Step 6: Create globe-dark.svg (white globe icon for dark mode)**

Write `images/globe-dark.svg`: same paths, fill `#FFFFFF`.

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="200" viewBox="0 0 1024 1024">
  <path d="M512 64C264.6 64 64 264.6 64 512s200.6 448 448 448 448-200.6 448-448S759.4 64 512 64zm0 820c-205.4 0-372-166.6-372-372 0-89.2 31.3-171.1 83.5-235.3C271.4 336 344.5 376 428 376c46.2 0 89.4-12.4 126.7-34 37.3 21.6 80.5 34 126.7 34 83.5 0 156.6-40 204.5-99.3C938 340.9 884 448.4 884 512c0 205.4-166.6 372-372 372zm0-692c-45.8 0-88.5 12.2-125.5 33.5C421.7 258 470.8 280 524 280c49.5 0 95.4-19.2 129.5-49.5C618.5 204.2 568 192 512 192zm0 640c176.7 0 320-143.3 320-320S688.7 192 512 192 192 335.3 192 512s143.3 320 320 320z" fill="#FFFFFF"/>
  <path d="M512 280c-128.1 0-232 103.9-232 232s103.9 232 232 232 232-103.9 232-232-103.9-232-232-232zm-156 232c0-20.1 3.8-39.3 10.7-57L472 560.3V620c0 22.1 17.9 40 40 40v73.5C410.3 718.2 356 642.1 356 512zm196 221.5V700c22.1 0 40-17.9 40-40v-40l100.7-100.7c2.1 13.5 3.3 27.3 3.3 41.4 0 118.3-66 221-156 260.8z" fill="#FFFFFF"/>
</svg>
```

- [ ] **Step 7: Verify all 6 new icon files exist**

```bash
ls -la images/x-*.svg images/medium-*.svg images/globe-*.svg
```

Expected: 6 files.

- [ ] **Step 8: Commit**

```bash
git add images/
git commit -m "feat: add X, Medium, and globe social icons with light/dark variants"
```

---

### Task 4: Rewrite README.md — Hero Section

**Files:**
- Modify: `README.md` (complete rewrite, starting with hero)

- [ ] **Step 1: Write the hero section**

Replace the entire `README.md` with the hero section. This establishes the foundation that subsequent tasks build on.

```markdown
<a href="https://github.com/martintsan">
    <img align="right" src="https://komarev.com/ghpvc/?username=martintsan&label=Visitors&color=brightgreen&style=flat-square&logo=github" alt="github-visitors" />
</a>

# Ningfu.Z

**AI-Native Engineer · Helping everyone build in the AI era**

<p>
    <a href="https://x.com/ningfudev" target="_blank" title="X">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./images/x-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./images/x-light.svg">
            <img src="./images/x-light.svg" width="28px" alt="X"/>
        </picture>
    </a>&emsp;
    <a href="https://www.linkedin.com/in/martintsan" target="_blank" title="LinkedIn">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./images/linkedin-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./images/linkedin-light.svg">
            <img src="./images/linkedin-light.svg" width="28px" alt="LinkedIn"/>
        </picture>
    </a>&emsp;
    <a href="https://medium.com/@nfzhde" target="_blank" title="Medium">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./images/medium-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./images/medium-light.svg">
            <img src="./images/medium-light.svg" width="28px" alt="Medium"/>
        </picture>
    </a>&emsp;
    <a href="https://ningfu.dev/" target="_blank" title="Website">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./images/globe-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./images/globe-light.svg">
            <img src="./images/globe-light.svg" width="28px" alt="Website"/>
        </picture>
    </a>&emsp;
    <a href="https://www.zhihu.com/people/martinnett" target="_blank" title="Zhihu">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./images/zhihu-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./images/zhihu-light.svg">
            <img src="./images/zhihu-light.svg" width="28px" alt="Zhihu"/>
        </picture>
    </a>&emsp;
    <a href="https://juejin.cn/user/3781967736474477" target="_blank" title="Juejin">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="./images/juejin-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="./images/juejin-light.svg">
            <img src="./images/juejin-light.svg" width="28px" alt="Juejin"/>
        </picture>
    </a>
</p>
```

- [ ] **Step 2: Verify the README renders locally**

Open the file and visually inspect the markdown renders correctly with proper image paths.

```bash
cat README.md | head -50
```

- [ ] **Step 3: Commit**

```bash
git add README.md
git commit -m "feat: rewrite README hero section with theme-adaptive social icons"
```

---

### Task 5: Add About Section

**Files:**
- Modify: `README.md` (append after hero)

- [ ] **Step 1: Append the About section to README.md**

Add after the social links `</p>` tag:

```markdown

---

## About

I'm an AI-native engineer who believes technology should serve everyone, not just developers. With 10+ years of experience across full-stack development, blockchain, and Web3, I now focus on helping non-technical people master the tools and methods of this AI era.
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "feat: add About section to profile README"
```

---

### Task 6: Add Projects Section

**Files:**
- Modify: `README.md` (append after About)

- [ ] **Step 1: Append the Projects section to README.md**

Add after the About paragraph:

```markdown

## Projects

<table>
<tr>
<td width="33%" valign="top">

### [X-Image](https://github.com/martintsan/X-Image)
Self-hosted AI image generation — "WordPress but for AI images." Supports text-to-image, image-to-image, and inpainting.

![Open Source](https://img.shields.io/badge/Open_Source-blue?style=flat-square)

</td>
<td width="33%" valign="top">

### [Memoher](https://www.memoher.com/)
AI companion with persistent memory and evolving relationships, inspired by the movie *Her*.

![Product](https://img.shields.io/badge/Product-green?style=flat-square)

</td>
<td width="33%" valign="top">

### [SlideStage](https://www.slidestage.app/)
Browser-based tool for recording professional course videos with slides, webcam, and annotations.

![Product](https://img.shields.io/badge/Product-green?style=flat-square)

</td>
</tr>
</table>
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "feat: add Projects section with X-Image, Memoher, SlideStage"
```

---

### Task 7: Add Tech Stack Section

**Files:**
- Modify: `README.md` (append after Projects)

- [ ] **Step 1: Append the Tech Stack section to README.md**

Add after the Projects table:

```markdown

## Tech Stack

**AI & Engineering**

![Claude Code](https://img.shields.io/badge/Claude_Code-CC785C?style=flat-square)
![Context Engineering](https://img.shields.io/badge/Context_Engineering-CC785C?style=flat-square)
![Harness Engineering](https://img.shields.io/badge/Harness_Engineering-CC785C?style=flat-square)
![Skills](https://img.shields.io/badge/Skills-CC785C?style=flat-square)
![MCPs](https://img.shields.io/badge/MCPs-CC785C?style=flat-square)
![Cursor](https://img.shields.io/badge/Cursor-CC785C?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-CC785C?style=flat-square)

**Languages & Frameworks**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Tools & Infra**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![n8n](https://img.shields.io/badge/n8n-EA4B71?style=flat-square&logo=n8n&logoColor=white)
![Obsidian](https://img.shields.io/badge/Obsidian-7C3AED?style=flat-square&logo=obsidian&logoColor=white)
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "feat: add Tech Stack section with shields.io badges"
```

---

### Task 8: Add Experience Section

**Files:**
- Modify: `README.md` (append after Tech Stack)

- [ ] **Step 1: Append the Experience section to README.md**

Add after the Tech Stack section:

```markdown

## Experience

🏢 **TheNetCircle** · **Wanxiang Blockchain** · **JD.com** · **DiningCity**

🎓 Part-time instructor at **Le Wagon**
```

- [ ] **Step 2: Commit**

```bash
git add README.md
git commit -m "feat: add Experience section to profile README"
```

---

### Task 9: Final Review and Cleanup

**Files:**
- Review: `README.md`
- Review: `images/` directory

- [ ] **Step 1: Verify all image files referenced in README exist**

```bash
grep -oP 'srcset="\./images/[^"]+"|src="\./images/[^"]+"' README.md | sed 's/.*"\.\///' | sed 's/"//' | sort -u | while read f; do [ -f "$f" ] && echo "OK: $f" || echo "MISSING: $f"; done
```

Expected: all files show "OK".

- [ ] **Step 2: Verify no references to deleted files remain**

```bash
grep -E "bilibili|wechat|code\.gif|giphy|streak-stats|say.*hi" README.md
```

Expected: no output (no matches).

- [ ] **Step 3: Verify images/ directory is clean**

```bash
ls images/
```

Expected files:
- `globe-dark.svg`, `globe-light.svg`
- `juejin-dark.svg`, `juejin-light.svg`
- `linkedin-dark.svg`, `linkedin-light.svg`
- `medium-dark.svg`, `medium-light.svg`
- `x-dark.svg`, `x-light.svg`
- `zhihu-dark.svg`, `zhihu-light.svg`

(12 SVG files total, no other files)

- [ ] **Step 4: Read through the full README for correctness**

```bash
cat README.md
```

Verify:
- Hero: name, tagline, visitor badge, 6 social links with picture elements
- About: mission paragraph
- Projects: 3-column table with X-Image, Memoher, SlideStage
- Tech Stack: 3 groups with shields.io badges
- Experience: TheNetCircle first, then Wanxiang, JD.com, DiningCity, Le Wagon

- [ ] **Step 5: Push to GitHub and verify rendering**

```bash
git push origin master
```

Then open https://github.com/martintsan in browser to verify:
- Theme switching works (toggle GitHub dark/light mode in Settings → Appearance)
- Social icons are visible in both themes
- Project cards render as a 3-column table
- Badges load correctly from shields.io
- All links are clickable and point to correct URLs
