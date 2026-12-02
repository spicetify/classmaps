# Spotify 1.3.4.258 (1030004)

Pipeline: inherit(1030003 -> 1030004) + static target-CSS verification + CDP e2e (deep). Published 2026-12-01.

## Notes

- Classmap inherited byte-for-byte from 1030003; no migration guesses were accepted.
- Static verification found 32/36 paths in the target CSS.
- CSS-only misses observed live by their stock class, which remain verified: 3.
- Deep CDP verification observed 32/36 paths with 10/10 successful navigation steps.
- Unresolved new misses remain usable but are marked unverified; stale paths stay blocked.
- Verified on the stock Linux client from Spotify's apt repository (spotify-client_1.3.4.258.gc60b10b0946a_amd64.deb, SHA-256 20f327441d11b202c82e65b69ec990ef631eb66605da15f41076c049acb718e4).

## Statistics at publication

| Field | Value |
| --- | --- |
| leaves | 36 |
| static_present | 32 |
| verified_cdp | 32 |
| live_only | 3 |
| unresolved_missing | 1 |
| cdp_hit_rate | 0.8889 |
| overlay_entries | 292 |

## Evidence

- Classmap SHA-256: `d91fa1f1b40a19c51c5c7781a46e1ac41a44c56f2ea4f10096ce3e289f5f0f85`
- Overlay SHA-256: `2d1569cc65097aa48b05a32efcb9b85f922be8548b84b1e442ee3cc544eb6f34`
- Target CSS SHA-256: `5b4bd871e2e9ddbab5a411d15c53d7be868ac70eecd2d09ca447987c1a03d7e5`
- CDP report generated: 2026-12-02T00:54:01.343Z
