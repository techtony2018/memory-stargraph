---
type: report
title: Memory Stargraph Divergent Product Discovery 2026-11-22
run: runs/memory-stargraph-divergent-product-discovery-20261122t035902-0800-85
goal: goals/memory-stargraph-continuous-learning-local-knowledge-os
status: completed_no_new_todo_urgent_capacity_existing_ownership
product: products/memory-stargraph
started_at: '2026-11-22T03:59:02-08:00'
completed_at: '2026-11-22T04:01:13-08:00'
automation_id: memory-stargraph-divergent-product-discovery
invocation_id: memory-stargraph-divergent-product-discovery-20261122t035902-0800-85
source_commit: a7efa14a2c0e0977c2fe4227707954019e400e42
ui_version: V1.0.231
gbrain_version: V0.46.28.0
created_todo_ids: []
updated_todo_ids: []
learning_slug: null
product_owner_destination_task_id: 019faa62-6058-7643-b9cc-a2627083af07
product_owner_notification_status: acknowledged_by_product_owner
product_owner_notification_pending: false
product_owner_notification_attempted_at: '2026-11-22T04:05:49-08:00'
product_owner_acknowledged_at: '2026-11-22T04:05:59-08:00'
tags:
  - completed
  - discovery
  - memory-stargraph
  - product-strategy
---

# Memory Stargraph Divergent Product Discovery 2026-11-22

## Decision

This bounded .85 Product Strategy review completed with no new SG TODO, no strategy-parent mutation, and five retained or sequenced opportunities. The material change is operational: disk regressed from 94.685% on November 15 to 96.437% on November 22, leaving 8,936,636,416 bytes free. Restore proof is 7,591,940 seconds old. Existing SG-0240 and SG-0234 already own the bounded capacity and restore work, so a duplicate product ticket would add noise rather than ownership.

Ask Yoda's configured Codex runtime changed from unavailable to ready with Codex CLI 0.146.0, improving customer readiness from 5/9 to 6/9. No model-backed request has validated the recovery, and the sampled production history is unchanged, so SG-0238 remains open and owns acceptance. Strategy did not send a prompt.

No product code, deployment, service restart, strategy row, SG TODO, resolver proposal, reranker configuration, browser state, backup/restore operation, production prompt, production/user data, or private target coordinate was mutated.

## Source-Sync Preflight

- `workspace_path`: `/Users/toddy/memory-stargraph`
- `branch`: `main`
- `local_head`: `a7efa14a2c0e0977c2fe4227707954019e400e42`
- `upstream_ref`: `origin/main`
- `upstream_head`: `a7efa14a2c0e0977c2fe4227707954019e400e42`
- `dirty_state`: clean before Strategy artifacts
- `divergent_state`: ahead 0, behind 0
- `deployed_service_version`: V1.0.231; GBrain V0.46.28.0
- `required_script_existence`: role prompt and `scripts/automation/gbrain_worker_api.py` present
- `selected_source_path`: `/Users/toddy/memory-stargraph`
- `selected_source_surface`: current checkout plus dashboard-managed TLS API at `https://127.0.0.1:8788`
- `action_taken`: fetched origin with prune and used the clean/current workspace; no source sync, overwrite, or deployment was required
- Unrelated local deployment artifacts, including `config/tailscale-certs/`, were preserved.

## Evidence Reviewed

- Canonical product, project, [goals/memory-stargraph-continuous-learning-local-knowledge-os](http://127.0.0.1:8788/?slug=goals%2Fmemory-stargraph-continuous-learning-local-knowledge-os), canonical SG backlog, [notes/memory-stargraph-product-strategy-todo-list](http://127.0.0.1:8788/?slug=notes%2Fmemory-stargraph-product-strategy-todo-list), prior Strategy report, current Daily and Weekly SRE, UX, Capture, X Intelligence, Daily Learning, service health, Settings, activation, resolver, Ask Yoda logs/configuration, tags, setup/deployment documentation, and git history.
- Source and product code did not move during the week: clean/current `main == origin/main == a7efa14a`; dashboard-managed V1.0.231 / GBrain V0.46.28.0 remains healthy and loaded.
- Authoritative backlog remains planned=15, implementing=0, failed=2, completed=33. No planned item advanced and no new SG item appeared during the week.
- All fifteen planned children still carry `capture-recovery`; the authoritative `active` lane is empty. This remains SG-0227 lifecycle-convergence evidence and is not authority for manual Strategy tag edits.
- The November 22 SRE Run reports disk 96.437%, 4.437 points beyond the 92% critical threshold, with 8,936,636,416 bytes free. Daily evidence moved 92.998% -> 93.811% -> 91.886% -> 94.669% -> 95.328% -> 96.437% across available November 16-22 samples. Current filesystem evidence rounded to 97% used with approximately 8.68 GiB free.
- Restore proof is 7,591,940 seconds old, 4,913,540 seconds beyond critical. The November 15 Weekly Resilience cycle aborted before mutation because load and disk thresholds were not met. SG-0234 retains rehearsal ownership; no retry is authorized until its capacity gates pass.
- Retrieval remains 10/10 answers, 10/10 recall, and 9/9 expected sources. Backup evidence is current. Queues are empty and CPU normalized load recovered to 0.5165.
- Forced Settings refresh remains weekly outcomes 7/9 degraded and customer readiness 6/9 degraded. Weekly blockers are still incomplete under SG-0246. SRE numeric evidence still says ready because backup freshness is current despite critical disk and restore values; SG-0247 owns the interpretation defect.
- Ask Yoda now reports backend `codex`, model `gpt-5.6-sol`, runtime `codex_cli` ready at version 0.146.0. Customer readiness model configuration is ready. The sampled log remains 29/30 test or synthetic; the only production row is the unchanged October 28 fallback after 7.551 seconds. Persistent Ask Yoda MCP sessions were uninitialized with 0/5 ready at the preflight sample, so model-backed acceptance is not established.
- Activation remains privacy-safe at 1/6. SG-0241 owns the sample details and receipt defect before a credible first-customer completion test.
- Persistent Search is ready/idle. Metrics since the current process epoch were 6,286 calls, 6,150 successes, 136 errors, 120 timeouts, and 111 CLI fallbacks. The latest UX journey added 113/113 successful calls with no errors, timeouts, or fallbacks.
- Exact SG-0240 and natural-language operational-memory probes both returned complete results with the expected top slugs. No distinct search regression was reproduced.
- Resolver health is ready through a read-only local ledger fallback, pending=0, and auto-approval=false. No resolver proposal was reviewed or approved.
- Latest UX evidence reproduced only existing SG-0235, SG-0248, and SG-0250 scopes; SG-0249 passed its current fixture. Desktop/mobile Search, View, navigation, provenance, and overflow checks were otherwise clean.
- Recent Learnings add durable evidence for executable report replication, separate memory/policy/permission/approval receipts, scheduled background work with reviewed outbound queues, stable CLI/API and replayable configuration receipts, and source-to-output lineage. The strongest current product fit is an evidence-lineage experiment under ST-0004/ST-0007, not immediate implementation.
- Setup and deployment documentation still requires dashboard-managed health verification, durable source/target identity, backup and restore evidence, and explicit approval for destructive or privacy-sensitive action.
- No external research or browser run was needed. Current deployed evidence and already-captured primary-source-backed Learnings were sufficient.

## Perspective Review

- First-time customer: the service is healthy and the model runtime now appears ready, but activation is still 1/6 and operational readiness remains misleading while disk and restore are critical. SG-0241 and SG-0247 precede a trustworthy onboarding claim.
- Daily user: Search and navigation are stable, and Ask Yoda has a promising runtime recovery. SG-0238 must produce one designated synthetic model-backed receipt before recurring value is claimed.
- Power user and agent builder: recent Learnings reinforce source-to-output lineage, versioned commands/configuration, policy separation, and replayable receipts. The smallest useful step is a synthetic lineage evaluation, not a connector or action feature.
- Operator: disk headroom is now the immediate constraint. Existing SG-0240 must be sequenced before restore rehearsal, feature expansion, or high-volume experiments; SG-0234 follows after safe headroom exists.
- Product Owner: fifteen planned items remain stationary. The accepted capacity-first intake rule should now be applied: execute existing recovery and truth work before admitting additional scope.

## Discovery Exercises

- Capacity trajectory audit: compared six available Daily SRE samples and found a volatile but worsening path ending at 96.437%, 1.752 points above the prior Strategy sample and 4.551 points worse than the November 19 temporary improvement.
- Readiness parity audit: forced Settings refresh still marks SRE numeric evidence ready while selected disk and restore evidence are critical, reproducing SG-0247.
- Runtime recovery audit: compared November 15 unavailable runtime to current Codex CLI 0.146.0 ready state. Configuration readiness improved, but no model-backed receipt closes SG-0238.
- WIP/backpressure review: authoritative inventory stayed 15 planned/0 implementing/33 completed, confirming no implementation throughput during the week.
- Retrieval and search sanity check: canonical benchmark stayed 10/10, 10/10, 9/9; exact and natural probes returned complete expected results.
- New-user evidence review: activation remains 1/6 and no direct first-time-customer completion session exists.

## Ranked Opportunities

Scores combine user impact, evidence strength, strategic differentiation, effort, risk, reversibility, and measurability on a 100-point scale.

| Rank | Opportunity | Score | Decision |
| ---: | --- | ---: | --- |
| 1 | Execute capacity attribution and restore headroom before expansion | 100 | Urgent sequencing; deduped to SG-0240 and SG-0234 |
| 2 | Make readiness and backlog truth match current evidence | 98 | Deduped to SG-0246 and SG-0247 |
| 3 | Verify the recovered Ask Yoda runtime with one acceptance receipt | 95 | Deduped to SG-0238 |
| 4 | Complete a trustworthy sample-to-live first-value session | 91 | Deduped to ST-0001 and SG-0241 |
| 5 | Validate source-to-output lineage and replayable receipts | 88 | Strategy candidate under ST-0004/ST-0007 |

## Opportunity Proposals

### 1. Capacity Attribution And Restore Headroom

- Target user: operator, Product Owner, and every downstream user.
- Job to be done: prevent storage exhaustion and regain enough reversible headroom to prove recovery safely.
- Evidence: disk is 96.437% with 8.94 GB free; the latest Weekly Resilience run aborted at capacity gates; restore proof is about 87.9 days old.
- Proposed capability or experiment: execute SG-0240's read-only attribution first; produce an approval packet naming only documented reversible candidates, expected reclaimed bytes, evidence retention, and rollback. Run SG-0234's isolated rehearsal only after disk is below the approved gate.
- Expected value: preserves service continuity and makes backup/restore claims credible.
- Success metric: disk below the approved safe threshold, explicit source-backed attribution, no user-data loss, and a current isolated restore checksum/cleanup receipt.
- Smallest validation: SG-0240 read-only attribution and Product Owner review. Strategy grants no deletion or cleanup authority.
- Risks/privacy: deleting user data, hiding evidence, or consuming remaining headroom. Keep the first phase read-only and the restore target disposable.
- Dedupe: SG-0240 and SG-0234 already own the work; no new TODO.

### 2. Truthful Readiness And Backlog Evidence

- Target user: first-time customer, operator, and Product Owner.
- Job to be done: trust one readiness surface without manually reconciling stale inventory and contradictory SRE values.
- Evidence: weekly outcomes remain 7/9 with incomplete blockers; SRE numeric is ready despite critical disk and restore evidence.
- Proposed capability or experiment: complete SG-0246 and SG-0247, then run fixture and deployed parity checks against the authoritative backlog and selected terminal SRE evidence.
- Expected value: prevents false-safe onboarding and mis-sequenced work.
- Success metric: current critical values degrade readiness; blocker IDs and counts match the canonical backlog; malformed/stale evidence fails closed with source and freshness visible.
- Smallest validation: existing focused acceptance contracts.
- Risks/privacy: over-degrading on transient or ambiguous evidence. Prefer structured values and selected terminal sources.
- Dedupe: SG-0246 and SG-0247; no new TODO.

### 3. Verify Recovered Ask Yoda Runtime

- Target user: daily user and power user.
- Job to be done: know that a ready runtime actually produces one bounded evidence-backed answer after managed restart.
- Evidence: Codex CLI 0.146.0 is now reported ready and readiness improved to 6/9, but Ask Yoda MCP was 0/5 ready at the sampled preflight and no new model-backed log exists.
- Proposed capability or experiment: under SG-0238, run its designated synthetic/test prompt after session readiness, verify model-backed non-fallback output, context integrity, latency, safe provenance, and post-restart repeatability.
- Expected value: converts configuration optimism into an acceptance receipt and unlocks later recurring-value experiments.
- Success metric: one designated synthetic answer is model-backed, non-fallback, correctly labeled, context-degraded=false, and reproducible after managed restart.
- Smallest validation: the existing SG-0238 synthetic acceptance path. Strategy did not send a prompt.
- Risks/privacy: accidental production content, model cost, or false closure from config alone. Use public synthetic content and preserve SG ownership.
- Dedupe: SG-0238 directly owns runtime discovery, warning state, and synthetic acceptance.

### 4. Trustworthy Sample-To-Live First Value

- Target user: first-time customer.
- Job to be done: understand one synthetic memory, relationship, provenance trail, and truthful receipt before connecting private data.
- Evidence: activation remains 1/6; SG-0241 owns sample detail/live-lookup and receipt failures.
- Proposed capability or experiment: after SG-0241 acceptance, run one moderated synthetic-only desktop/mobile session and measure completion time, comprehension, and privacy-boundary accuracy.
- Expected value: turns installation readiness into an inspectable first successful outcome.
- Success metric: at least 5/6 steps in under ten minutes, no live/private read, and correct sample-versus-live explanation.
- Smallest validation: one synthetic walkthrough.
- Risks/privacy: demo/live identity mixing. Keep the session local and synthetic.
- Dedupe: ST-0001 and SG-0241.

### 5. Source-To-Output Lineage And Replayable Receipts

- Target user: Product Owner, agent builder, and reviewer of recurring outputs.
- Job to be done: trace consequential claims from source evidence through runs, transformations, review, release state, and correction.
- Evidence: [learnings/gbrain-x-intelligence-20261122-operational-agent-memory-should-preserve-source-to-output-lineage-from-conversations-through-product-and-release-artifacts](http://127.0.0.1:8788/?slug=learnings%2Fgbrain-x-intelligence-20261122-operational-agent-memory-should-preserve-source-to-output-lineage-from-conversations-through-product-and-release-artifacts), [learnings/gbrain-x-intelligence-20261117-agent-generated-reports-need-executable-replication-appendices-pinned-evidence-and-drift-receipts](http://127.0.0.1:8788/?slug=learnings%2Fgbrain-x-intelligence-20261117-agent-generated-reports-need-executable-replication-appendices-pinned-evidence-and-drift-receipts), and the stable CLI/configuration Learning.
- Proposed capability or experiment: create a synthetic week of calls, requests, plans, staging and release events; derive reports with typed source/run/revision/review links and a replay recipe.
- Expected value: makes Memory Stargraph's evidence-first differentiation measurable and correctable.
- Success metric: complete source coverage for consequential claims, zero unauthorized sources, conflict preservation, reproducible outputs, and reviewer-visible correction history.
- Smallest validation: ten public synthetic cases after capacity risk is addressed; no connector or production workflow.
- Risks/privacy: lineage can expose private sources or imply authorization. Keep access scope separate from evidence links and use synthetic fixtures.
- Dedupe: ST-0004/ST-0007 and current Learnings own the strategy direction; current capacity and WIP make implementation promotion premature.

## Duplicates Suppressed And Ideas Deferred

- SG-0240 owns disk attribution/headroom; SG-0234 owns restore proof. The worsening values increase urgency but do not create a second ownership lane.
- SG-0246 and SG-0247 own stale weekly evidence and false-ready SRE interpretation.
- SG-0238 owns Ask Yoda runtime recovery and acceptance. A ready config signal is not completion evidence.
- SG-0241 owns the current sample activation defect.
- SG-0235, SG-0248, and SG-0250 own the latest UX reproductions; SG-0249 passed its current fixture.
- Completed SG-0227 remains the lifecycle convergence reference for residual `capture-recovery` tags. Strategy made no tag edits.
- Persistent Search aggregate failures are mixed worker/test traffic; the latest UX delta was clean. No duplicate telemetry TODO.
- Reranker configuration and configured-target recovery remain explicit-human-approval gated. No configuration or deployment action was inferred.
- No new Learning was created because all current insights already have durable Learning records.

## Productization Insight

Memory Stargraph's near-term product is capacity-aware evidence operations. A knowledge OS cannot credibly promise compounding memory when storage headroom and recovery proof are exhausted. Positive capability changes, such as the Ask Yoda runtime becoming ready, should be treated as hypotheses until a replayable acceptance receipt connects configuration, execution, evidence, and reviewer decision.

## Required Opportunities

- Make it easier for a new customer: complete SG-0241 and SG-0247, then validate one synthetic sample-to-live session without private data.
- Maximize recurring user value: verify SG-0238 with one synthetic model-backed acceptance receipt, then seek explicit privacy approval before measuring production Ask Yoda recurrence.

## Missing Evidence And Boundaries

- No read-only disk attribution identifies safe reclaim candidates or owners.
- No current restore rehearsal can run safely while disk gates fail.
- No new model-backed Ask Yoda log verifies the ready runtime.
- No direct first-time-customer completion session exists.
- No explicit approval exists for cleanup, deletion, restore retry, deployment, reranker change, model purchase, production telemetry, connector access, or cross-user testing.
- Fifteen planned children retain `capture-recovery`; no manual tag repair was authorized.
- Current Daily SRE Product Owner delivery was still pending at Strategy evidence time.

## Product Owner Delivery

- Destination task: `019faa62-6058-7643-b9cc-a2627083af07`.
- Status: `acknowledged_by_product_owner` at `2026-11-22T04:05:59-08:00`.
- Pending: false; direct Product Owner readback accepted `completed_no_new_todo_urgent_capacity_existing_ownership` with no TODO or Learning promotion.
- Readback: keep SG-0240 as the urgent first step for read-only disk attribution; consider SG-0234 only after capacity is safe. Preserve SG-0246/SG-0247, SG-0238, and SG-0241 under their existing ownership. This is prioritization only and grants no cleanup, restore, deployment, dispatch, or other mutation authority.
- Compact payload: Product Strategy 2026-11-22 completed_no_new_todo_urgent_capacity_existing_ownership on clean/current `a7efa14a`, V1.0.231 / GBrain V0.46.28.0. No code, deploy, config, resolver, browser, backup/restore, production, strategy-parent, tag, or TODO mutation. Backlog remains 15 planned/0 implementing/2 failed/33 completed; all 15 planned children retain `capture-recovery` while active tags are clear. Disk worsened to 96.437% with 8,936,636,416 bytes free and restore age reached 7,591,940 seconds; SG-0240 and SG-0234 already own the work. Weekly outcomes remain 7/9 and readiness improved 5/9 -> 6/9 because Codex CLI 0.146.0 now reports ready, but SRE numeric remains falsely ready under SG-0247 and backlog truth remains stale under SG-0246. Ask Yoda has no new model-backed receipt and stays under SG-0238. Retrieval remains 10/10 answers, 10/10 recall, 9/9 sources; activation remains 1/6 under SG-0241. Requested follow-up: acknowledge no-new-TODO, urgently sequence SG-0240 read-only attribution then SG-0234 after safe headroom, preserve SG-0246/0247 truth work, verify SG-0238 through its synthetic acceptance, and authorize no cleanup, restore, dispatch, deployment, reranker, resolver, telemetry, connector, or production mutation from this report.

## Artifacts

- Run: [runs/memory-stargraph-divergent-product-discovery-20261122t035902-0800-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-divergent-product-discovery-20261122t035902-0800-85)
- Report: [reports/memory-stargraph-divergent-product-discovery-20261122t035902-0800-85](http://127.0.0.1:8788/?slug=reports%2Fmemory-stargraph-divergent-product-discovery-20261122t035902-0800-85)
- Learning: none; current insights were deduplicated to existing durable Learnings.

