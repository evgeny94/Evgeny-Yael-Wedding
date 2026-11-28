# Agent guide

Instructions for every coding agent in this repository (Claude Code reads them through `CLAUDE.md`).

A wedding-video page for Yael & Evgeny (12.7.23). It is a static site with no build step and no tooling. Live at https://evgeny94.github.io/Evgeny-Yael-Wedding/ via GitHub Pages: branch `develop`, root folder, legacy build. **Every push to `develop` deploys.**

## Local preview

```bash
python -m http.server 8000   # then open http://localhost:8000
```

## Structure

- `index.html` is the live page. `wedding.html` and `wedding2.html` are earlier layout variants with the same content and different inline CSS (padding, flex ratios, video height). Nothing links to them, but they are still reachable by URL. Unless asked otherwise, edit `index.html`.
- Each HTML file is self-contained, with its CSS and JS inline.
- The three videos (Highlights, Full Wedding, Ceremony) are Google Drive `/preview` iframes. The video files are not in this repo; changing a video means changing a Drive file ID.
- The side columns (`.left-container` / `.right-container`) show a slideshow. The inline script picks 3 random photos per side from `pics/<n>.jpg` every ~8 s and fades them in and out. `totalImages = 25` is hard-coded and must match the files `pics/1.jpg … pics/25.jpg`.
- `icos/` holds favicon candidates. Only `ring_engagement_love_wedding_heart_icon_209856.ico` is used.

## Keeping docs off the live site

`_config.yml` excludes `README.md`, `AGENTS.md` and `CLAUDE.md` from the GitHub Pages (Jekyll) build. When adding a new top-level doc or notes file, add it to that list, or it will be published. Don't add `.nojekyll`: that turns Jekyll off, and with it this exclude list.

## How to report back

End every reply, short ones too, with a plain-language summary and no jargon:
- **Before:** what the state was.
- **Now:** what changed. For site changes, also say whether the change is pushed (pushing to `main` = deployed) and give the live URL. If you checked the deploy, give its status.
- **WHAT TO DO:** what Evgeny has to do, numbered with the cheapest step first, or "nothing". It must be self-contained: file paths, commands, and a ready-to-paste prompt if a new session is needed. Never write "see my previous message"; repeat a step for as long as it is still the next one.

Also:
- Do everything you can yourself. Don't put work on Evgeny's list that you could do.
- When something is blocked (a permission, a login, a step that needs Evgeny's hands), say what was blocked and give the exact steps or a ready-to-paste snippet to unblock it.
- Ask questions as multiple choice with the recommended option first (in Claude Code, use the AskUserQuestion tool), not as plain-text questions.
- Reply in the language Evgeny writes in (Hebrew or English). Code, file names and docs stay in English.
- Keep delivery lean: one report at the end, and no extra plan or record files.
