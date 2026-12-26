# Creator Toolkit

A small web app that helps content creators package videos faster: title/hook/caption generation across 16 niches, an engagement-rate calculator, a hashtag finder, and a content idea generator.

Built by Olaoluwa Olaosebikan (Vivid Apex) — software engineering student and video editor. The project combines both skills: creator-workflow knowledge from editing YouTube long-form/movie-recap content, applied as a software tool.

## Features
- **Title, Hook & Caption Generator** — niche-aware templates for 16 creator niches (movie recap and content creation/video editing first, plus gaming, skincare, fitness, finance, tech, cooking, travel, education, comedy, true crime, music, sports, DIY, and general). Adding a niche is just adding one data object — no new logic. Generates title options, a 3-second hook, caption, tags, and a pinned comment, with one-click copy.
- **Engagement Rate Calculator** — platform-agnostic: views, likes, comments, and shares/saves in, engagement percentage and a plain-English verdict out.
- **Hashtag Finder** — paste a post title and short description; keyword extraction (stop-word filtering + frequency ranking) plus per-niche tag sets produce 5–10 recommended hashtags with one-click copy.
- **Content Idea Generator** — per-niche subject banks combined with proven content formats to produce a 7-day plan, 10 ideas at once, or a 5-part series, with shuffle and copy.

## Tech
- HTML5, CSS3 (custom properties, grid, responsive layout)
- Vanilla JavaScript (DOM manipulation, template data structures, Clipboard API, localStorage)
- No frameworks, no build step, no tracking

## Run it
Open `index.html` in any browser. That's it.

## What I learned / next steps
- Structuring template data per niche and rendering generated output
- Form input validation, percentage/verdict logic, and basic text processing (tokenizing, stop words, frequency ranking)
- Combining data banks with format templates and Fisher-Yates shuffling
- Next: save generated packages, add a thumbnail-text generator, deploy publicly (GitHub Pages), and add screenshots/demo GIF

## Roadmap
- [ ] Deploy to GitHub Pages
- [ ] Thumbnail text + color palette generator
- [ ] Content calendar view
- [ ] Export package as .txt
