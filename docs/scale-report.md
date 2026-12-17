# Scale report

Last updated: 2026-12-17

This report records how the audit, jobs and activity lists, and the dashboard reads, behave at production-size data (P10b). It states where the measurement ran and why, the before and after numbers, which indexes were added and which were rejected, why the lists use a bounded count and an offset window instead of keyset paging, and what the numbers cannot tell you. To re-run the harness see the List-scale harness section of `docs/testing.md` in the interchange repository.

## Venue and method

The measurement runs on a throwaway Postgres 17 container on a GitHub Actions runner (`.github/workflows/scale.yml`). It does not run on a Neon branch. The Neon project is on the free plan, with a branch logical size limit of 1 GiB (1,073,741,824 bytes) and a fixed 0.25 compute units. The target data does not fit: a probe of bytes per row (heap plus indexes) gave 653 B per audit row, 1,044 B per job row and 839 B per activity row, so the three tables alone come to about 3.6 GB (650 MB, 2.09 GB and 840 MB). A Neon branch would have refused the seed, and a smaller seed would not have tested the sizes in question. The harness never connects to a production database and never uses Neon.

| Item | Value |
|---|---|
| Database | `postgres:17.12` pinned by digest, the same image as `compose.yaml`, started with `docker run` on the runner |
| Server settings | `shared_buffers=1GB`, `max_wal_size=4GB`, `synchronous_commit=off`, `fsync=off` (the data is throwaway, so durability is irrelevant) |
| Seed | 1,000,000 audit, 2,000,000 jobs, 1,000,000 activity rows, 10,000 users, 5,000 systems, 100,000 dead-letter rows |
| Row counts | Asserted after the seed and again after the run; all six counts were unchanged after every run |
| Code timed | The real list services (`listAudit`, `listJobs`, `listActivity`, the export reads, the dead-letter, systems and users lists, `dashboardSummary`, `queueStats`), with inputs built through each endpoint's own zod schema so defaults apply |
| Runs per case | 30 timed runs, and 5 for offsets of 100,000 and above (`DEEP_OFFSET_FROM`) |
| Budget | 500 ms p95 per case |
| Passes | Warm (seed, then time every case), then cold (the container is restarted, so Postgres `shared_buffers` is empty but the OS cache is warm; 10 runs per case) |
| Plans | `EXPLAIN (ANALYZE, BUFFERS)` is captured for cases over budget and for every trial index, by replaying the exact SQL the service sent |

The retention job would delete the seeded rows older than 30 days in the middle of a run, because `listActivity` starts it on every call. The seed therefore writes the `retention` setting with `enabled: false` (the kill switch), and the harness re-stamps `retention_last_run` before each timed case. The harness refuses to time anything unless the kill switch is set. A self-test removes both guards and must fail on the row-count check.

Four runs make up the comparison:

| Run | Code | Purpose |
|---|---|---|
| baseline | `a84d039` (the tree before P10b) with only the harness added | The before numbers. The service code is unchanged, so the baseline times the old single-query reads |
| baseline-queue | The same baseline tree | A second baseline run, which gave a second reading of the queue dashboard (see the queue stats section) |
| after | The P10b tip | The after numbers, warm and cold |
| after plus trial | The after tree with candidate indexes created in the throwaway database | Decides which indexes are worth shipping |

The same harness file times both trees. It records which API shape it saw, so the output says whether a number came from the old or the new read.

## Before and after

Warm pass, median / p95 in milliseconds. The after cold column is p95 after a Postgres restart. A case whose offset is beyond the reachable window is refused by the API after the change, so offsets of 100,000 and above have no after number (see [Deep paging](#deep-paging-decision)).

| Case | Baseline warm | After warm | After cold p95 |
|---|---|---|---|
| audit.list default | 58.0 / 65.5 | 5.6 / 7.4 | 6.9 |
| audit.list filter:action | 2.0 / 3.1 | 3.6 / 6.2 | 4.8 |
| audit.list filter:actor | 2.1 / 2.8 | 25.6 / 29.6 | 26.6 |
| audit.list filter:from+to | 2.7 / 5.2 | 5.2 / 7.7 | 6.5 |
| audit.list offset 0 | 55.0 / 63.9 | 4.7 / 7.3 | 5.4 |
| audit.list offset 1000 | 55.5 / 61.8 | 5.4 / 5.7 | 5.7 |
| audit.list offset 10000 | 60.5 / 68.3 | 11.9 / 17.0 | 13.3 |
| audit.export default | 73.3 / 89.1 | 45.2 / 59.3 | 53.1 |
| jobs.list default | 73.8 / 86.0 | 5.4 / 6.3 | 10.9 |
| jobs.list filter:status | 3.8 / 4.2 | 5.8 / 6.5 | 9.5 |
| jobs.list filter:systemCode | 11.9 / 23.9 | 13.8 / 18.4 | 16.1 |
| jobs.list filter:failureCode | 299.8 / 313.5 | 17.1 / 22.3 | 20.1 |
| jobs.list filter:integrationTypeId | 394.2 / 410.1 | 85.0 / 98.6 | 83.7 |
| jobs.list offset 0 | 75.0 / 84.4 | 5.6 / 6.0 | 6.3 |
| jobs.list offset 1000 | 76.4 / 88.7 | 5.5 / 9.7 | 8.2 |
| jobs.list offset 10000 | 81.9 / 91.2 | 6.8 / 12.7 | 7.0 |
| jobs.export default | 109.9 / 136.5 | 33.6 / 38.5 | 35.3 |
| activity.list default | 111.1 / 124.7 | 9.7 / 11.6 | 10.7 |
| activity.list filter:codeClass 5xx | 110.0 / 124.8 | 152.9 / 171.8 | 150.3 |
| activity.list filter:codeClass 2xx | 117.1 / 134.2 | 11.7 / 12.6 | 12.6 |
| activity.list offset 0 | 117.9 / 133.9 | 9.2 / 10.1 | 9.9 |
| activity.list offset 1000 | 116.9 / 127.2 | 9.7 / 15.6 | 10.7 |
| activity.list offset 10000 | 122.5 / 142.6 | 16.0 / 19.7 | 21.2 |
| activity.export default | 147.7 / 162.6 | 46.0 / 51.9 | 70.9 |
| activity.export codeClass 5xx | 168.7 / 181.1 | 254.7 / 401.7 | 236.2 |
| dashboard.queue default | 3860.1 / 3943.3 | 827.5 / 851.8 | 823.3 |
| dashboard.queue systemCode | 13.6 / 14.9 | 19.5 / 21.5 | 21.2 |
| dashboard.summary default | 122.2 / 141.2 | 175.0 / 199.1 | 193.7 |

Most cases are faster by an order of magnitude, because the default pages no longer read wide rows and the exact counts are bounded. Five cases went up, and none is hidden:

- **audit.list filter:actor, 2.8 to 29.6 ms p95.** The actor filter now excludes the typed-actor actions (`auth.login_failed`, `auth.login_throttled`), so filtering on a user does not return failed logins made against that user. That adds a `not in` on `action`. It is far inside the budget.
- **activity.list codeClass 5xx, 125 to 172 ms, and activity.export codeClass 5xx, 181 to 402 ms.** The bounded count now scans up to the cap (50,000 rows) over a sequential scan, where the old count was exact but the page itself was cheap. The response-code index fixes it (trial: 26.7 and 113.9 ms). See the index table below.
- **dashboard.summary, 141 to 199 ms.** Runner variance plus extra count work. Inside the budget.
- **dlq.list default (5.9 to 16.7 ms) and systems.list default (4.7 to 12.5 ms).** A few milliseconds of drift, in the same range as run-to-run variance on a shared runner. Inside the budget.
- **Export filters.** audit.export filter:action went from 24.5 to 54.9 ms and jobs.export filter:status from 85.4 to 106.8 ms p95. Both are inside the budget.

## Index decisions

Migration `0016_aromatic_la_nuit.sql` adds three indexes. The rule (decided before the run) is that an index ships only when the baseline plan shows a sequential scan or a sort over more than 100,000 rows or a p95 over budget, a trial index in the throwaway database brings p95 down by at least half, and the write cost on the table is acceptable. The migration is plain `CREATE INDEX`: it takes a lock that blocks writes to the table for the build, and `CREATE INDEX CONCURRENTLY` cannot run inside the migration transaction. The production database is small (about 11 MB), so the build takes milliseconds and no maintenance window is needed; a larger database would need one and is additive: code that does not know the index still works.

| Index | Definition | p95 before | p95 after / with the index | Write cost |
|---|---|---|---|---|
| `job_failure_code_idx` | `job (failure_code) where failure_code is not null` | 313.5 (jobs.list filter:failureCode) | 22.3 after run, 16.1 in the trial | `failure_code` is written only on failure transitions |
| `job_system_status_idx` | `job (system_code, status) where is_test = false` | 3,943 (dashboard.queue) | 852 after the code rewrite alone, 503 with the index in the 10-run trial (median 338), 345 in the 30-run re-measure with the migration (median 308) | One btree entry per status change |
| `activity_log_response_code_idx` | `activity_log (response_code, created_at desc nulls first)` | 172 (5xx list), 402 (5xx export) | 26.7 and 113.9 in the trial | About 20 bytes per row, one extra entry per request, insert-only table |

**`job_failure_code_idx`.** The baseline plan is a Parallel Seq Scan over 2,000,000 rows (313.5 ms p95). With the partial index the plan is an index scan over the failed rows only. With the same index created on the baseline code in the trial, p95 was 21.3 ms against 313.5 ms. The jobs table is insert-heavy, but this index is touched only when a job fails.

**`job_system_status_idx`.** The status counts in the queue read use an Index Only Scan on this index. dashboard.queue is still the slowest case. In the trial pass its p95 was 503 ms, on the 500 ms budget line (median 338 ms), but that pass times 10 runs, so its p95 is the single slowest run. The P10c scale run (GitHub Actions run 49450967054, the tree with migration `0016_aromatic_la_nuit.sql` applied by the migrator, `VACUUM ANALYZE` after the seed, the same 2,000,000 jobs) re-measured it: warm median 307.6 ms and p95 344.9 ms over 30 runs, cold p95 335.7 ms over 10 runs. That is inside the budget with about 30 percent to spare. The remaining cost is a 118 ms index scan over about 80,000 open jobs using `job_scope_status_idx`. Status updates were already not heap-only (HOT) updates, because `status` is part of other indexes, so the index adds one btree entry per status change and no new class of write. The index also helped jobs.list filter:integrationTypeId (98.6 to 30.4 ms p95), though that case was already inside the budget.

**`activity_log_response_code_idx`.** The index was trialled with `created_at desc` (nulls first, the Postgres default for a descending column) and ships with the same ordering. A review caught that drizzle's default for `.desc()` emits `NULLS LAST`, which does not match the ordering the trial measured; the schema states `nulls first` explicitly and the generated migration carries it.

**Rejected.** The trial also created a small partial index over open jobs (`status in ('PENDING','RETRY','PROCESSING')`). It is not shipped: the default dashboard plan did not use it, and it only helped the `systemCode` filter, which already ran in 6 ms. Two further candidates (`job (system_code, created_at desc, id desc)` and `admin_audit_log (target_table, created_at desc)`) were trialled and are not in the migration.

## Deep paging decision

The rule from the spec: keyset (cursor) paging is chosen only if the offset p95 at 5,000 fails the budget on some list. It did not. The baseline numbers, p95 in milliseconds:

| Offset | audit (1M rows) | jobs (2M rows) | activity (1M rows) |
|---|---|---|---|
| 10,000 | 68 | 91 | 143 |
| 100,000 | 110 | 171 | 193 |
| 500,000 | 328 | 391 | 438 |
| 1,000,000 | 644 | 694 | 819 |

Offsets up to 500,000 are inside the budget, and 10,000 is far inside it. Keyset paging would change the URL contract of every list page and break "jump to page", so it is not used. The decision instead:

- **A reachable window of 50,000 rows** (`LIST_OFFSET_WINDOW_DEFAULT`, `core/pure/list-caps.ts:20`). An offset beyond it is a validation 400 with the message `past the reachable window: narrow the filter or export`. The 100,000-row measurements (110, 171 and 193 ms) are inside the budget, so the window sits well within what the database can serve. In the browser a URL offset past the window falls back to 0, and the pager shows the same hint.
- **A total cap of 50,000** (`TOTAL_CAP_DEFAULT`, `core/pure/list-caps.ts:17`). The count is bounded: it reads at most 50,001 rows (`select count(*) from (select 1 ... limit cap + 1)`), and the response carries `totalCapped`. The UI shows "50,000+" instead of an exact total. The list header, the export header and the dashboard job card all read the same cap, so they agree.

Both constants can be stepped down (the candidates were 5,000, 10,000 and 50,000; the cap is never below the 5,000-row export maximum). The harness is the tool to check a lower value.

## Queue stats rewrite

`queueStats` used one wide aggregate: a per-row join, an incremental sort and eleven filtered aggregates with three hashed subplans over 2,000,000 jobs. A covering index alone only reached 2.5 s, because the index-only scan took 0.4 s and the rest was the join and the aggregates. The rewrite uses three reads instead:

1. Status counts grouped by `(system_code, status)`, over an index.
2. The time-dependent states (queued, due, held, waiting, stuck), counted over only the jobs in `PENDING`, `RETRY` or `PROCESSING`, a small subset.
3. System and integration-type metadata, joined in memory.

The meaning is unchanged: a cell still equals the `jobs.list` total it links to. dashboard.queue went from 3,943 ms to 852 ms p95 warm (823 ms cold) from the code change alone, before any index. The two baseline runs measured 3.9 s and 5.8 s, which is the spread to keep in mind when reading a single run.

## Ids-first jobs read

`listJobs` used to select every column of a wide row, including the payload and result jsonb, with `limit` and `offset`. It now reads the page of ids first (`select id from job where ... order by created_at desc, id desc limit N offset M`), which an index can answer on its own, then reads the list columns for those ids and restores the id order in memory. Activity already selected narrow columns and did not need this. Measured p95, warm:

| Case | Baseline | After |
|---|---|---|
| jobs.list default | 86 ms | 6.3 ms |
| audit.list default | 65 ms | 7.4 ms |
| activity.list default | 125 ms | 11.6 ms |

The ids-first read applies to jobs only. The audit and activity default pages also changed (bounded count, fixed page size), and their numbers are in the table above.

## P10c traffic analytics

The harness gained 12 cases for the P10c reads, timed like every other case (30 warm runs after 3 warm-ups, then the cold pass, 500 ms p95 budget, `EXPLAIN (ANALYZE, BUFFERS)` of every case over budget or flagged with a Seq Scan or a large Sort) against the same 1,000,000 activity rows. Each case calls the real service with an input that went through the endpoint's own schema. Ranges are anchored to the run's "now", which is also the newest seeded row: N day buckets are `from` = start of UTC day D and `to` = D + N days - 1 ms (the newest bucket is today); the hour range is 336 hours ending with the current hour.

The activity seed is skewed for these reads (`scripts/scale/seed.sql`, statements `activity` and `endpoint_rate_limits`):

- One hot system (`sys-00002`, never `sys-00001`, so the P10b filter cases stay comparable) owns 20 percent of the rows, picked by a multiplicative hash. Half of its rows go to the 50 named endpoints `ep1` to `ep50`, half to a tail `ep51` to `ep20000`: 20,000 distinct stored paths of the form `/api/inbound/sys-00002/ep<n>`. Every other system keeps `/api/inbound/orders`, except the quiet system (`sys-00003`), which uses `ep1` to `ep20`.
- `credential_label` is NULL on about 4 percent of rows and on half of the 401 rows; the rest is `primary` 70 percent, `secondary` 20, `ci-bot` 10. The 400 slot was split into 403 (1 percent) and 400 (2 percent), so 4xx totals are unchanged and failed-auth reads see both 401 and 403.
- Named `endpoint_rate_limit` rows: 50 for the hot system, 20 for the quiet one, 3 for every tenth system.

| Case | Shape | Budget |
|---|---|---|
| `analytics.series.day90` | 90 day buckets, all systems, live scope | 500 ms p95 |
| `analytics.series.day30` | 30 day buckets, all systems | 500 ms p95 |
| `analytics.series.hour14.oneSystem` | 336 hour buckets, hot system only | 500 ms p95 |
| `analytics.consumers.90d` | inbound (system, credential label) top 50, 90 days | 500 ms p95 |
| `analytics.consumers.7d` | same, 7 days | 500 ms p95 |
| `analytics.endpoints.90d` | calls grouped by stored endpoint (about 20,000 groups), top 50, 90 days | 500 ms p95 |
| `analytics.endpoints.7d` | same, 7 days | 500 ms p95 |
| `analytics.failedAuth.90d` | inbound 401 and 403 counts plus the newest 50 rows, 90 days | 500 ms p95 |
| `analytics.failedAuth.7d` | same, 7 days | 500 ms p95 |
| `systems.lastCalls.hot` | newest authenticated call of 50 named endpoints, hot system, 30 day window | 500 ms p95 |
| `systems.lastCalls.quiet` | same, 20 named endpoints, quiet system | 500 ms p95 |
| `systems.endpointCounts.500` | endpoint counts of a full page of 500 systems | 500 ms p95 |

Results (one `Scale` run, PostgreSQL 17.12, 1,000,000 audit, 2,000,000 job and 1,000,000 activity rows; row counts unchanged after the run; 81 of 81 cases finished, 0 over budget, 0 errors, the 20 minute deadline not hit):

| Case | Warm median (ms) | Warm p95 (ms) | Cold p95 (ms) |
|---|---|---|---|
| `analytics.series.day90` | 160.2 | 181.8 | 169.9 |
| `analytics.series.day30` | 51.9 | 63.9 | 53.9 |
| `analytics.series.hour14.oneSystem` | 10.8 | 12.9 | 10.8 |
| `analytics.consumers.90d` | 88.3 | 112.7 | 91.5 |
| `analytics.consumers.7d` | 6.0 | 6.9 | 9.2 |
| `analytics.endpoints.90d` | 157.7 | 183.3 | 167.8 |
| `analytics.endpoints.7d` | 5.9 | 6.2 | 6.9 |
| `analytics.failedAuth.90d` | 3.6 | 4.3 | 8.4 |
| `analytics.failedAuth.7d` | 1.4 | 1.5 | 2.4 |
| `systems.lastCalls.hot` | 16.2 | 28.2 | 17.2 |
| `systems.lastCalls.quiet` | 1.3 | 1.7 | 1.4 |
| `systems.endpointCounts.500` | 6.7 | 9.7 | 8.3 |

The slowest read, `analytics.endpoints.90d` (about 20,000 distinct stored paths grouped, then the top 50), peaks at a 183.3 ms p95, 37 percent of the 500 ms budget. No P10c case went over budget and none was flagged for a Seq Scan or a large Sort, so the harness captured no `EXPLAIN` plan for any of them (plans are taken only for those). The decision to add no index in this phase rests on the timings above. If the 90 day endpoint grouping ever approaches the budget, the candidate is a partial index on `activity_log (system_code, lower(endpoint), created_at desc)` for inbound, non-test rows, and its plan must be captured first with the `trial` pass.

## Limits and caveats

- **One runner, shared cores.** Every number comes from a single CI runner with shared CPU and disk. Treat them as indicative. Run-to-run variance of a few milliseconds is normal, and it is the likely cause of the small drifts listed above.
- **Not production latency.** The runner's CPU and disk are not those of a 0.25 compute unit Neon database. The before and after ratios and the plan shapes are the evidence. Absolute numbers are a lower bound on production latency, which adds the network round trip.
- **Cold means cold Postgres, warm OS.** The cold pass restarts the container, so `shared_buffers` is empty, but the operating system cache still holds the data.
- **The cap is a measured choice.** The window and cap come from the baseline run. If the data grows well past these sizes, re-run the harness before raising either constant.
- **Data lifetime.** The seed exists only in the job's container. The last workflow step removes the container and asserts that none is left. Nothing is written to a real database, and the workflow holds no secrets (`permissions: contents: read`, dummy values only).

### Re-running

The harness stays in the repository for manual runs. Start the `Scale` workflow with `workflow_dispatch` (tick `trial` to include the candidate-index pass), or push a branch named `scale/<name>`. A branch name ending in `smoke` runs a small dataset, which is a cheap check that the wiring works. Read your Actions minutes first, because a run takes up to 35 minutes. Details and the local commands are in the List-scale harness section of `docs/testing.md`, and at the top of `scripts/scale/run.ts`.
