# OSS field run: C18, C19, C20 (24 November 2026)

Checked on 24 November 2026 against six open-source repositories cloned in the 11 November field batch (`Ombi`, `Radarr`, `crewAI`, `elsa-core`, `prefect`, `tuti`), using the narrowed search signs in `skills/clean-contour-check/signs.json` (up to 12 candidate files per `(repo, card)`).

Pipeline: **DeepSeek Flash** (weak filter, 175 candidates) → **Gemini 4 Neon** (strong verifier reading full source files for all 36 `dirty` flags). Nothing was modified or patched in any of the target repositories.

## Summary (`confirmed / flagged by DeepSeek Flash`)

| Repository | C18 | C19 | C20 | Total |
|---|---:|---:|---:|---:|
| `Ombi` | 1 / 1 | 0 / 0 | 0 / 0 | **1 / 1** |
| `Radarr` | 0 / 0 | 0 / 0 | 1 / 1 | **1 / 1** |
| `crewAI` | 4 / 4 | 1 / 2 | 2 / 4 | **7 / 10** |
| `elsa-core` | 1 / 6 | 1 / 1 | 1 / 4 | **3 / 11** |
| `prefect` | 2 / 2 | 0 / 1 | 4 / 5 | **6 / 8** |
| `tuti` | 1 / 2 | 0 / 0 | 1 / 3 | **2 / 5** |
| **Total** | **9 / 15** | **2 / 4** | **9 / 17** | **20 / 36 (55.6%)** |

## Confirmed findings

### High impact

| Repo | Card | File:line | What the code does |
|---|---|---|---|
| `prefect` | C18 | `src/prefect/server/services/pause_expirations.py:28` | `fail_expired_pause` runs raw SQLAlchemy `session.execute(sa.select(...))` and enforces the pause-timeout expiry rule and `states.Failed` transition in the same function, bypassing the existing `models.flow_runs` layer. |
| `crewAI` | C18 | `lib/crewai/src/crewai/skills/registry.py:365` | Skill download mixes direct `httpx.get(...)` with the pinned-version refusal rule, cache storage, event bus emission, `SKILL.md` presence check, and skill activation. |
| `crewAI` | C18 | `lib/crewai-tools/src/crewai_tools/tools/patronus_eval_tool/patronus_eval_tool.py:39` | `_init_run()` (called directly from `__init__`) executes two direct `requests.get` calls and in the same method filters deprecated evaluators, deduplicates by ID, and selects criteria branches. |
| `crewAI` | C19 | `lib/crewai/src/crewai/a2a/auth/server_schemes.py:45` | Core A2A authentication logic (JWT/JWKS/OAuth2/token validation) imports `fastapi.HTTPException` and `fastapi.status` directly, coupling auth schemes to FastAPI's HTTP layer. |
| `tuti` | C18 | `apps/web/src/app/api/email/events/route.ts:37` | Next.js `POST` route handler enforces SES/size/TopicArn/signature rules and directly calls outbound `fetch()` to confirm SNS subscriptions, mapping the result to 200/502. |

### Medium impact

| Repo | Card | File:line | What the code does |
|---|---|---|---|
| `elsa-core` | C19 | `studio/src/modules/Elsa.Studio.Login/Services/ElsaIdentityEndSessionService.cs:2` | Logout service in `Services/` imports `Microsoft.AspNetCore.Components` and invokes Blazor's `NavigationManager.NavigateTo("/", true)` directly alongside token clearing. |
| `Ombi` | C18 | `src/Ombi/Program.cs:136` | `Program.Main` directly runs EF Core transactions (`BeginTransactionAsync`/`SaveChangesAsync`) while computing/updating `urlValue` and host-sync rules in startup logic. |
| `crewAI` | C20 | `lib/crewai-tools/src/crewai_tools/tools/patronus_eval_tool/patronus_eval_tool.py:38` | Raw Patronus API JSON is indexed with literal keys (`"evaluators"`, `"deprecated"`, `"id"`, `"config"`, `"pass_criteria"`) and stored on `self.evaluators`/`self.criteria` as untyped `list[dict[str, str]]`. |
| `prefect` | C20 | `src/integrations/prefect-dbt/prefect_dbt/core/_artifacts.py:250` | Downstream artifact builder reads `node.config.get("meta", {}).get("owner")` by string literals from external dbt `manifest.json` instead of decoding `owner` at the manifest parser boundary. |
| `prefect` | C20 | `src/integrations/prefect-dbt/prefect_dbt/core/runner.py:255` | `_get_node_prefect_config` reads literal `"prefect"` from external manifest `meta` dicts and returns untyped `dict[str, dict[str, Any]]` to callers. |
| `tuti` | C20 | `apps/web/src/app/api/email/events/route.ts:26` | External SNS webhook body is cast with compile-time-only `JSON.parse(text) as SnsMessage` (and `JSON.parse(message.Message) as typeof event`) with no runtime decoder; raw properties are read across `route.ts` and `@/lib/sns`. |

### Low impact

| Repo | Card | File:line | What the code does |
|---|---|---|---|
| `crewAI` | C18 | `lib/cli/src/crewai_cli/task_outputs.py:31` | `load_task_outputs` calls `sqlite3.connect`/`cursor.execute` directly and swallows `sqlite3.Error` into `[]`, conflating DB failure with an empty state. |
| `crewAI` | C18 | `lib/crewai-tools/src/crewai_tools/tools/generate_crewai_automation_tool/generate_crewai_automation_tool.py:52` | Tool `_run` handler calls `requests.post` directly and formats the user-facing response string instead of using `crewai_core.plus_api`. |
| `crewAI` | C20 | `lib/crewai-tools/src/crewai_tools/tools/qdrant_vector_search_tool/qdrant_search_tool.py:132` | Reads raw keys from external search/config payload without a typed decoder. |
| `prefect` | C18 | `examples/run_dbt_with_prefect.py:126` | Mixes direct DB/driver calls with example orchestration logic. |
| `prefect` | C20 | `src/prefect/cli/deploy/_sla.py:30` | Reads raw `"sla"` key from external YAML/JSON and returns untyped `list[dict[str, Any]]` instead of decoding to `SlaTypes` at the file-loading boundary. |
| `prefect` | C20 | `src/prefect/cli/deploy/_triggers.py:61` | Same pattern as `_sla.py` for `"triggers"` in deployment config. |
| `Radarr` | C20 | `frontend/src/Settings/CustomFormats/CustomFormats/ImportCustomFormatModalContentConnector.js:63` | UI connector parses user JSON and traverses raw keys (`'specifications'`, `'id'`, `'fields'`) directly into Redux actions without decoding to a typed model. |
| `elsa-core` | C18 | `studio/react/src/main.tsx:15` | Startup entry mixes direct `fetch` with app configuration/boot logic. |
| `elsa-core` | C20 | `scripts/prepare_consolidated_build.py:143` | Reads raw string keys from external JSON build metadata without a decoder. |

## False-positive patterns (16 of 36)

1. **Test harnesses and upgrade fixtures outside `tests/` (9 of 16):** integration-test fixture runners in `elsa-core` (`scripts/integration-program/run_secrets_*_upgrade_fixture.py`, `run_slack_package_proof.py`, `persisted-workflow-upgrade/Program.cs`, `activity-compatibility/Program.cs`, `core/experiments/NativeCompensation.E1/controls.py`) and `tuti` (`packages/testkit/src/dns-fake.ts`). Excluded under "Does not count: tests", but lacked `test` in their filenames.
2. **Single boundary decoders flagged under C20 (3 of 16):** `crewAI` `deploy/validate.py:197`, `crewAI` `bedrock/completion.py:441`, `prefect` `schema_tools/hydration.py:215`.
3. **Name-pattern false triggers on C19 (2 of 16):** `crewAI` `project_utils.py:16` importing outbound HTTP client `crewai_core.plus_api` (tripped by `*_api`), and `prefect` `_manifest.py:18` importing `dbt.cli.main.dbtRunner` (dbt's official programmatic API, tripped by `.cli.`).
4. **Dedicated HTTP adapter on C18 (1 of 16):** `tuti` `packages/jobs/src/site-check.ts:14` (`fetchSiteCheck`).
5. **Client-side `<form>` input on C20 (1 of 16):** `tuti` `apps/web/src/components/docs.tsx:263` (`formData.get("content")`).
