# BUILD-STATE — North Kingdom (لعبة المملكة)

Last updated: 2026-12-21, by the "Kingdom game build" task agent (handoff).
Owner: Hassan Ahmed (plays on Android, no computer). UI language: Arabic (Egyptian), RTL.

## Live URLs

- Repo: https://github.com/astrogg581-a11y/north-kingdom (branch `main`, public, GitHub Pages from `/` root)
- Live build: https://astrogg581-a11y.github.io/north-kingdom/
  Serves the single-file bundle at repo `index.html`.

## What the user asked for (original brief)

1. Pick a character: boy or girl.
2. Build a kingdom from nothing (resources, buildings, army).
3. Incoming attacks that he defends against or escapes from.
4. Expand by capturing other territories.
5. Opponents must feel like real thinking players (AI now; room-code play with friends is the next step, full PvP later).
6. Arabic UI, runs on his Android phone: browser link first, then an APK.
7. Art must look like a real game. He has rejected flat, simple-shape, big-headed low-poly art before.

## Art direction (locked by the user)

Nordic Viking island in the mood of the *Vikings* series: grey sea, black cliffs, waterfalls, timber
longhouses with thatch/turf roofs, low mist, low warm sun, painterly semi-realistic rendering,
realistic adult proportions and faces. Approved reference images in this repo:

- `concept_coast.png`, `concept_settlement.png`, `concept_heroes.png` — the three approved concept images.
- `mock_settlement.png`, `mock_raid.png` — the approved 9:16 phone-screen HUD mocks (first-person settlement, first-person raid with a defend/retreat choice).

## Current state of the game

There are TWO builds in this repo's history. Read this before touching anything.

### A. The 3D build (working, mechanics complete, art rejected)

Everything in `source.tar.gz` is this build. Three.js (vendored `vendor/three.min.js`), first-person
camera, joystick + drag-look, axe swing, proximity interaction, Arabic HUD.

Working mechanics:
- Splash -> hero select (يارل boy / دروع girl) + kingdom name -> loading -> first-person 3D world.
- Walking with a virtual joystick, drag to look, axe swing, proximity prompt to interact.
- War council panel with 4 tabs: build / army / land / log. 7 buildings (great hall, farm, sawmill,
  quarry, market, barracks, watchtower), each appearing in the settlement when built.
- 4 unit types, economy per day, end-of-day resolution, jarl AI expansion.
- 19-region land map (canvas) for capturing territory.
- Raid event: 5 raiders walk from the beach to the hall; the player can kill them with the axe.
- localStorage save.
- Restyle pass done: plank longhouses with stone base/battens/door frames/window slots/eave boards,
  thatch texture, mud paths following terrain, procedural grass tufts, mist planes, chimney smoke,
  low warm sun, colour grade, and characters rebuilt with real proportions, hair, beards, braided
  hair and drawn faces (`js/people.js`).

Known problems in the 3D build (why it was dropped):
- Plain-colour materials render pale/washed out (characters and trees come out near-white while
  textured surfaces look correct). Not diagnosed; a lighting/material issue, not the models.
- The art still reads as geometry, not as the approved paintings. This is why the user's direction
  changed.

### B. The painted build (current direction, barely started)

The decision (from the user, via main): use the approved painted art AS the game's visuals instead of
as reference. No more primitive 3D passes.

Two scenes exist and are approved in style:
- `scene_settlement.png` — first-person view on the mud path inside the village, 804x1429 (9:16).
- `scene_raid.png` — first-person view down the beach, longship and five raiders walking in, 9:16.

Nothing is wired into the game yet. The painted build is at step 2 of 5.

## What the next agent must do first

1. Generate the rest of the scene set in the same style and palette (use `tools image edit` with
   `scene_settlement.png` / `scene_raid.png` / the concept images as references, 9:16, model-mode smart):
   - settlement at night / settlement under attack,
   - the land and territory view backdrop,
   - the hall interior for the war council,
   - the coast / title background.
2. Generate sprite sets cut from the same painted style: the 7 buildings, villagers, raiders
   (idle / walk / attack / hit), props, and the boy and girl hero hands with an axe for the
   first-person overlay. Chroma-key or transparent cut-outs.
3. Rewire the game as painted layers, keeping every mechanic listed above:
   background with slow parallax drift, sprite layers, walk cycles, hit flashes, camera drift,
   first-person hands/axe overlay, and the existing Arabic HUD on top.
4. Screenshot the settlement and the raid running inside the game and send them to main for a check
   BEFORE publishing (that is the established review step; the user has not seen this direction yet).
5. Rebuild the single-file bundle and publish: see "Build and publish" below. Then the APK.

## Open items / bugs to keep in mind

- The raid has no explicit defend/retreat choice yet. The approved mock shows a two-button choice;
  today the player can simply walk away. Needs to be added.
- In-world character faces are the weakest part of the 3D build; the painted direction removes the
  problem, so do not spend more time on 3D characters.
- Camera: the user was asked to confirm first-person vs third-person after playing. The painted
  direction assumes first-person. Not yet confirmed by him.
- APK: not started. Needs a wrapper (Capacitor/Cordova or a Trusted Web Activity) around the same bundle.
- Egypt blocks Netlify; GitHub Pages on this account is the known working host.

## Build and publish

Source is a plain static site, no build step required to run it: open `index.html` through a local
HTTP server (the game loads textures and fonts, so `file://` will not work).

Single-file bundle (what gets published):

```
python3 tools/bundle.py      # writes dist/index.html with every asset base64-inlined (~2.8 MB)
```

`tools/bundle.py` inlines `css/style.css`, the Cairo woff2 fonts, the images, and every `<script src>`
in `index.html`. Add any new js file to `index.html`'s script list, or it will not be bundled.

Publishing is done through the GitHub web UI with the cloud browser (no token is stored in this
environment): repo -> Add file -> Upload files -> upload `dist/index.html` as `index.html` -> commit to
`main`. Pages redeploys automatically; verify with
`curl -sI https://astrogg581-a11y.github.io/north-kingdom/` and by loading the URL.

Screenshot harness for checking the build headlessly (Playwright is installed in the workspace box):

```
python3 -m http.server 8766 --bind 127.0.0.1 --directory dist &
node tools/shot8.js          # writes /downloads/val_settlement.png, val_settlement2.png, val_raid.png
```

## Files in this repo

- `index.html` — the published single-file bundle (3D restyle build).
- `source.tar.gz` — full source of the 3D build: `index.html`, `css/`, `js/`, `assets/`, `fonts/`,
  `vendor/three.min.js`, `tools/`, `manifest.webmanifest`, `package.json`.
  Extract with `tar xzf source.tar.gz`.
- `scene_settlement.png`, `scene_raid.png` — the painted scenes for the new direction (9:16).
- `concept_*.png` — the approved concept images (art direction is locked to these).
- `mock_*.png` — the approved phone HUD mocks.

## Graphics pass 2026-12-27 (storm weather)

Published bundle now carries a storm-weather render pass, visuals only (gameplay, save keys and HUD untouched).

- New painted skies `sky_storm` / `sky_storm_night` (generated from the approved sky plates, same style), storm grade + lightning flash.
- `js/fx.js` (inlined after the View module): rain (3 depth layers + ground splashes), drifting fog banks, torch sprites with warm bloom, vertical reflections on the wet ground, sea pass (scrolling wave tile, depth tint, foam, sky reflection), vignette, adaptive quality governor (`window.__NK_DPR_CAP`, rain count, big reflections).
- Ground: `tex_ground_wet.jpg` — normal map derived from the painted tile, directional + grazing-view lighting, puddle mask, baked offline (zero runtime cost).
- All embedded assets re-encoded as WebP (bundle 14.3 MB -> 7.9 MB).
- Source of this pass: `/workspace/build/src/*.js` + `/workspace/assemble.py` in the build environment; the published file is generated from the previous bundle, so re-extract scripts from `index.html` before editing.
- Dev hooks: `?dev=village|night|raid`, `?bench=1` (frame cost probe).
