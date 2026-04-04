# CLAUDE.md

## Project Overview

This is Ningfu.Z's GitHub profile repository (`martintsan/martintsan`). The `README.md` serves as the public profile page displayed at https://github.com/martintsan.

## Structure

- `README.md` — The profile page (GitHub-flavored Markdown + HTML)
- `images/` — SVG social icons with light/dark theme variants
- `docs/superpowers/` — Design specs and implementation plans

## Conventions

### Theme Adaptation

All visual assets must support both light and dark GitHub themes. Social icons use the `<picture>` element with `prefers-color-scheme` media queries:

```html
<picture>
    <source media="(prefers-color-scheme: dark)" srcset="./images/icon-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./images/icon-light.svg">
    <img src="./images/icon-light.svg" width="28px" alt="Icon"/>
</picture>
```

### Icon Naming

SVG icons follow the pattern `{name}-{theme}.svg`:
- `*-light.svg` — Dark fill colors for light backgrounds
- `*-dark.svg` — White (`#FFFFFF`) fill for dark backgrounds
- Exception: LinkedIn icon uses its own blue background, so both variants are identical

### Tech Stack Badges

Use shields.io with `?style=flat-square`. AI & Engineering badges use color `#CC785C`. Languages & Tools use brand colors with logos where available.

### Content Tone

- Identity: AI-native engineer
- Tone: Altruistic, approachable — helping non-technical people, not showing off technical prowess
- No emoji in headings or taglines (emoji OK in Experience section for visual markers)

## Social Links

| Platform | URL |
|----------|-----|
| X | https://x.com/ningfudev |
| LinkedIn | https://www.linkedin.com/in/martintsan |
| Medium | https://medium.com/@nfzhde |
| Website | https://ningfu.dev/ |
| Zhihu | https://www.zhihu.com/people/martinnett |
| Juejin | https://juejin.cn/user/3781967736474477 |

## Adding a New Social Icon

1. Create `images/{name}-light.svg` (dark fill) and `images/{name}-dark.svg` (white fill)
2. Add a `<picture>` block in the social links `<p>` section of `README.md`
3. Separate from adjacent links with `&emsp;`

## Adding a New Project

Add a new `<td>` cell in the Projects table. Use `width="33%"` for 3 columns (adjust widths if adding more). Include a shields.io badge indicating "Open Source" or "Product".
