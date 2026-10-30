# Yael & Evgeny — Wedding 12.7.23

A small website for sharing our wedding videos (Highlights, Full Wedding and Ceremony), framed by a rotating slideshow of photos.

**Live:** https://evgeny94.github.io/Evgeny-Yael-Wedding/

## Run locally

```bash
python -m http.server 8000
```
Then open http://localhost:8000.

## Notes

- The videos are hosted on Google Drive and embedded with iframes.
- The slideshow photos are `pics/1.jpg` through `pics/25.jpg`.
- `index.html` is the live page. `wedding.html` and `wedding2.html` are alternative layouts.

## Deploy

GitHub Pages serves the `main` branch, so pushing to `main` publishes the site.
