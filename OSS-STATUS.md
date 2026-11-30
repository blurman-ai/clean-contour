# External OSS contributions

Updated 2026-11-30 (Moscow). This is a handoff ledger, not a substitute for the live GitHub status. Recheck the linked PR before acting.

## Merged

| Contribution | What landed |
| --- | --- |
| [elsa-core #9230](https://github.com/elsa-workflows/elsa-core/pull/9230) | An alteration job whose run throws no longer stays `Running`; a plan with a failed job is no longer stored as `Completed`. Merged 2026-11-14. |
| [btcpayserver #7800](https://github.com/btcpayserver/btcpayserver/pull/7800) | A refused invoice status change is reported instead of showing the new badge. Merged 2026-11-16. |
| [mvidarr #582](https://github.com/prefect421/mvidarr/pull/582) | Patch incorporated in the maintainer's merged #589; original closed. |
| [zot #4574](https://github.com/project-zot/zot/pull/4574) | Superseded by the maintainer's merged #4622; [issue #4573](https://github.com/project-zot/zot/issues/4573) closed. |
| [career-ops #4085](https://github.com/career-ops-hq/career-ops/issues/4085) | Closed after #4235 fixed it. |

Earlier architecture PRs: [Traffic Server #13403](https://github.com/apache/trafficserver/pull/13403) and [Gambit #1](https://github.com/abhi-saurav-saroya/Gambit/pull/1)/[#2](https://github.com/abhi-saurav-saroya/Gambit/pull/2) merged; [gRPC #43010](https://github.com/grpc/grpc/pull/43010) and [Envoy #46370](https://github.com/envoyproxy/envoy/pull/46370) closed without merge (Envoy after a real CI failure and inactivity); [RocksDB #14944](https://github.com/meta/rocksdb/pull/14944) remains open.

## Open

Reviewers are requested in a comment on each PR: the requested-reviewers API answers 404 to a fork author, so the comment is the only path.

| Contribution | Current state | Next step |
| --- | --- | --- |
| [Prefect #23848](https://github.com/PrefectHQ/prefect/pull/23848) | Both Codex findings answered in `90dc05c43`: a destination pool without a queue named `default` gets the source-named queue created instead of failing the node, and the test's `NodeState`/`TransferDAG` import is at module scope. `tests/cli/transfer/` 176 passed. | Wait for review |
| [Prefect #23849](https://github.com/PrefectHQ/prefect/pull/23849) | Codex P1 answered: the bug now has [issue #24132](https://github.com/PrefectHQ/prefect/issues/24132), linked as `Closes #24132`. The stale bot flagged the PR on 2026-11-28; today's comments clear it. | Wait for review; if it goes stale again, comment |
| [crewAI #9440](https://github.com/crewAIInc/crewAI/pull/9440) | Branch updated with `main` (`f12a926`); mixed `BaseExceptionGroup` surfaces as `MCPExecutionError` instead of a timeout. | Wait for first-contributor gate and review |
| [Ombi #5492](https://github.com/Ombi-app/Ombi/pull/5492) | Reset to `Pending` reachable from any stored status; all four checks green; CodeRabbit answered. | Wait for maintainer |
| [Radarr #12088](https://github.com/Radarr/Radarr/pull/12088) | Import failure leaves the download in the client's completed folder instead of `importing`. Two red checks (`Radarr.Radarr`, `Integration Docker alpine`) fail the same way on #12174, and the build log shows the test-results publish step failing to reach the Azure DevOps API. | Wait for maintainer |
| [Radarr #12097](https://github.com/Radarr/Radarr/issues/12097) | Closed by `github-actions[bot]` on 2026-11-14 for a missing template, before `@augustuen`'s request for the log. The full unedited `radarr.trace.2.txt` is in a [public gist](https://gist.github.com/blurman-ai/babaf38c1459394f4ad0d4b287448adc) (11 362 lines, from a throwaway Docker instance: no real library paths, keys or hosts). | Reopen requested in the PR thread |
| [SimplCommerce #1155](https://github.com/simplcommerce/SimplCommerce/pull/1155) | Momo callback no longer marks a cancelled order paid. FOSSA `License Compliance` and `Dependency Quality` are red on the project's `master` ref, not on this diff; the six GitHub checks pass. | Wait for maintainer |
| [eShop #1077](https://github.com/dotnet/eShop/pull/1077), [Hangfire #2599](https://github.com/HangfireIO/Hangfire/pull/2599), [Smartstore #1606](https://github.com/smartstore/Smartstore/pull/1606), [wairz #1](https://github.com/ander1044/wairz/pull/1) | Open, no outstanding human change request found on 2026-11-30. | Wait for maintainers |

## Closed without a merge

| Contribution | Why |
| --- | --- |
| [tuti #530](https://github.com/omnivision-solutions/tuti/pull/530) | Superseded: `apps/web/src/server/media.ts` was removed in `3ba132dd` (#1399) and `finishUpload` moved to `apps/web/src/server/operations/uploads.ts`, which returns the row to `UPLOADING` on a refused enqueue instead of the `FAILED` this PR wrote. The worker race it guarded is covered in `packages/jobs/src/images.ts` upstream. |

Local evidence from the 11 November follow-up is in `/home/localadm/projects/clean-contour-oss-2026-11-11/evidence/2026-11-14/`. The original Claude session is `/home/localadm/.claude/projects/-home-localadm-projects-clean-contour/2cdbf851-d4a7-4558-9fe3-79638b779421.jsonl`.
