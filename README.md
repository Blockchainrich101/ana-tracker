# ANA Disparity Tracker

Free public data on the Black American-owned share of federal contract dollars, with comparisons for other owner groups, all 50 states, DC, and the territories.

- **Site:** https://anatracker.org
- **Official mirror:** https://ana-tracker.apps.grok.bot
- **Publisher:** American Native Assistance ANA Corporation
- **Built by:** Global Based Electronics LLC (GBE)
- **Release:** 0.2.5

This repository holds the public static site for release 0.2.5, served by GitHub Pages. All figures are aggregate public statistics from USAspending.gov and the U.S. Census Bureau. No individual-level data.

## License

- Site text, reports, briefs, and derived data: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see `LICENSE-DATA`). Attribution: "American Native Assistance ANA Corporation (ANA Disparity Tracker)".
- Code: MIT License (see `LICENSE`).
- Underlying federal source data: public domain (works of the U.S. Government).

## Verify release hashes

`data/MANIFEST.json` lists the SHA-256 of every file in the full release bundle, and the release records these hashes:

| Artifact | SHA-256 |
|---|---|
| Release bundle `disparity-tracker-0.2.5.tar.gz` | `13271efe3cc1ee6b005b8af4d04563b7e5064057f7cad03cd4cfc768895009ab` |
| Site bundle `ana-tracker-site-0.2.5.tar.gz` | `318299c519324a1bb58f87af5841ddf3c96bdb67fd7c039724b26b7b949a761a` |

To check a downloaded file:

```bash
sha256sum disparity-tracker-0.2.5.tar.gz
```

To check any file on this site against the manifest:

```bash
sha256sum data/claims.json
```

Compare the result with the matching `path` entry in `data/MANIFEST.json`. With the full release bundle unpacked, `python -m tracker verify --release .` recomputes every hash, rebuilds the figures from the raw data, and prints `VERIFY RELEASE: PASS` or `FAIL`. See `reproduce.html` for details.
