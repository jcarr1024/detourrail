# TrackTime — FM 1942 prototype

This is the first static, iPhone-friendly prototype for a personal commute tool.

## What works
- Work / Home direction selector
- FM 1942 / Union Pacific crossing identity (FRA crossing ID 762799X)
- Baseline commute estimates previously discussed
- Explicit UNKNOWN train status; no false clear indication
- PWA manifest and basic offline cache

## What is not connected
- No live train detection or railroad occupancy feed
- No live traffic or navigation routing
- No alternate-route ETA calculation
- No push notifications
- No server, database, account, or API keys

## Free hosting path
GitHub Pages can host a personal static prototype from a public repository on GitHub Free. Create a public repository named `tracktime`, upload all files in this folder to its root, then in Settings > Pages choose Deploy from a branch, select `main` and `/ (root)`, and save. GitHub will provide an HTTPS URL after deployment.

Important: GitHub Pages terms do not allow using it as free hosting for a site primarily directed at commercial transactions or commercial SaaS. Reassess hosting if TrackTime becomes a public/commercial service. This prototype is currently intended as a personal commute utility.

## Install on iPhone
Open the published HTTPS URL in Safari > Share > Add to Home Screen. Enable Open as Web App if offered.

## Safety
Never use this prototype to decide that a crossing is clear. Always obey gates and signals. The status remains UNKNOWN until a verified data source is integrated.
