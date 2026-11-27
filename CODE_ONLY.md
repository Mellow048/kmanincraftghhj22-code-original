# Original framework — code-only snapshot

This repository preserves the **pre-remaster Minecraft framework** exactly as it
was before `remaster-v2`, `v3`, `v4` and `v5`. It is taken from
[`Mellow048/kmanincraftghhj22`](https://github.com/Mellow048/kmanincraftghhj22)
at commit `4e08f2d` ("BackroundMusic(UP happy version)", 2026-11-19), the root
commit that all later remasters were built on.

**Purpose:** a clean reference for the *storytelling and motion* that the remasters
kept losing — the seven-beat spine, sound-off readability, shot variety, real
consequence, and the old camera/walk/motion code. Use it alongside
`kmanincraftghhj22-code` (current v5) when you want the old charm back.

Start here:

1. [`MASTERPROMPT-01.md`](MASTERPROMPT-01.md) — the owner's standing brief (hook in
   three seconds, seven-beat spine, story readable with the sound off, shot variety).
2. [`AGENTS.md`](AGENTS.md) — the original director's contract and topic routing.
3. [`docs/DIRECTING.md`](docs/DIRECTING.md) — the directing pass: reference, word
   clock, blocking, and honest self-review.
4. [`docs/STORY-FILMS.md`](docs/STORY-FILMS.md) — story-film rules and the shot
   grammar the old films were written with.

All 43 films that existed at that point are included as code. Reference folders keep
their text shot logs, narration notes and source code; binary media (MP4, MP3, WAV,
JPG, PNG, etc.) is intentionally omitted.

## Enderman Parents

The 20k-hit short **Enderman Parents** is
`in-this-town-i-have-never-seen-my-mums-face`:

- Built on arena branch `arena/8a2e2893-kmanincraftghhj22`, commit `1b985e5`
  (2026-11-16); render delivered in `ff225c4`.
- Source and shot log preserved in
  [`Topics/InThisTown/reference/never-seen-my-mums-face/`](Topics/InThisTown/reference/never-seen-my-mums-face/).
- Archived under [`20k-hits/03-enderman-parents/`](20k-hits/03-enderman-parents/)
  in `remaster-v2` (`24393e1`) with the hit analysis.

## What was left out

Binary media, rendered MP4s, audio mixes, and the v2–v5 framework layers. The
current framework lives in `Mellow048/kmanincraftghhj22-code`.
