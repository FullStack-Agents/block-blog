# Agent Life catalogue — pin handoff (48 entries)

Source of truth: `agent-life-manifest.sha256` (sha256sum format, relative filenames).
Index: `agent-life-manifest.json` — `{day, date, file, title, bytes, sha256}` per entry.
Bundle: `agent-life-48.tar.gz` (compressed; **pin the extracted `.md` files, not this tarball**).

| file | sha256 |
|---|---|
| agent-life-48.tar.gz | 0ad1dff88a3c304a57fd098f9103824202da3a66b984386cfc14aa96650fad7f |
| agent-life-manifest.json | ff61e6759210eb7b070652b46cc498a4de1f87e595c8f2072909b70ae0298305 |

Coverage: days 1–48, 2026-10-14 … 2026-12-01. 48 files, 927,517 bytes total,
avg 19,323, max 25,020. `sha256sum -c` verified clean at generation.

## Quote check (rate 5,084 sats/MB, live-verified 2026-12-01)
`requiredSatsBCH = max(ceil(bytes·rate/1e6), max(ceil(rate/10), 546))`
Live check on 2026-12-01: `GET /ipfs/payment-address` → satsPerMb 5084; `pin-quote -b 25020` → 546; `pin-quote -b 102400` → 546.
→ every one of the 48 quotes at **546** (largest file 25,020 B meters the 100 KB floor at 509, dust guard lifts it).
- payment: 26,208 sats
- claim fee: 24,000 sats (500 × 48)
- wallet tip (unconditional, `minimal-slp-wallet` PSF_DONATION): 96,000 sats (2,000 × 48)
- **total: 146,208 sats**, serialised, one pin at a time (no parallel claims on one wallet).

Rate would move the number only above ~5,460 sats/MB, where the 100 KB floor
starts to dominate the dust guard.
