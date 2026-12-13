# Handover: picking this project up on another computer

Live site: https://scarrj.github.io/kokanee/ · Repo: https://github.com/scarrj/kokanee (public, branch `main`).

## 1. What you need for each kind of work

| You want to… | You need |
|---|---|
| Edit and publish routes | Only a browser. Use the live site, export, then upload `routes.json` on github.com (see §5). No clone needed |
| Change the app code (`web/`) | Git plus a clone. Python is optional, for a local server and the checks |
| Rebuild terrain, imagery, base map or metrics | Git, Python and uv, **plus** the source data that isn't in git (§3) |

## 2. Set up a fresh machine

Install these:
- **Git**
- **Python 3.12 or newer** (uv fetches the pinned 3.12 itself)
- **Node 20 or newer** (only the JS checks in `check_all.py` use it)
- optionally the GitHub CLI `gh`.

```powershell
git clone https://github.com/scarrj/kokanee.git kokanee_topo
```
```powershell
cd kokanee_topo
```
```powershell
git config user.name "scarrj"; git config user.email "scarrj@users.noreply.github.com"
```
```powershell
python -m pip install --user uv
```
```powershell
cd tools; python -m uv sync; python -m uv run smoke_runtime.py
```

Commits use the noreply address so the personal email stays private. The smoke test needs a connection because it reads a remote COG. The clone is about 100 MB, mostly `web/tiles/`.

## 3. What is NOT in git (copy it from the old PC if you need it)

| Folder | Size | Needed for | If missing |
|---|---|---|---|
| `1m_tif_data/` | 1.6 GB | `build_terrain.py` (the 2018 lidar) | Copy it. The terrain can't be rebuilt without it |
| `tools/cache/` | 1.1 GB | HRDEM, MRDEM, Sentinel-2 and WFS downloads | Optional. The tools download it again (slow) |
| `build/` | 145 MB | `merged_dem.tif`, `source_mask.tif`, logs, route backups | Optional. `build_terrain.py --scope full` regenerates it |
| `topo/*.pdf` | 9 MB | The original guide | Already extracted to `docs/source/topo.md` |
| `ates/*.kmz` | 0.1 MB | `convert_ates.py` | Already converted to `web/data/ates.geojson` |
| `20m_contour/`, `lidar_data/` | 50 MB | Nothing (tested, not used) | Skip |

**The easy route is to copy the whole `kokanee_topo` folder**, including the hidden `.git`, with a USB drive or OneDrive. Then run `git pull` on the new machine. Skip `tools/.venv/`, which is machine-specific; `uv sync` rebuilds it.

## 4. Run it locally

From the repo root:
```powershell
python tools/make_asset_manifest.py web
```
```powershell
python -m http.server 8765 --directory web
```

Then open http://localhost:8765/.
- **The manifest step.** It writes `web/asset-manifest.json` and `web/packs/*.kpack`. Both are generated and git-ignored, and CI rebuilds them on every deploy. Re-run it after changing anything in `web/`, or the offline badge reports missing files.
- **Offline and the service worker** need `localhost` or https. A LAN address such as `http://192.168.x.x` won't install offline.
- **Run the checks** with `cd tools; python -m uv run check_all.py --quick`. It runs 7 checks; leave off `--quick` to add the network smoke test.

## 5. Edit, publish and deploy

1. Edit on one device: Menu → Edit. Edits live only in that browser's storage.
2. Back up with Menu → Data → *Export routes.json (my edits)*.
3. Publish with Menu → Data → *Export for publishing…*. This bumps `content_rev`. Put the file at `web/data/routes.json`, either by commit and push, or on github.com via `web/data/` → *Add file → Upload files*.
4. **Every push to `main` deploys.** `.github/workflows/pages.yml` builds the manifest and packs, then publishes `web/`. Watch it under the repo's *Actions* tab, or run `gh run list --repo scarrj/kokanee --limit 3`.
5. Phones pick up the new revision next time they're online and download only the changed files. Before the trip, check each phone shows **Offline ready · rev N** with the N you published.

A different PC is a different browser. Edits you haven't exported or published on the old PC **won't appear** on the new one. Export them there first, then *Import routes.json…* on the new machine.

## 6. Rebuilding data (rarely needed)

Run these from `tools/` as `python -m uv run <script>`. Rebuilding `web/tiles/` adds about 100 MB to the git history each time, so only do it for a real terrain or imagery change.

| Script | Does |
|---|---|
| `build_terrain.py --scope full` | Merges lidar, HRDEM and MRDEM into `build/merged_dem.tif` and the source mask |
| `make_tiles.py --scope full` | DEM, slope, aspect, elevation and quality tiles, z10–15 |
| `make_satellite.py` | Sentinel-2 tiles in `web/tiles/sat/` (scene 2024-09-05) |
| `build_basemap.py --scope full` | Lakes, creeks and glaciers into `web/data/basemap.geojson` |
| `convert_ates.py` | ATES KMZ → `web/data/ates.geojson`. It also writes `content/seed/_pois.json`; delete that afterwards, because the POIs are already in `routes.json` |
| `metrics.py`, `check_routes.py` | Route metrics, and sanity checks against the guide |
| `assemble_routes.py` | **Don't run.** It was a one-time step; seeds are archived in `content/archive/`, and it refuses without `--force` |

Background on each choice is in `docs/decisions/`: datums, DEM source, zoom limits and the seam report.

## 7. Working with Claude Code or other agents

- `CLAUDE.md` holds the hard rules. Copy it to `AGENTS.md` if you use a non-Claude agent tool. Most important: never open the PDF, lidar, contour or KMZ originals directly.
- The build record is `docs/build/STATUS.md`. The plan and gates are in `docs/build/ORCHESTRATOR.md`, interfaces in `docs/build/CONTRACTS.md`, and defects in `docs/build/QA.md`.
- Claude's session history and memory stay on the old PC (under `~/.claude`). The repo docs above are the full record, so a new session should start by reading `README.md`, this file and `STATUS.md`.

## 8. Open items and known quirks

- **Routes to check yourself:**
  - 10–13, 19–21 and 28
  - si2
  - the r07/r08 sidehill
  - the r34 skin track.
- **Coarse terrain under most routes.** About 40% of the area has no lidar, including the hole around the cabin, Kaslo Lake, Tanal and the glacier. That puts roughly 86% of the route samples on MRDEM-30 (see the *Data quality* layer). MRDEM clips summits by 1–2.5 m and smooths short steep pitches, so computed slopes there are minimums, and the app badges them low-confidence.
- **Deploy failures.** A deploy can occasionally fail with a transient GitHub error ("Fetching artifact metadata failed"). Re-run it from the Actions tab, or with `gh run rerun <id> --repo scarrj/kokanee`.
- **Node 20 deprecation warning.** The workflow shows it. It's harmless for now; bump the action versions (`checkout@v5` etc.) when convenient.
- **Satellite resolution.** Sentinel-2 is 10 m. Sharper imagery (Google, Esri, BC orthophotos) is licensed, so it isn't bundled offline.
