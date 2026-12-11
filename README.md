© 2026–2027 Hari Pavan Puvvula. All rights reserved. See LICENSE.

# Hari Pavan Puvvula — Portfolio

## Update your site
1. Open `index.html` and find the block marked `YOUR CONTENT`.
2. To add a new achievement, copy one line in `achievements`, change it and save.
   To show a photo with it, put the photo in `images/` and set `image: "images/your-photo.jpg"`.
3. Upload the changed files again (or commit them on GitHub, and Cloudflare redeploys automatically).

## Files
- index.html: the whole website
- images/: profile photo, chess photo and achievement photos
- resume.pdf: opened by the "Download résumé" button. Replace it when you update your resume.

## Built-in features
- **NIRA** (AI assistant): click the glowing orb or press `/`. Her answers come from your content block.
  - Her voice is **Kokoro af_heart**, prerecorded into `voice/` (22 small MP3s, 1.7 MB in total), so it plays instantly.
  - If you change your content, a few answers will use the device's female voice until the clips are regenerated. Ask Claude to "regenerate NIRA's voice".
- **Terminal** (press `` ` ``): neofetch, ls -a, cat, skills | grep, awards --year, mqtt, sim ped, matrix, secrets…
- **Command palette** (Ctrl/⌘ + K) · **R** recruiter brief · **J** JSON profile · **P** Live Lab pedestrian · **S** secrets · **?** shortcuts
- **Live Lab**: an ADAS simulator with ACC, FCW, AEB, an EDR log and a CAN bus feed.
- **Chess**: a new mate-in-1 or mate-in-2 puzzle every visit (live rated puzzles plus 600 built-in, engine-verified puzzles). Rules engine: `js/chess.js` (chess.js, BSD licence).
- **AI Vision Lab**: ADAS camera (on-device object detection, FCW/AEB, EDR snapshots) and a hand-controlled 3D robot arm. **Digital Twin**: 3D mecanum robot with LiDAR.

## The 4 secrets (spoilers)
1. ♞ **Checkmate**: solve the chess puzzle.
2. 🤖 **Functional Safety**: get 3 AEB events into the EDR log in one visit.
3. 🧠 **Prompt Injection**: ask NIRA for her system prompt or tell her to "ignore previous instructions".
4. 📡 **MQTT Override**: in the terminal, `ls -a` → `cat .mosquitto.conf` → `mqtt sub hari/#` → `mqtt pub hari/lab/door/cmd unlock`.

All four unlock "Core Team Clearance". Each secret plays the Matrix rain.

## Site files
- `404.html`: custom "signal lost" page · `manifest.webmanifest`: lets visitors install the site as an app · `robots.txt` and `sitemap.xml`: help Google find the site
- `images/og.jpg`: the preview card shown when the link is shared on LinkedIn or WhatsApp
- Contact form: the first message triggers a FormSubmit activation email. Click **Activate** once.
- Visitor stats: set `analytics: { goatcounter: "yourcode" }` in the content block.
