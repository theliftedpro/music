
# LiftedPro + UNO — static site

This repo hosts:
- `/index.html` → LiftedPro main landing page
- `/uno/index.html` → UNO landing page
- `/assets/` → images (replace with your real ones)

## Quick deploy (GitHub Pages)

1. Create a public repo named **YOURUSERNAME.github.io** (exactly your username).
2. Upload these files to the repo root.
3. In **Settings → Pages**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **root**
   - Save, then wait ~1 minute.
4. Open: `https://YOURUSERNAME.github.io/` and `https://YOURUSERNAME.github.io/uno/`

## Replace placeholders

- In HTML, replace `REPLACE_ARTIST_ID`, `REPLACE_SPOTIFY_TRACK_ID`, and Apple `REPLACE_APPLE_ALBUM_OR_SONG_ID`.
- Swap images in `/assets/` with your final `uno-cover.jpg` and `wolf-icon.png`.

## Optional: Custom domain

- Add a **CNAME** file containing your domain (e.g., `uno.liftedpro.com`) and set a CNAME DNS record pointing to `YOURUSERNAME.github.io`.
