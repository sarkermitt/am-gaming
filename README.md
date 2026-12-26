# AM-Games — website

A **static** multi-game site (studio landing page + one page per game + a privacy
policy per game). No build step, no backend — just HTML/CSS. Perfect for Vercel.

## Block Puzzle added — December 25, 2026

- `/games/block-puzzle` — 7,580 levels, snakes, hints, coins, frogs, themes, FAQ and eight screenshots.
- `/privacy/block-puzzle` — on-device progress, AdMob banner and rewarded ads, Unity diagnostics, support.
- `/support/block-puzzle`, `/terms/block-puzzle` and `/block-puzzle-data-deletion` (no accounts, so
  deletion is clearing the device storage; also linked from `/data-deletion#block-puzzle`).
- The homepage and contact page include Block Puzzle. Scoped styles: `assets/css/block-puzzle.css`.

Package `com.amgames.blockpuzzle`. Images come from `F:/games/Pass the frog/play console assets`.
No Play listing URL exists yet, so the page has no install button. Not deployed or pushed.
Code evidence and open release points: `_templates/block-puzzle-release-review.txt`.

## Zombie City policies updated — December 26, 2026

`/privacy/zombie-city`, `/terms/zombie-city` and `/zombie-city-data-deletion` now cover Google Play
purchases, automatic full-screen AdMob ads and the Meta SDK. When handling a deletion request, also
delete `players/{uid}/purchases` in Firestore.

## Zombie City added — October 8, 2026

- `/games/zombie-city` — 20 levels across Cedar Crossing and Nightfall District,
  six weapons, upgrades, rewards, controls, Google backup and six real screenshots.
- `/privacy/zombie-city` — local/cloud data, Google profile photos, AdMob rewarded
  ads and consent options, Unity engine diagnostics, support and privacy choices.
- `/support/zombie-city` — gameplay, ads, Google sign-in, backup and device help.
- `/terms/zombie-city` — game use, virtual currency, ads, saves and support terms.
- `/zombie-city-data-deletion` — email account/cloud deletion requests and local
  storage instructions; also linked from `/data-deletion#zombie-city`.
- The studio homepage and contact page include Zombie City and its policy links.

The icon and feature graphic include the approved blood splatter. Both and all
six screenshots were copied unchanged from `F:/games/Zombie city/play console asset`.
Screenshots were refreshed on October 8, 2026; the gameplay image shows the real
mission countdown. New pages reuse the site's components with a scoped yellow,
red and charcoal theme. No new runtime dependencies, external fonts or trackers.

No verified public Play listing URL was supplied, so the game page uses gameplay
and help links rather than claiming store availability. Existing game links are
preserved. No push or deployment is part of this local website update.

Zombie City's current Android code supports Google sign-in, backup, conflict
choice and sign-out, but **does not have in-app account deletion**. The web page
honestly offers a manual email request. Its existence does not implement backend
deletion or complete Google's in-app deletion requirement. Release notes and
the code/source evidence are in `_templates/zombie-city-release-review.txt`.

Verification passed for all eight affected pages at 320, 390, 768 and 1440px
(32 responsive checks): no overflow, missing images, broken local links/anchors
or JavaScript errors. Homepage navigation, keyboard FAQ controls and the composed
deletion email also passed. Evidence and the rerunnable local browser checker are
in `F:/games/Zombie city/Documentation/Website/`.

## Jungle Hunt updated — September 14, 2026

- `/games/jungle-hunt` — description, all 20 regions and their 200 chapters,
  20–80% difficulty, 600 stars, 54 creatures, four arrow types, coin pack prices,
  Workshop ranks, controls, health diamonds, optional Google cloud saves, ads,
  Android requirements, settings, FAQ and studio support.
- `/privacy/jungle-hunt` — local saves, Google/Firebase account and cloud data,
  Analytics, Crashlytics, AdMob, support correspondence and Unity diagnostics.
- `/jungle-hunt-data-deletion` — dedicated account/data deletion instructions,
  with a working email request link, the top-right Camp user icon route, local
  storage clearing and an explanation of data that remains. The existing
  `/data-deletion#jungle-hunt` route carries the same Jungle Hunt content.
- The homepage and Contact page link to Jungle Hunt alongside Math Puzzle IQ.

Jungle Hunt uses the existing **AM-Games** identity and
**amgames.developer@gmail.com** support contact. Its Google Play URL has not been
provided or verified, so the game page currently links to gameplay and controls
without an install button or an unverified store-availability claim. Add the real
store link to its hero CTA when available.

The icon is the verified `01-app-icon/app-icon-512x512.png` from the game's
Play Console assets folder. The banner is the latest
`02-feature-graphic/jungle-hunt-feature-source-v2.png` (1794×877). These files are
copied byte-for-byte; the website banner does not require a 1024×500 export.
Four existing gameplay captures are shown with a development-build note. The
old 20-chapter menu images have been replaced in the gallery by the current
932×430 Journey render from `Artifacts/Campaign-200`. The new splash and live
loading UI renders come from `Artifacts/Branding/Launch-Implementation` (1672×941).
All seven gallery images load lazily. No generated fake gameplay or external
image/font dependencies were added. Unused older captures remain on disk.

The Jungle Hunt privacy and deletion text is matched to the signed Android 1.0
build and the game's current code. It describes optional Google/Firebase cloud
saves, automatic Analytics/Crashlytics, Unity engine diagnostics, AdMob test ads,
support through Gmail and provider retention. The test-ad build has no Ad Privacy
button, and disconnecting cloud backup does not disable telemetry. No fixed
support-deletion deadline or Analytics retention setting was invented.
The public pages contain no draft placeholders. Hosting/public URLs, the in-app
policy link, signed-device cloud operations and production ad settings remain
separate release tasks; see `_templates/jungle-hunt-release-review.md`.

Local browser verification covers the five affected routes at 320, 390, 768 and
1440 pixels, image loading, local links and anchors, FAQ keyboard behavior and the
homepage card. Evidence is stored at
`F:/games/My project/Artifacts/Jungle-Hunt-Website-Update/`. No Git push or deployment
was performed for this update. The existing Math Puzzle IQ game/privacy pages
and store links were preserved.

```
website/
├─ index.html                      ← homepage (studio + games grid)
├─ games/
│  └─ math-puzzle-iq.html          ← one page per game
├─ privacy/
│  └─ math-puzzle-iq.html          ← one privacy policy per game (Play requires this)
├─ assets/
│  ├─ css/style.css                ← shared styles
│  └─ img/                         ← <slug>-icon.png (512) and <slug>-feature.png (1024×500)
├─ _templates/                     ← copy these to add a new game (not deployed)
├─ vercel.json                     ← clean URLs
└─ .vercelignore
```

## Deploy to Vercel (easy)

**Option A — drag & drop (fastest):** go to [vercel.com/new](https://vercel.com/new),
drag the **`website`** folder onto the page. Done.

**Option B — Vercel CLI:**
```
npm i -g vercel
cd D:\AllApps\MathWorld\website
vercel          # preview
vercel --prod   # go live
```

**Option C — Git (auto-deploys on push):** import the repo in Vercel and set
**Root Directory = `website`**. Framework preset: **Other**. Build command: *(none)*.
Output directory: *(leave empty / `.`)*.

> The one thing that matters: the site's root must be the **`website`** folder, so
> paths like `/assets/css/style.css` resolve. Options A/B do this automatically;
> for Git (Option C) set the Root Directory to `website`.

After deploy you get a URL like `https://your-project.vercel.app`. Add a custom
domain later in Vercel → Settings → Domains if you want.

## Use these URLs in Google Play Console

Once live, in each app's Play Console listing:
- **Privacy policy** → `https://YOUR-DOMAIN/privacy/math-puzzle-iq`
- **Website** (optional, Store listing → Contact details) → `https://YOUR-DOMAIN/games/math-puzzle-iq`

(Clean URLs are on, so no `.html` needed.)

## Add a new game (3 steps)

1. **Images** → drop into `assets/img/`:
   - `assets/img/<slug>-icon.png` (512×512)
   - `assets/img/<slug>-feature.png` (1024×500)
2. **Pages** → copy the templates and replace the `{{PLACEHOLDERS}}`:
   - `_templates/game-template.html` → `games/<slug>.html`
   - `_templates/privacy-template.html` → `privacy/<slug>.html`
   - In the privacy page, keep only the data-collection lines that actually apply to that game.
3. **Homepage card** → in `index.html`, copy the `<!-- GAME CARD -->` block and point it
   at `/games/<slug>` with the new icon, name and tags.

Redeploy (push to Git, or re-run `vercel --prod`).

## Editing the studio brand
The studio name **"AM-Games"**, the 🎮 logo, and the contact email
`amgames.developer@gmail.com` appear across the pages — search & replace to change them.
Colors live at the top of `assets/css/style.css` (`:root` variables).

## Note on the privacy policy
`privacy/math-puzzle-iq.html` describes the data Math Puzzle IQ actually uses
(Firebase Auth/Analytics/Firestore, AdMob, Google Play Billing, a device id for the
"Remove Ads" subscription). Review it and adjust the developer/legal name before you
rely on it for a real store submission.
