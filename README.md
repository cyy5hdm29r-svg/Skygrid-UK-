# SkyGrid UK (Free Static Starter)

A £0 static launch pack for **SkyGrid UK** using GitHub Pages, static JSON feeds, and a scheduled GitHub Actions snapshot.

## Files Included
- `data/clubs.json` — Verified observatory and society pins (Sunderland Astronomical Society, Battlesteads Observatory, Kielder Observatory).
- `data/snapshots/latest.json` — Fallback forecast snapshot for offline/rate-limited loads.
- `.github/workflows/sky-snapshot.yml` — Daily 17:00 UTC snapshot refresh.
- `PILOT_INVITE.txt` — Short outreach note for clubs.

## Quick Launch Steps
1. Create a new public GitHub repository and upload this starter pack.
2. Add your `skygrid_uk.html` prototype as `index.html` in the repository root.
3. Go to **Settings -> Pages**, choose **Deploy from a branch** (`main` / `/ (root)`), and save.
4. Open **Actions -> SkyGrid Snapshot** and click **Run workflow** once to confirm the snapshot commit works.
