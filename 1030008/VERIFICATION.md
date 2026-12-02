# Spotify 1.3.8.620 (1030008)

Pipeline: derive(1030004 -> 1030008) + static target-CSS verification + CDP e2e (deep). Published 2026-12-01.

## Notes

- Classmap derived from 1030004.
- Static verification found 32/36 paths in the target CSS.
- CSS-only misses observed live by their stock class, which remain verified: 3.
- Deep CDP verification observed 32/36 paths with 10/10 successful navigation steps.
- Unresolved new misses remain usable but are marked unverified; stale paths stay blocked.
- Spotify 1.3.8 rehashed every CSS module class and renamed the Encore prefix from e-10860- to e-101040-. classmap-capture.ts migrate matched 0/36 leaves: its CSS signatures tied across many candidates, and it skips multi-class leaves.
- Hashed leaves were mapped by aligning the stock 1.3.4.258 and 1.3.8.620 stylesheets rule by rule, with hashed classes and the Encore prefix normalised: 13242/13906 rules aligned, 5404 classes mapped one-to-one, none of the leaves' classes ambiguous. Encore leaves take the new prefix.
- The overlay applies the same alignment to the 270 entries of the CLI css-map and 1030003's overlay present in stock 1.3.4; 267 map to a 1.3.8 class. Not carried: x-settings-firstColumnFlexCol, x-settings-row, main-trackList-rowMainContent.
- Verified on the stock Linux client from Spotify's apt repository (spotify-client_1.3.8.620.g39b276d5d7ac_amd64.deb, SHA-256 35a0c40059c379ca6af97505918c27dffab467392da65b5e2b51273486589a77).
- Required path settings.header.container kept Hwax_pfCzrntLhnYXiqL, which the stock CSS lacks; left unverified.

## Statistics at publication

| Field | Value |
| --- | --- |
| leaves | 36 |
| static_present | 32 |
| verified_cdp | 32 |
| live_only | 3 |
| unresolved_missing | 1 |
| cdp_hit_rate | 0.8889 |
| overlay_entries | 267 |

## Evidence

- Classmap SHA-256: `8b0b70ce2eaf99da6b02f7bce675a29176b00d733a50dbe73c0740b403cb5a56`
- Overlay SHA-256: `8b4e5cd0d243249cf2d9fd6b60f099093c596e20e78837cd08e3daf2ee8127b9`
- Target CSS SHA-256: `0ecc4ba2014dcbe7ce1adf63dc556d588b77e3b0ddb1513d5c5b4c76c6f75d14`
- CDP report generated: 2026-12-02T00:54:57.664Z
