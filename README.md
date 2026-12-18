# xHunter Surveyor v0.1.0

Bilingual (Arabic/English), responsive, offline-first surveying field toolkit.

## Included in this starter
- Inverse coordinate calculation (distance, azimuth, ΔE, ΔN)
- Forward coordinate calculation
- Polygon area and perimeter from Easting/Northing vertices (shoelace method)
- Basic traverse closure check (unadjusted)
- Local field book with CSV export
- Local equipment register (Total Station / GNSS)
- PWA manifest and service worker

## Run locally
Open `index.html` for a quick preview. PWA installation and service-worker offline caching require HTTPS or localhost (for example GitHub Pages).

## Engineering scope / cautions
- Coordinate calculations assume a planar grid and consistent linear units.
- Azimuth is clockwise from grid north.
- No datum transformation, geoid correction, UTM projection engine, instrument communication, or traverse adjustment is included yet.
- Verify field results independently before construction or boundary decisions.

## Next milestones
1. Point import/export formats (CSV/TXT), project files, backup/restore.
2. Bowditch and Transit traverse adjustment with residuals.
3. Leveling book and reduced levels.
4. GNSS coordinate reference/datum tools after selecting supported datums.
5. Total Station field workflows and stakeout reports.
