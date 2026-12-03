# Blind field run, 3 December 2026 — C18, C19, C20, C21 without the prefilter

Ten random production files (50–500 lines; tests, docs, examples, scripts,
migrations, vendored and build trees excluded by path) per repository, fixed
seed. Each file judged whole against the four cards by deepseek-flash (through
`pi`); every `dirty` place re-read with the card and the whole file by
deepseek-v4-pro. No prefilter, so the counts measure what the cards find in
ordinary code and how much of it the `tools/search.py` signs let through.
Private repositories: counters only.

Cells: places flagged by flash / confirmed by pro.

| Repository | files | C18 | C19 | C20 | C21 |
|---|---:|---:|---:|---:|---:|
| prefect | 10 | 0 / 0 | 0 / 0 | 2 / 1 | 0 / 0 |
| crewAI | 10 | 2 / 2 | 0 / 0 | 17 / 14 | 0 / 0 |
| agno | 10 | 1 / 1 | 1 / 1 | 20 / 12 | 0 / 0 |
| pydantic-ai | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| fastmcp | 10 | 0 / 0 | 0 / 0 | 14 / 12 | 0 / 0 |
| langchain | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| vllm | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| Radarr | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| elsa-core | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| tuti | 10 | 6 / 4 | 2 / 0 | 2 / 2 | 0 / 0 |
| private code, 5 repositories | 50 | 19 / 19 | 1 / 1 | 29 / 24 | 0 / 0 |
| **total** | **150** | **28 / 26** | **4 / 2** | **84 / 65** | **0 / 0** |

Prefilter reach on the confirmed files (distinct file and card pairs; a file the signs flag for that card counts):
C18 5 of 18 with the 24.11 signs, 15 of 18 with the 03.12 signs (the misses:
two schema migrations, now skipped as not rules, and one web3 RPC call);
C20 7 of 22 → 15 of 22. Candidate volume on the same trees: C18 7.8k → 16.5k
lines, C20 9.8k → 30.5k — C20 fits a diff check (`tools/check.py`) better
than a whole-repository sweep.

Decisions: C18 and C20 keep, signs widened (ORM, Prisma, JDBC, EF Core, TS
form and `res.json()` reads); C20 counts one place per function. C19 retired.
C21 keeps: 0 here and 1 of 1235 OSS candidates on 27.11, but 6 hand-confirmed
places on private code on 27.11 — a pattern of agent-written read-side
projections that mature OSS barely has.

Exam after the change (deepseek-flash, 3 answers, worst counts, whole corpus):
C18 15/15 dirty found, 1/15 clean flagged; C20 14/15, 0/15 — both pass
(see `exam/results/2026-12-03/`).

