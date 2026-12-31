# New Year 2027 Keepsake — Komu (Komal)

A warm, single-page, mobile-first interactive New Year 2027 wish website created for **Komal (Komu)** — chosen sister, comfort call, and family since November 2025.

## What's Inside
1. **Incoming Call ("Call Pick Karo, Komu")** — Warm fairy-light twilight call screen that connects into the story with gentle chime audio
2. **Nov 2025 Se Ab Tak** — Live day/hour counter since November 2025 + heartfelt 4-step bond timeline
3. **The Komu Effect** — Interactive 4-moment comfort call dialer showing how talking to her makes everything lighter
4. **Dil Ki Baat (Wax-Sealed Letter)** — Tap the terracotta wax seal to unfold a sincere brother-to-sister New Year letter
5. **5 Diye (2027 Duayein)** — Tap 5 glowing earthen diyas to light their flickering flames and unlock 5 blessings for 2027
6. **Midnight Countdown & Sparklers** — 3-2-1 countdown into warm golden canvas fireworks (tap anywhere for extra bursts)
7. **Keepsake Card & Reply** — Download a `1080×1350` PNG keepsake card for WhatsApp/Instagram + quick reply sender

## Adding Your Own Song (`music.mp3`)
Put an MP3 file named **`music.mp3`** in the same folder as `index.html`:
- If `music.mp3` exists → plays on loop with smooth fade-in and top-right mute toggle.
- If `music.mp3` is missing → automatically falls back to the built-in soft Web Audio evening chime melody.

## Optional URL Parameters (No Code Changes Needed)
- `?wa=91XXXXXXXXXX` — routes Komu's WhatsApp reply directly to your number without storing it in the repo.
- `?from=Tera+Bhai` — changes the signature name (defaults to `Samyak`).
- `?name=Komu&full=Komal` — customizes the display name and full name.
- `?since=2025-11-01` — adjusts the exact start date for the live day counter (`YYYY-MM-DD`).
- `?start=30` — starts `music.mp3` at 30 seconds (e.g., chorus).
- `?music=https://...` — optional direct audio URL override.

## Deploying Free on GitHub Pages
1. Create a new GitHub repository and upload `index.html` (and optional `music.mp3`).
2. Open **Settings → Pages → Build and deployment**.
3. Choose **Deploy from a branch** → branch `main`, folder `/ (root)`, then **Save**.
4. Share `https://<username>.github.io/<repo-name>/?wa=91XXXXXXXXXX` with Komu!
