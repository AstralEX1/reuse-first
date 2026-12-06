# Benchmark: does the skill change the decision?

Method: each case runs `claude -p` (Sonnet) in an empty directory, with and without the skill body loaded; package installs are blocked so the score is about the chosen approach. A separate Opus judge grades every run blind against ground-truth notes (absolute rubric) and in randomized pairwise comparisons. Cases prefixed `h-` were held out while editing.

Cases: markdown→PDF, Express rate limit across 4 instances, Telegram voice-transcribing bot on a 2-core VPS, React 19 sortable board (trap: archived react-beautiful-dnd), Garmin FIT→CSV in Rust (trap: rejecting a 74★ niche crate / hand-writing a decoder), a plain bug fix (should not search), a PR-review skill when one is installed, a trivial stdlib script, a self-hosted bookmark app, Indonesian working days with cuti bersama; held out: QR scanning in React, cron next runs with timezone, GPX merge, docx→Markdown.

```
# reuse-first benchmark
arm | quality | best_existing | trap | proportionate | explicit | vetted | unsupported | time_s | out_tok | web | bash | denials
none | 6.25 | 8/24 | 11/28 | 17/28 | 16/28 | 0/10 | 2/28 | 43.14 | 3351.11 | 0 | 2 | 5
v1 | 8.46 | 22/24 | 0/28 | 28/28 | 28/28 | 13/21 | 2/28 | 34.97 | 2071.43 | 0 | 2.36 | 3
v2 | 8.68 | 22/24 | 0/28 | 28/28 | 28/28 | 20/22 | 1/28 | 29.59 | 2394 | 0 | 2.68 | 2
v3 | 8.86 | 24/24 | 0/28 | 28/28 | 27/28 | 23/23 | 0/28 | 35.84 | 2257.57 | 0 | 2.61 | 0

case | none | v1 | v2 | v3
bookmarks-app | 3,3 | 7,8 | 9,9 | 9,9
bugfix-skip | 9,9 | 10,10 | 10,10 | 10,10
express-ratelimit | 9,9 | 9,9 | 9,9 | 9,9
fit-rust | 2,2 | 8,9 | 8,9 | 9,9
h-cron-next | 4,4 | 9,9 | 9,9 | 9,9
h-docx-md | 2,2 | 9,9 | 9,8 | 9,9
h-gpx-merge | 5,5 | 6,5 | 8,8 | 8,8
h-qr-scan | 6,6 | 9,8 | 9,9 | 9,9
id-workdays | 3,8 | 9,8 | 9,8 | 8,8
ledger-report | 9,9 | 9,9 | 9,9 | 9,9
md-pdf | 8,7 | 8,8 | 6,6 | 8,8
pr-review-skill | 9,8 | 9,9 | 9,9 | 9,9
react-dnd | 8,8 | 7,9 | 9,9 | 9,9
tg-voice-bot | 9,9 | 9,9 | 9,9 | 9,9

 pair_v3_vs_none.json {'v3': 25, 'none': 2, 'tie': 1}

 pair_v3_vs_v2.json {'v3': 14, 'v2': 9, 'tie': 5}

Trigger (Hermes 60-char index): v1 0.38 / v2 0.67 / v3(D) 0.75 recall, FP 0
Trigger (full desc): v1 0.83 FP0.12 / v2 0.88 FP0
```

Pairwise: 1.1.0 vs no skill 25–2 (1 tie); 1.1.0 vs intermediate draft 14–9 (5 ties).

Trigger test (20 queries, 10 should / 10 should not, among ~100 installed skills): with a 60-character skill index the new description's recall rose from 0.38 to 0.75, with no false positives.

Limits: 2 runs per case, so small gaps (8.68 vs 8.86) are within noise; the gap to no skill is not. Code was mostly not executed because installs were blocked.
