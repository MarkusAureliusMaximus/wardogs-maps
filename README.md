# WARDOGS Maps (v1.7.0)

Unofficial local terrain study map for **WARDOGS**: color overhead tiles, hillshade, 20 m contours, faction markers, and a draggable 2×2 km Control Zone. Open it on this PC and on a phone on the same Wi‑Fi.

**Not affiliated with, endorsed by, or associated with BULKHEAD or Team17.** WARDOGS names and imagery belong to their owners. This repo’s **code** is MIT. Community map tiles and Terrain3D height data are **not** in git — `prepare` downloads them at runtime.

## Version 1.7.0

Tag: `v1.7.0`

- Bakurani, Ozeti, Zestafona
- Layers: color/gray tiles, hillshade (default on), color-by-height, contours (labels when zoomed in), markers, Control Zone
- 1 km letter/number grid, scale bar, north arrow (rotates in 3D), and grid refs in the readout
- Click/tap for game `X Y` and **relative** height (not ASL); copy XY; Control Zone min/max height in the readout
- Phone-friendly Control Zone drag (real 2×2 km square)
- 2D Measure: metres and azimuth; two-point elevation profile (min/max/ΔZ)
- Pins save the current sample in this browser (click a pin to remove)
- Intel: spot enemy/friendly FOBs, enemies, mortar, AA, loot; export/import JSON to share with the squad; click a marker to remove
- Share URL copies a link with map, X, Y, and zoom
- PNG export and fullscreen (F)
- 3D command table: true-scale hills (1:1 with the 2 m grid; 1–4× height slider), orbit with drag, Shift/right-drag pans, click to sample
- 3D drapes zoom-5 color (8192 px, ~0.5 m/px) when the GPU allows, else zoom-4; 3D pins and labels for towers, spawns, and vendors
- Overlays sync from 2D onto the mesh at true metre scale: towers (~18 m), spawns, personal pins, spotted FOBs (~40 m), measure line, sample, and the 2 km CZ
- LAN server + QR for a phone companion
- Remembers last map and layers
- Does **not** read the Steam install, packed game files, or the live client (Elytra stays out of the path)

## Screenshots

**TODO:** Add genuine app screenshots under `docs/screenshots/` (2D map with hillshade and contours, 3D command table, LAN/QR phone companion). None were found in this repo, in the GitHub releases, or on the build box, and a headless capture was not possible without the ~10 GB runtime terrain data from `prepare`. Do not use mock or fabricated images.

## Setup

Python 3.11+ (3.14 works). From this folder:

```bash
python -m pip install -r requirements.txt
python -m pytest
python bake.py prepare
python server.py
```

`prepare` downloads community tiles and height chunks (16 parallel workers), verifies hashes, and bakes overlays. Budget **~10 GB** under `data/` (gitignored) and a while on first run. Re-runs skip files already on disk.

Then open **http://127.0.0.1:8765**. The terminal also prints a LAN URL and QR for your phone. Allow Python on **Private** networks in Windows Firewall if the phone cannot connect.

## Data sources

HTTPS community tile pyramids and Terrain3D chunks, plus vendored `maps/*.json`. Never a game install, pack, or process.

## Next

More contour labels.

## Design

`docs/superpowers/specs/2026-09-19-wardogs-map-studio-design.md`
