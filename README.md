# DetourRail — FM 1942 prototype

**Know Before You Go.**

This is the first static, iPhone-friendly prototype for railroad-crossing awareness and alternate-route planning, beginning with the FM 1942 crossing in Mont Belvieu, Texas.

## What works
- Work / Home direction selector
- FM 1942 / Union Pacific crossing identity (FRA crossing ID 762799X)
- Baseline commute estimates previously discussed
- Explicit UNKNOWN train status; no false clear indication
- PWA manifest and basic offline cache
- DetourRail branding and iPhone Home Screen title

## What is not connected
- No live train detection or railroad occupancy feed
- No live traffic or navigation routing
- No alternate-route ETA calculation
- No push notifications
- No server, database, account, or API keys

## Publish with GitHub Pages (prototype only)
The repository is named `detourrail`. In its Settings > Pages, choose **Deploy from a branch**, select `main` and `/(root)`, then save. GitHub will provide an HTTPS URL after deployment.

Check GitHub Pages terms and hosting suitability before using it for a public or commercial service. This prototype is not a live railroad-monitoring product.

## Install on iPhone
Open the published HTTPS URL in Safari > Share > Add to Home Screen. Enable Open as Web App if offered.

## Safety
Never use this prototype to decide that a crossing is clear. Always obey crossing signals and never attempt to go around lowered gates. The status remains **UNKNOWN** until a verified data source is integrated.
