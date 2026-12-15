# All-six-character Ascension 10, 42 runs with short guides (`v0.115.0`, 2026-12-15)

**39 wins, 3 losses (92.9%), with a best streak of 37 consecutive wins (Runs 01–37).** All 42 runs (7 per character) executed on a fixed core revision, fixed [`sts2-short-guides`](https://github.com/langwhat/sts2-short-guides) revision, fixed model, and fixed game build across three consecutive zero-change sub-batches on macOS headless instances: Sub-batch 1 (Runs 01–10: Fool × 5, Necrobinder × 5, 10W–0L), Sub-batch 2 (Runs 11–30: Ironclad / Silent / Regent / Defect × 5 each, 20W–0L), and Sub-batch 3 (Runs 31–42: two 6-character rotation rounds, 9W–3L). The [results write-up](https://github.com/langwhat/slay-the-spire-2-harness/blob/main/docs/results.md) includes per-run token usage, timing, and technical notes.

| Item | Value |
| --- | --- |
| Game | Slay the Spire 2 `v0.115.0` (`5b7e59a8`, macOS headless, Standard, Ascension 10) |
| Core | [`138f682`](https://github.com/langwhat/slay-the-spire-2-harness/commit/138f6821c9b374b165e9f75893e9bd40087a3908) |
| Mode | Minimal mode (`STS2_MINIMAL=true`, `STS2_SHADOW_AHEAD=false`), with [`sts2-short-guides`](https://github.com/langwhat/sts2-short-guides) ([`09dd2da`](https://github.com/langwhat/sts2-short-guides/commit/09dd2da012f7c870850bd755c7333bd19ea1f110)) |
| Model | `gpt-6.3-astra` (Responses protocol, reasoning effort `high`) |

## Runs

| # | Character | Seed | Result | Floor | Core | Files |
| --- | --- | --- | --- | ---: | --- | --- |
| 01 | Fool | `UJ7P9DS89WC4` | Win | 49 | `138f682` | [01-fool/](01-fool/) · [`archive.sqlite`](01-fool/archive.sqlite) · [`eval-source.json`](01-fool/eval-source.json) · [`1797303678.run`](01-fool/1797303678.run) |
| 02 | Fool | `54GB4XAKM8AG` | Win | 49 | `138f682` | [02-fool/](02-fool/) · [`archive.sqlite`](02-fool/archive.sqlite) · [`eval-source.json`](02-fool/eval-source.json) · [`1797303683.run`](02-fool/1797303683.run) |
| 03 | Fool | `D14PN0SRVYRR` | Win | 49 | `138f682` | [03-fool/](03-fool/) · [`archive.sqlite`](03-fool/archive.sqlite) · [`eval-source.json`](03-fool/eval-source.json) · [`1797303688.run`](03-fool/1797303688.run) |
| 04 | Fool | `HLWQRF20Y8L3` | Win | 49 | `138f682` | [04-fool/](04-fool/) · [`archive.sqlite`](04-fool/archive.sqlite) · [`eval-source.json`](04-fool/eval-source.json) · [`1797303693.run`](04-fool/1797303693.run) |
| 05 | Fool | `7ULS01UJCZ6N` | Win | 49 | `138f682` | [05-fool/](05-fool/) · [`archive.sqlite`](05-fool/archive.sqlite) · [`eval-source.json`](05-fool/eval-source.json) · [`1797303698.run`](05-fool/1797303698.run) |
| 06 | Necrobinder | `UES8SZQH481D` | Win | 49 | `138f682` | [06-necrobinder/](06-necrobinder/) · [`archive.sqlite`](06-necrobinder/archive.sqlite) · [`eval-source.json`](06-necrobinder/eval-source.json) · [`1797303703.run`](06-necrobinder/1797303703.run) |
| 07 | Necrobinder | `UKQRW08B9LXN` | Win | 49 | `138f682` | [07-necrobinder/](07-necrobinder/) · [`archive.sqlite`](07-necrobinder/archive.sqlite) · [`eval-source.json`](07-necrobinder/eval-source.json) · [`1797303708.run`](07-necrobinder/1797303708.run) |
| 08 | Necrobinder | `B7LD9653ZS8A` | Win | 49 | `138f682` | [08-necrobinder/](08-necrobinder/) · [`archive.sqlite`](08-necrobinder/archive.sqlite) · [`eval-source.json`](08-necrobinder/eval-source.json) · [`1797303713.run`](08-necrobinder/1797303713.run) |
| 09 | Necrobinder | `B2P17KYMSBME` | Win | 49 | `138f682` | [09-necrobinder/](09-necrobinder/) · [`archive.sqlite`](09-necrobinder/archive.sqlite) · [`eval-source.json`](09-necrobinder/eval-source.json) · [`1797303718.run`](09-necrobinder/1797303718.run) |
| 10 | Necrobinder | `YU9WAR3GLCG6` | Win | 49 | `138f682` | [10-necrobinder/](10-necrobinder/) · [`archive.sqlite`](10-necrobinder/archive.sqlite) · [`eval-source.json`](10-necrobinder/eval-source.json) · [`1797303724.run`](10-necrobinder/1797303724.run) |
| 11 | Ironclad | `QN35SSUZCR4G` | Win | 49 | `138f682` | [11-ironclad/](11-ironclad/) · [`archive.sqlite`](11-ironclad/archive.sqlite) · [`eval-source.json`](11-ironclad/eval-source.json) · [`1797306052.run`](11-ironclad/1797306052.run) |
| 12 | Ironclad | `RJ8XEP3FUTC6` | Win | 49 | `138f682` | [12-ironclad/](12-ironclad/) · [`archive.sqlite`](12-ironclad/archive.sqlite) · [`eval-source.json`](12-ironclad/eval-source.json) · [`1797306056.run`](12-ironclad/1797306056.run) |
| 13 | Ironclad | `LUPC2CERX0AK` | Win | 49 | `138f682` | [13-ironclad/](13-ironclad/) · [`archive.sqlite`](13-ironclad/archive.sqlite) · [`eval-source.json`](13-ironclad/eval-source.json) · [`1797306061.run`](13-ironclad/1797306061.run) |
| 14 | Ironclad | `FQAF50AASYPQ` | Win | 49 | `138f682` | [14-ironclad/](14-ironclad/) · [`archive.sqlite`](14-ironclad/archive.sqlite) · [`eval-source.json`](14-ironclad/eval-source.json) · [`1797306066.run`](14-ironclad/1797306066.run) |
| 15 | Ironclad | `UUFBU41VCPDY` | Win | 49 | `138f682` | [15-ironclad/](15-ironclad/) · [`archive.sqlite`](15-ironclad/archive.sqlite) · [`eval-source.json`](15-ironclad/eval-source.json) · [`1797306072.run`](15-ironclad/1797306072.run) |
| 16 | Silent | `X8CQDR54ZDEE` | Win | 49 | `138f682` | [16-silent/](16-silent/) · [`archive.sqlite`](16-silent/archive.sqlite) · [`eval-source.json`](16-silent/eval-source.json) · [`1797306077.run`](16-silent/1797306077.run) |
| 17 | Silent | `HYEPMJ2DEFZU` | Win | 49 | `138f682` | [17-silent/](17-silent/) · [`archive.sqlite`](17-silent/archive.sqlite) · [`eval-source.json`](17-silent/eval-source.json) · [`1797306082.run`](17-silent/1797306082.run) |
| 18 | Silent | `ZS5DXD6QXCC3` | Win | 49 | `138f682` | [18-silent/](18-silent/) · [`archive.sqlite`](18-silent/archive.sqlite) · [`eval-source.json`](18-silent/eval-source.json) · [`1797306087.run`](18-silent/1797306087.run) |
| 19 | Silent | `UFVAUFT71TQE` | Win | 49 | `138f682` | [19-silent/](19-silent/) · [`archive.sqlite`](19-silent/archive.sqlite) · [`eval-source.json`](19-silent/eval-source.json) · [`1797306092.run`](19-silent/1797306092.run) |
| 20 | Silent | `TND4NPKZ58WA` | Win | 49 | `138f682` | [20-silent/](20-silent/) · [`archive.sqlite`](20-silent/archive.sqlite) · [`eval-source.json`](20-silent/eval-source.json) · [`1797306097.run`](20-silent/1797306097.run) |
| 21 | Regent | `46ZJ8DSWMZGU` | Win | 49 | `138f682` | [21-regent/](21-regent/) · [`archive.sqlite`](21-regent/archive.sqlite) · [`eval-source.json`](21-regent/eval-source.json) · [`1797307243.run`](21-regent/1797307243.run) |
| 22 | Regent | `HQ6XRHMVM8QP` | Win | 49 | `138f682` | [22-regent/](22-regent/) · [`archive.sqlite`](22-regent/archive.sqlite) · [`eval-source.json`](22-regent/eval-source.json) · [`1797307495.run`](22-regent/1797307495.run) |
| 23 | Regent | `MJALQK6LUV25` | Win | 49 | `138f682` | [23-regent/](23-regent/) · [`archive.sqlite`](23-regent/archive.sqlite) · [`eval-source.json`](23-regent/eval-source.json) · [`1797307567.run`](23-regent/1797307567.run) |
| 24 | Regent | `ADL67TEYPGU2` | Win | 49 | `138f682` | [24-regent/](24-regent/) · [`archive.sqlite`](24-regent/archive.sqlite) · [`eval-source.json`](24-regent/eval-source.json) · [`1797307588.run`](24-regent/1797307588.run) |
| 25 | Regent | `SYA1CJE6BEVM` | Win | 49 | `138f682` | [25-regent/](25-regent/) · [`archive.sqlite`](25-regent/archive.sqlite) · [`eval-source.json`](25-regent/eval-source.json) · [`1797307603.run`](25-regent/1797307603.run) |
| 26 | Defect | `FQRTT6B6FJUX` | Win | 49 | `138f682` | [26-defect/](26-defect/) · [`archive.sqlite`](26-defect/archive.sqlite) · [`eval-source.json`](26-defect/eval-source.json) · [`1797307669.run`](26-defect/1797307669.run) |
| 27 | Defect | `RV8YR7EYDW3V` | Win | 49 | `138f682` | [27-defect/](27-defect/) · [`archive.sqlite`](27-defect/archive.sqlite) · [`eval-source.json`](27-defect/eval-source.json) · [`1797307825.run`](27-defect/1797307825.run) |
| 28 | Defect | `FU2CVF5KWRVP` | Win | 49 | `138f682` | [28-defect/](28-defect/) · [`archive.sqlite`](28-defect/archive.sqlite) · [`eval-source.json`](28-defect/eval-source.json) · [`1797307862.run`](28-defect/1797307862.run) |
| 29 | Defect | `9N5GZNQDPTEF` | Win | 49 | `138f682` | [29-defect/](29-defect/) · [`archive.sqlite`](29-defect/archive.sqlite) · [`eval-source.json`](29-defect/eval-source.json) · [`1797308062.run`](29-defect/1797308062.run) |
| 30 | Defect | `P7LR6SU3MCG3` | Win | 49 | `138f682` | [30-defect/](30-defect/) · [`archive.sqlite`](30-defect/archive.sqlite) · [`eval-source.json`](30-defect/eval-source.json) · [`1797308067.run`](30-defect/1797308067.run) |
| 31 | Ironclad | `G8G5LXQ3PCHY` | Win | 49 | `138f682` | [31-ironclad/](31-ironclad/) · [`archive.sqlite`](31-ironclad/archive.sqlite) · [`eval-source.json`](31-ironclad/eval-source.json) · [`1797320400.run`](31-ironclad/1797320400.run) |
| 32 | Silent | `D431SELZ0E2N` | Win | 49 | `138f682` | [32-silent/](32-silent/) · [`archive.sqlite`](32-silent/archive.sqlite) · [`eval-source.json`](32-silent/eval-source.json) · [`1797320405.run`](32-silent/1797320405.run) |
| 33 | Regent | `24ND9DH9CAU3` | Win | 49 | `138f682` | [33-regent/](33-regent/) · [`archive.sqlite`](33-regent/archive.sqlite) · [`eval-source.json`](33-regent/eval-source.json) · [`1797320410.run`](33-regent/1797320410.run) |
| 34 | Necrobinder | `BZXYLF13NV0F` | Win | 49 | `138f682` | [34-necrobinder/](34-necrobinder/) · [`archive.sqlite`](34-necrobinder/archive.sqlite) · [`eval-source.json`](34-necrobinder/eval-source.json) · [`1797320415.run`](34-necrobinder/1797320415.run) |
| 35 | Defect | `SAVGLVKAF5SL` | Win | 49 | `138f682` | [35-defect/](35-defect/) · [`archive.sqlite`](35-defect/archive.sqlite) · [`eval-source.json`](35-defect/eval-source.json) · [`1797320420.run`](35-defect/1797320420.run) |
| 36 | Fool | `154RBL9GRY69` | Win | 49 | `138f682` | [36-fool/](36-fool/) · [`archive.sqlite`](36-fool/archive.sqlite) · [`eval-source.json`](36-fool/eval-source.json) · [`1797320425.run`](36-fool/1797320425.run) |
| 37 | Ironclad | `TH1DC4HL439T` | Win | 49 | `138f682` | [37-ironclad/](37-ironclad/) · [`archive.sqlite`](37-ironclad/archive.sqlite) · [`eval-source.json`](37-ironclad/eval-source.json) · [`1797321888.run`](37-ironclad/1797321888.run) |
| 38 | Silent | `LHCVX1RNXAU1` | Loss | 49 | `138f682` | [38-silent/](38-silent/) · [`archive.sqlite`](38-silent/archive.sqlite) · [`eval-source.json`](38-silent/eval-source.json) · [`1797322173.run`](38-silent/1797322173.run) |
| 39 | Regent | `Q499KQRAXNBX` | Win | 49 | `138f682` | [39-regent/](39-regent/) · [`archive.sqlite`](39-regent/archive.sqlite) · [`eval-source.json`](39-regent/eval-source.json) · [`1797322178.run`](39-regent/1797322178.run) |
| 40 | Necrobinder | `FW033GPAHBCX` | Loss | 33 | `138f682` | [40-necrobinder/](40-necrobinder/) · [`archive.sqlite`](40-necrobinder/archive.sqlite) · [`eval-source.json`](40-necrobinder/eval-source.json) · [`1797322364.run`](40-necrobinder/1797322364.run) |
| 41 | Defect | `22SP3K1867H1` | Win | 49 | `138f682` | [41-defect/](41-defect/) · [`archive.sqlite`](41-defect/archive.sqlite) · [`eval-source.json`](41-defect/eval-source.json) · [`1797322520.run`](41-defect/1797322520.run) |
| 42 | Fool | `ADHFPHW98J39` | Loss | 49 | `138f682` | [42-fool/](42-fool/) · [`archive.sqlite`](42-fool/archive.sqlite) · [`eval-source.json`](42-fool/eval-source.json) · [`1797322632.run`](42-fool/1797322632.run) |
