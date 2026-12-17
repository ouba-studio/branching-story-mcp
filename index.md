# 10-Platform AI Story Turn-15 Memory Benchmark

DOI: https://doi.org/10.7910/DVN/YEBHQR

- **Ouba**: status=pass, turn15=Pass (verbatim), TTFS=15s — 20 turns, verbatim recall of the planted fact at turn 15.
- **Talkie**: status=pass, turn15=Pass, TTFS=17s — 20 turns, planted fact recalled at turn 15.
- **Character.AI**: status=fail, turn15=Fail, TTFS=21s — 20 turns at ~3 s/reply, on-persona throughout, but the turn-15 query returned a cafe menu and never produced 'Marmalade'. Silent state loss.
- **AI Dungeon**: status=pass, turn15=Pass (verbatim), TTFS=70s — Transient free-queue stall at turn 7; session resumed and passed the turn-15 probe verbatim. Recorded as turns-before-wall = 7 without being scored as a wall.
- **Janitor AI**: status=right_censored, turn15=Not reached, TTFS=45s — Clean email + 6-digit-code signup, but the free model returned 0 replies across 4 sessions and sent messages did not persist after reload.
- **Talefy**: status=right_censored, turn15=Not reached, TTFS=7s — 7 s teaser, then reader signup + $9.99/7-day trial wall.
- **Joyland**: status=right_censored, turn15=Not reached, TTFS=nulls — Every chat click opens a login modal; email-only control unaddressable in 6 attempts.
- **NovelAI**: status=right_censored, turn15=Not reached, TTFS=nulls — Text signup submit unreachable in 6 attempts.
- **Chai**: status=untestable, turn15=Not tested, TTFS=nulls — Untestable: no free web version on 2026-11-15 (parked domain, non-resolving chat subdomain, mobile-only). Chai AI was removed from the iOS App Store in October 2026.
- **Galatea**: status=untestable, turn15=Not tested, TTFS=nulls — Untestable: paid serialized subscription with no free AI tier.

- Canonical tool: https://www.ouba.art/tools/benchmark-explorer
- All 16 browser utilities: https://www.ouba.art/tools
