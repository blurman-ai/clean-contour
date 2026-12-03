# Blind field run, 3 December 2026 — C22–C28

Same protocol and the same 150 files as `blind-c18-c21.md` (ten random
production files per repository, fixed seed; deepseek-flash judges the whole
file against the cards, deepseek-v4-pro re-reads every `dirty`). Private
repositories: counters only. Cells: flagged by flash / confirmed by pro.

| Repository | files | C22 | C23 | C24 | C25 | C26 | C27 | C28 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| prefect | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 1 | 0 / 0 | 0 / 0 |
| crewAI | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 1 | 2 / 2 | 3 / 3 | 0 / 0 |
| agno | 10 | 8 / 7 | 1 / 1 | 0 / 0 | 0 / 0 | 2 / 2 | 2 / 0 | 0 / 0 |
| pydantic-ai | 10 | 0 / 0 | 0 / 0 | 1 / 1 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| fastmcp | 10 | 4 / 3 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| langchain | 10 | 0 / 0 | 1 / 1 | 0 / 0 | 0 / 0 | 0 / 0 | 2 / 2 | 0 / 0 |
| vllm | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| Radarr | 10 | 4 / 4 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 1 | 0 / 0 |
| elsa-core | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 |
| tuti | 10 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 0 / 0 | 1 / 1 | 0 / 0 |
| private code, 5 repositories | 50 | 3 / 3 | 0 / 0 | 0 / 0 | 2 / 2 | 1 / 1 | 8 / 8 | 2 / 0 |
| **total** | **150** | **19 / 17** | **2 / 2** | **1 / 1** | **3 / 3** | **6 / 6** | **17 / 15** | **2 / 0** |

Impact of confirmed places (high / medium / low): C22 4/10/3; C23 0/1/1; C24 0/1/0; C25 1/2/0; C26 0/6/0; C27 0/10/5; C28 0/0/0.

Rare cards were also run on files their own signs pick (up to 6 per
repository, same 15 repositories, same two models), because ten random files
undercount a rare shape:

- C23: 89 files, 12 flagged, 11 confirmed in 10 files.
- C24: 81 files, 28 flagged, 27 confirmed in 14 files.
- C28: 57 files, 6 flagged, 2 confirmed in 1 files.

Decisions:

- C22, C25, C26, C27 keep: real places at a low rejection rate; C22 and C27
  are the most productive cards of the run, C27 mostly on private code.
- C23 keeps: rare in random files, but on its own signs it confirmed 10 of 89
  files — ORM hooks and event listeners that write to the database.
- C24 tightened: about half of its prefiltered confirmations were dropped UI
  promises (`void navigate(…)`, clipboard writes) and one bundled build file;
  these no longer count and bundled assets are skipped. Exam after the change
  (deepseek-flash, 3 answers, worst counts): 10/10 dirty found, 0/10 clean
  flagged.
- C28 retired: no confirmation in 150 random files, one confirmed file in 57
  picked by its signs; C15 still catches a refusal shown without its code.

