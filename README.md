# amor

**amor** (*by HeralDev*) is a minimalist editorial Valentine's Day letter-collection web app where users create a personalized digital heart, share its link, receive signed or anonymous letters, and reopen their heart using a 6-character access code.

## Project Structure

```text
amor/
├── index.html                  # Complete app (HTML, Tailwind CDN, styles, JS)
├── assets/
│   ├── heart-centerpiece.webp  # 3D matte ceramic heart sculpture
│   └── cupid-figurine.webp     # 3D Cupid figurine illustration
├── .env.example                # Future Supabase configuration template
└── README.md
```

## Included Features

- Minimalist editorial aesthetic (`#F7F5F0` ivory, `#B85C70` muted rose, Cormorant Garamond + Inter)
- Header utility controls: Help, Language toggle (`EN` / `FIL`), and subtle Web Audio sound toggle
- Automatic possessive heart titles (`Sigma` → `Sigma's Heart`, `Bricks` → `Bricks' Heart`)
- 8 distinct ceramic heart color finishes (Dusty Rose, Crimson, Soft Blush, Porcelain, Lavender, Terracotta, Sage Clay, Plum)
- Immediate Access Code popup with a 3-note chime after creating a heart (demo code: `MAYA26`)
- Asymmetric Personalized Heart page with Owner/Visitor view toggle and floating **Customize heart** button
- Stationery letter submission (anonymous toggle, live character counter) and serene reading view
- Full mobile/tablet/desktop responsiveness (320px–1440px) with `localStorage` persistence

## Running Locally

Open `index.html` directly in your browser, or run a lightweight local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to GitHub Pages

1. Push the contents of the `amor/` folder to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, then click **Save**.
