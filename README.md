# clean-contour

Rules for code whose objects have a lifecycle (an order, a payment, a build, an attempt), check cards that let a coding agent find violations one code location at a time, and an exam that measures whether a given model can run those cards.

Background: [A clean room for coding agents](https://blurman-ai.github.io/clean-room/) (Russian version on [Habr](https://habr.com/ru/articles/1101314/)).

Measured results on agent-written open-source projects: [FIELD-RESULTS.md](FIELD-RESULTS.md).

## Files

| Path | What it is | Who reads it |
|---|---|---|
| `RULES.md` | 17 principles, signs of a dirty contour, how to move an entity into the clean contour | an agent that writes or changes an entity with a lifecycle |
| `skills/clean-contour-check/SKILL.md` | 27 cards (C1–C29; C19 and C28 retired): search pattern, closed questions, verdict rule, exclusions, dirty and clean example | an agent that checks code |
| `exam/` | runner and corpus of 630 labelled fragments | whoever edits a card or picks a model for checking |

## Install as a Claude Code plugin

```
/plugin marketplace add blurman-ai/plugins
/plugin install clean-contour@blurman-ai
```

The plugin gives the `clean-contour-check` skill. The rules still go into the project: copy `RULES.md` to `docs/clean-contour.md` and add the `AGENTS.md` line from the next section.

## Install into a project

Run from the root of the target project:

```bash
git clone --depth 1 https://github.com/blurman-ai/clean-contour /tmp/clean-contour
cp /tmp/clean-contour/RULES.md docs/clean-contour.md
mkdir -p .claude/skills .agents/skills
cp -r /tmp/clean-contour/skills/clean-contour-check .claude/skills/   # Claude Code
cp -r /tmp/clean-contour/skills/clean-contour-check .agents/skills/   # Codex, Cursor and others
```

Then add one line to `AGENTS.md` (or `CLAUDE.md`):

```markdown
Code of an entity with a lifecycle follows docs/clean-contour.md; check it with the clean-contour-check skill.
```

Keep the copies unchanged. To change a card, change it here and copy again; a local edit drifts from the exam corpus.

## When to run the check

- Before fixing a bug: on the file being fixed.
- Before closing a task: on your own diff.
- On request "hygiene <area>" or "clean-contour check <area>": on that area.

## How to run the check

Follow the "Procedure" section of `SKILL.md`. In short: for each card, run its **Search** over the files in scope; every hit is a candidate. Drop candidates listed under **Does not count**. Open 30–60 lines around the candidate and answer the card's **Questions** in order with `yes`, `no` or `unclear`, using only lines inside the fragment. Take the verdict from **Dirty if**. One output line per candidate:

```
file:line | C<N> | answers, comma separated | dirty / clean / unclear | one sentence: what comes from where
```

Example:

```
src/features/order/useSave.ts:21 | C15 | yes, yes, no, no | dirty | the error handler does not read the refusal code and shows one text for every cause
```

## What to do with the result

- `dirty` inside your diff: fix it before closing the task.
- `dirty` outside your diff: report the line; do not fix it "while at it".
- `unclear`: hand the location to a stronger model or a human.
- The same thing broke three times after three fixes: stop patching; the entity needs to move into the clean contour (`RULES.md`, the section on moving an entity into the clean contour).

## Which model may run which card

A card looks at one location, so a cheap model can run it if it passes the exam: at least 90% of dirty fragments found and at most 10% of clean ones flagged.

Measured on 11.11.2026, 3 answers per fragment, worst answer counts:

| Card | DeepSeek flash | Haiku | Sonnet |
|---|---|---|---|
| C2, C3, C5, C6, C9, C11, C12, C13, C16, C17 | pass | pass | pass, except C9 |
| C10 | pass | pass | pass |
| C4, C14 | fail | pass | pass |
| C1 | fail | pass | pass |
| C8 | fail | fail | pass |
| C7, C15 | fail | fail | fail |

On 27.11 C15 was split into three cards (C15 code-not-read, C27 one-text-for-
many-causes, C28 client-declared code lists) and C7 question 1 was rewritten
as a test the fragment answers. All four pass on deepseek-v4-flash (see
`exam/results/2026-11-27/`); C7 and C15 leave the strong list. The Haiku and
Sonnet columns have not been re-measured after the split.

C2, C5, C10 and C11 were rewritten on 11.11 so that the answer follows from the fragment: C2 judges the branch, not whether the entity also has a stored field; C5 compares outcomes, not phrasing; C10 asks whether the composition is declared, not whether parts "could" be accepted alone; C11 requires a way out for the death of the process too, not only for a refusal and a timeout. C1 passed on DeepSeek on 03.11 and fails on the same fragments now, which is model drift. Sonnet flags test parametrization on C9 that the card excludes.

C18, C19 and C20 were added on 24.11.2026 and measured the same way (3 answers per fragment, worst counts): each passes the holdout on a weak model (3/3 dirty, 0/3 clean) and on Jev (see `exam/results/2026-11-24/`), so they join the cheap list. On 27.11 their corpus grew from Python-only to five languages (10 TypeScript, Kotlin, Go and C# fragments per card) and the cards pass again on DeepSeek flash over the whole corpus (see `exam/results/2026-11-27/`).

C21 was added on 27.11.2026 and measured on deepseek-v4-flash with 3 answers per fragment, worst answer counts: dev 10/10 dirty found and 0/10 clean flagged, holdout 5/5 dirty found and 0/5 clean flagged (see `exam/results/2026-11-27/`), so it joins the cheap list.

C22 (an external call without a deadline) was added the same day and measured the same way, whole corpus (20 fragments × 3): 10/10 dirty found, 0/10 clean flagged (see `exam/results/2026-11-27/`), and joins the cheap list. C23 (a side effect hidden in a constructor, a getter, or an ORM hook) passed the same gate after one clean fragment was rewritten to the card's own clean case (see `exam/results/2026-11-27/`). C24 (a background task whose failure is lost) passed with 10/10 dirty and 1/10 clean flagged, exactly at the gate (see `exam/results/2026-11-27/`). C25 (the clock or the random generator called inside a rule) failed its first pass with 8/10 recall and passed 10/10 / 0/11 after the card named the boundary caller and the writer-computed stored deadline explicitly (see `exam/results/2026-11-27/`). C26 (an environment variable read inside business logic; issue #32) passed 16/16 / 0/16 after its corpus grew to five languages — it takes the number C26 because C21 was already taken by issue #39's card.

C29 was added on 03.12.2026 after an audit in which a slice's contour instruments stayed green with defects planted: the transition matrix called the shared helper with the table it was checking, and the control cases checked regexes and lists instead of running the instrument. The card reads test files, so its search is manual. Its corpus (10 dirty, 10 clean, Python and TypeScript) is in place, the card is not measured yet and stays on the strong list until it passes the holdout.

C19 (logic imports the transport layer) was retired on 03.12.2026. A blind run over 150 random production files in 15 repositories (DeepSeek flash, every flag re-read by DeepSeek pro) confirmed 2 places, one of them arguable; the 24.11 field run confirmed 2 of 4. The import shapes it looks for are rare in practice, and where a rule does reach the transport, C18 already catches the call. The number stays free so old reports keep their meaning.

C28 (the client declares the refusal codes itself) was retired the same day. Over the same 150 random files it confirmed nothing (2 flags, both rejected), and over 57 files its own signs picked across the same repositories it confirmed one file. C15 still catches a refusal that reaches the user without its code. The same run tightened C24: a dropped UI promise with no state behind it (`void navigate(…)`, clipboard writes) and bundled build output no longer count — they were half of its prefiltered flags (see `field/2026-12-03/blind-c22-c28.md`).

| Cards | Who runs them |
|---|---|
| C2, C3, C5, C6, C7, C9, C11, C12, C13, C15, C16, C17, C18, C20, C21, C22, C23, C24, C25, C26, C27 | a cheap model is enough |
| C1, C4, C8, C10, C14, C29 | a strong model or a human |

C10 passes the exam but goes to a strong model: on a real backend 2 of 15 places it flagged were dirty. A dirty verdict from a cheap model on real code is a candidate for reading, not a finding: on that product 7 of the 60 places DeepSeek flagged held up when read, on the C# projects below about half.

For another model, run the exam first: [exam/README.md](exam/README.md).

The corpus is mostly Python and TypeScript; C18, C20, C21, C26 and C27 also carry TypeScript, Kotlin, Go and C# fragments, and C17 has C# view models and Django templates. A fuller corpus for another language goes into its own directory and runs with `bin/exam --corpus exam/corpus-<lang>`.

## C#

The cards name C# signs for EF Core, Dapper, ASP.NET Core (controllers and minimal APIs), Blazor and MVVM clients (WPF, MAUI, Avalonia). `RULES.md` shows how the instruments look in C#: an assembly per entity with `private set`, an architecture test, `BannedApiAnalyzers` on old names, a field registry over `DbContext.Model`, and an exhaustive `switch` over the refusal code enum with CS8509 as an error. Install is the same; `.Tests` projects, EF migrations and generated `*.g.cs` are excluded from every search. `tools/cs_search.py <repo>` prints candidates for every card's C# signs, one line per hit; each hit is then read against the card.

## Search

`tools/search.py <repo> [--lang py,ts,kt,go,cs] [--cards C4,C11]` prints candidates for every card, one line per hit, in the same `card<TAB>file:line<TAB>line` format as `tools/cs_search.py`. The language is taken from the file extension; the signs live in `skills/clean-contour-check/signs.json` (card → language → regexes, plus a per-language skip list for tests, migrations, generated and vendored code). `tools/search.py --selftest` checks that every regex compiles, every card C1–C28 is present, each pattern hits its fixture line, and the skip list drops a test file.

A sign the card describes over several lines (C5 name pairs, C10 a `raise` inside a loop over parts, C14 a `GET` handler that writes) is a `{"manual": …}` entry and is not searched. The Python, TypeScript, Kotlin and Go signs are not yet narrowed by reading their hits: on one 260k-line Python backend they gave about 8000 candidates, most of them from C7, C9, C15 and C16.

## Run the whole check

`tools/check.py` runs the whole check over a repository's own diff (or all of
it): it collects candidates with `tools/search.py`, sends cheap cards to a
cheap model and strong cards (plus a cheap model's `dirty`/`unclear`) to a
strong model, and prints one skill line per candidate plus a summary per card.
Which cards go to which model is read from
`skills/clean-contour-check/routing.json`, built from the exam results.

```bash
SYS='You review code. Answer with one line in the required format.'
python3 tools/check.py --repo /path/to/repo --diff HEAD~1..HEAD \
  --cheap-cmd "claude -p --model haiku --tools '' --no-session-persistence --system-prompt '$SYS'" \
  --strong-cmd "claude -p --model sonnet --tools '' --no-session-persistence --system-prompt '$SYS'"
```

`--cheap-cmd` and `--strong-cmd` are shell commands with the same stdin→stdout
contract as `bin/exam --model-cmd`. `--strong-cmd` may be omitted: then a cheap
`dirty` is printed as `candidate` and strong-card candidates are listed as not
checked. Use `--all` instead of `--diff` to check every candidate, `--dry-run`
to print the candidates and the plan without calling a model, and
`--max-candidates N` (default 300) to refuse a run that is too large.

## A Jev prefilter

`tools/jev_judge.py` is a zero-dependency adapter to the discriminator judge
Jev (`jev-latest`, TypeSafe AI). It reads the prompt from stdin and prints one
answer line, so it plugs straight into `--model-cmd` / `--cheap-cmd`:

```bash
python3 tools/jev_judge.py                    # judge: argmax of dirty/clean/unclear
python3 tools/jev_judge.py --clean-threshold 0.85   # prefilter: drop confident clean

# Prefilter every card (including strong ones) before escalating to a strong model:
python3 tools/check.py --repo /path/to/repo --diff HEAD~1..HEAD --prefilter \
  --cheap-cmd "python3 tools/jev_judge.py --clean-threshold 0.85" \
  --strong-cmd "claude -p --model sonnet --tools '' --no-session-persistence --system-prompt '$SYS'"
```

It calls `https://api.typesafe.ai/v1/systemone` with the `TYPESAFE_API_KEY`
environment variable, and returns calibrated probabilities
`p_dirty` / `p_clean` / `p_unclear`. In prefilter mode a fragment with
`p_clean >= T` is printed as `clean` (dropped) and everything else as `unclear`,
which `tools/check.py` escalates to the strong model (pass `--prefilter` to
`tools/check.py` so strong cards go through the prefilter too); a missing key,
a failed request or an unparsable answer is also `unclear`, never a confident `clean`.

Measured on the C1–C17 corpus: Jev passes 12 of 17 cards on the official gate
and, as a prefilter, drops **63.5%** of clean fragments at **99.5%** recall
(`p_clean >= 0.85`) or **50.3%** at **100%** recall (`p_clean >= 0.90`) for
**~$0.09 per 1 000 candidates**. Numbers and thresholds: `exam/results/2026-11-24/`.

## License

Apache 2.0, see [LICENSE](LICENSE).
