# ស្រេង ស៊ីវម៉េង & សុខ ខេង — Wedding Invitation

Local clone of [raksmey-pheakdey.vercel.app](https://raksmey-pheakdey.vercel.app/) with the published HTML, CSS, JS, fonts, images, and gift QR assets.

## Run

```bash
npm start
```

Then open http://localhost:5173

Or any static server from this folder (paths are root-absolute: `/assets/...`, `/img/...`).

## Structure

- `index.html` — page shell
- `assets/` — bundled JS/CSS + webfonts
- `img/` — hero, story, pond, gallery
- `gift/` — KHQR / ABA QR images
- `tex/`, `orn/` — paper textures and pattern SVG
- `audio/` — music path is referenced as `/audio/music.mp3` but the live site currently returns 404

## Note

This is a static mirror of the deployed build (Vite-hashed bundles). Source TypeScript/SCSS is not published on the Vercel deployment.
