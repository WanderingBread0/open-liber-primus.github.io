# Handoff

Open the pull requests in this order. Each branch is on the fork; the pull request title is the branch name.

| # | branch | files | verdicts | guard | leads | pull request line |
|---|--------|-------|----------|-------|-------|-------------------|
| 1 | bruteforce-seg07-recurrence2 | 20 | 20 VERIFIED, dead_end | exit 0 | none | 20 of 21 chunks of every order-2 recurrence key on segment 7: dead end. |
| 2 | bruteforce-seg08-recurrence2 | 20 | 20 VERIFIED, dead_end | exit 0 | none | 20 of 33 chunks of every order-2 recurrence key on segment 8: dead end. |
| 3 | bruteforce-seg12-recurrence2 | 20 | 20 VERIFIED, dead_end | exit 0 | none | 20 of 29 chunks of every order-2 recurrence key on segment 12: dead end. |
| 4 | bruteforce-seg13-recurrence2 | 20 | 20 VERIFIED, dead_end | exit 0 | none | 20 of 44 chunks of every order-2 recurrence key on segment 13: dead end. |
| 5 | bruteforce-seg14-recurrence2 | 20 | 20 VERIFIED, dead_end | exit 0 | none | 20 of 46 chunks of every order-2 recurrence key on segment 14: dead end. |
| 6 | classtest-seg01-progressive-doublets | 1 | VERIFIED, not_excluded (control) | exit 0 | none | Control: progressive keys on solved section 1 are not ruled out (p = 0.325). |
| 7 | classtest-seg05-progressive-doublets | 1 | VERIFIED, not_excluded (control) | exit 0 | none | Control: progressive keys on solved section 5 are not ruled out (p = 0.345). |
| 8 | classtest-seg07-progressive-doublets | 1 | VERIFIED, excluded | exit 0 | none | Progressive keys (1-60 runes, any step) ruled out on segment 7: 4 doublets, the class gives 13 to 42. |
| 9 | classtest-seg08-progressive-doublets | 1 | VERIFIED, excluded | exit 0 | none | Progressive keys (1-60 runes, any step) ruled out on segment 8: 6 doublets, the class gives 16 to 60. |
| 10 | classtest-seg09-progressive-doublets | 1 | VERIFIED, excluded | exit 0 | none | Progressive keys (1-60 runes, any step) ruled out on segment 9: 9 doublets, the class gives 22 to 94. |
| 11 | classtest-seg11-progressive-doublets | 1 | VERIFIED, excluded | exit 0 | none | Progressive keys (1-60 runes, any step) ruled out on segment 11: 10 doublets, the class gives 33 to 94. |
| 12 | classtest-seg12-progressive-doublets | 1 | VERIFIED, excluded | exit 0 | none | Progressive keys (1-60 runes, any step) ruled out on segment 12: 11 doublets, the class gives 14 to 61. |
| 13 | classtest-seg13-progressive-doublets | 1 | VERIFIED, excluded | exit 0 | none | Progressive keys (1-60 runes, any step) ruled out on segment 13: 13 doublets, the class gives 31 to 81. |
| 14 | classtest-seg14-progressive-doublets | 1 | VERIFIED, excluded | exit 0 | none | Progressive keys (1-60 runes, any step) ruled out on segment 14: 12 doublets, the class gives 29 to 84. |
| 15 | classtest-seg15-progressive-doublets | 1 | VERIFIED, excluded | exit 0 | none | Progressive keys (1-60 runes, any step) ruled out on segment 15: 21 doublets, the class gives 65 to 172. |

## Notes

- Model published in the records: claude-sonnet-5-6.
- Rows 1-5 are official task chunks. Rows 6-15 are free-form class tests, so a maintainer merges them by hand.
  Open the two controls (rows 6 and 7) first.
- No LEAD or STRUCTURE LEAD in any search.
- Left open after rows 1-5 (chunks): segment 7: 1, segment 8: 13, segment 12: 9, segment 13: 24, segment 14: 26.
