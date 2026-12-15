# sts2-harness runs

Recorded full runs of [slay-the-spire-2-harness](https://github.com/langwhat/slay-the-spire-2-harness), kept as open-source evidence for published results across game versions.

| Batch | Game version | Setup | Result |
| --- | --- | --- | --- |
| [2026-12-15-a10-short-guides](2026-12-15-a10-short-guides/) | `v0.115.0` | All 6 characters (7 runs each, 42 total across 3 consecutive zero-change sub-batches), Ascension 10, minimal mode, core `138f682`, [`sts2-short-guides`](https://github.com/langwhat/sts2-short-guides) (`09dd2da`), `gpt-6.3-astra` (`high`) | 39 wins, 3 losses (92.9%, best streak 37) |
| [2026-11-29-rotation-a10-short-guides](2026-11-29-rotation-a10-short-guides/) | `v0.114.0` | All 6 characters rotation (6 runs each), Ascension 10, minimal mode, core `3e4b2f0`, private short guides `a1bc053`, `gpt-6.2-astra` (`xhigh`) | 25 wins, 11 losses (best streak 7) |
| [2026-11-26-rotation-a10](2026-11-26-rotation-a10/) | `v0.114.0` | All 6 characters rotation (6 runs each), Ascension 10; standalone core (`44cd9b1` for Runs 12–36; see batch README), minimal mode, no external knowledge base, `gpt-6.2-astra` (`xhigh`) | 21 wins, 15 losses (best streak 9) |
| [2026-11-20-fool-a10](2026-11-20-fool-a10/) | `v0.113.1` | Fool, Ascension 10, 20 new seeds; core `f0486a9`, `gpt-6.2-astra` (`xhigh`), knowledge `bdf5079` *(archived; retired from main README due to newly-seen Boss ordering in the save template)* | 13 wins, 7 losses |

Each batch README lists the provenance metadata and native `.run` histories for its runs. Where a batch publishes SQLite journals, the journals also contain game operations and model requests. Use the matching core revision to inspect a journal.

```sh
uv run sts2 journal --archive <run>/archive.sqlite
```

## Disclaimer

This is an unofficial fan project, not affiliated with or endorsed by Mega Crit. Slay the Spire is a trademark of Mega Crit. The run records include saves, replays, and run histories that the game produced during these runs; this repository contains no game code or assets.

## License

[MIT](LICENSE).
