# xmas-tree-qr

An interactive 3D Christmas tree made of thousands of text characters (Three.js).
Tap it and the characters morph into a scannable QR code. Tap again to get the tree back.

- One self-contained `index.html`. Three.js and `qrcode-generator` load from CDNs.
- Drag or swipe to spin the tree (it keeps some inertia). It rotates slowly on its own.
- **Theme** button: Classic green, Rose, or Frost.
- Optional music: put a royalty-free `music.mp3` next to `index.html` and a music button appears.

## Configure

Edit the constant at the top of the `<script>` in `index.html`:

```js
const QR_URL = "https://pavarun274.github.io/xmas-tree-qr/";
```

## Run locally

Any static file server works:

```bash
python3 -m http.server 8000      # then open http://localhost:8000
# or
npx serve .
```

Opening `index.html` directly from disk also works. To try it on your phone, open
`http://<your-computer-LAN-IP>:8000` while both devices are on the same Wi-Fi.

## Deploy for free

**GitHub Pages:** push to GitHub, then go to *Settings → Pages → Build and deployment*.
Pick *Deploy from a branch*, choose your branch and `/ (root)`, and save.
The site goes live at `https://<user>.github.io/xmas-tree-qr/`.

**Vercel:** run `npx vercel` in this folder, or import the repo at vercel.com/new.
Choose framework preset "Other" with no build command, and leave the output directory as the root.

**Netlify:** drag the folder onto app.netlify.com/drop.
