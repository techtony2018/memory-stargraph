---
type: report
title: Memory Stargraph Divergent Product Discovery 2026-11-15
run: runs/memory-stargraph-divergent-product-discovery-20261115t040344-0800-85
goal: goals/memory-stargraph-continuous-learning-local-knowledge-os
status: completed_no_new_todo_strategy_candidates
product: products/memory-stargraph
started_at: '2026-11-15T04:03:44-08:00'
completed_at: '2026-11-15T04:10:00-08:00'
automation_id: memory-stargraph-divergent-product-discovery
invocation_id: memory-stargraph-divergent-product-discovery-20261115t040344-0800-85
source_commit: a46d463049bcf77b5f0265a9d8810f1d568d7080
ui_version: V1.0.231
gbrain_version: V0.46.28.0
created_todo_ids: []
updated_todo_ids: []
learning_slug: null
product_owner_destination_task_id: 019faa62-6058-7643-b9cc-a2627083af07
product_owner_notification_status: acknowledged_by_product_owner
product_owner_notification_pending: false
product_owner_notification_attempted_at: '2026-11-15T04:12:40-08:00'
product_owner_acknowledged_at: '2026-11-15T04:13:17-08:00'
tags:
  - completed
  - discovery
  - memory-stargraph
  - product-strategy
---

# Memory Stargraph Divergent Product Discovery 2026-11-15

## Decision

This bounded .85 Product Strategy review completed with no new SG TODO, no strategy-parent mutation, and five retained strategy candidates. The current implementation backlog already contains fifteen planned items, no item advanced during the week, and the latest SRE evidence puts disk and restore proof beyond critical thresholds. Adding another implementation ticket would increase work in progress without establishing a distinct unowned product defect.

The week's strongest new product signal is planning backpressure. The durable Learning about human-paced agent factories generalizes directly to Memory Stargraph's own operating model: receiving capacity, reviewer capacity, storage headroom, and recovery readiness must gate intake. This is a strategy and sequencing conclusion, not automatic authority for a new control-plane feature or TODO.

No product code, deployment, service restart, strategy row, resolver proposal, reranker configuration, browser state, backup/restore operation, production prompt, production/user data, or private target coordinate was mutated.

## Source-Sync Preflight

- `workspace_path`: `/Users/toddy/memory-stargraph`
- `branch`: `main`
- `local_head`: `a46d463049bcf77b5f0265a9d8810f1d568d7080`
- `upstream_ref`: `origin/main`
- `upstream_head`: `a46d463049bcf77b5f0265a9d8810f1d568d7080`
- `dirty_state`: clean before Strategy artifacts
- `divergent_state`: ahead 0, behind 0
- `deployed_service_version`: V1.0.231; GBrain V0.46.28.0
- `required_script_existence`: role prompt and `scripts/automation/gbrain_worker_api.py` present
- `selected_source_path`: `/Users/toddy/memory-stargraph`
- `selected_source_surface`: current checkout plus dashboard-managed TLS API at `https://127.0.0.1:8788`
- `action_taken`: fetched origin with prune and used the current clean workspace; no sync, overwrite, or deployment was required
- Unrelated local deployment artifacts, including `config/tailscale-certs/`, were preserved.

## Evidence Reviewed

- Canonical product, project, [goals/memory-stargraph-continuous-learning-local-knowledge-os](http://127.0.0.1:8788/?slug=goals%2Fmemory-stargraph-continuous-learning-local-knowledge-os), canonical SG backlog, [notes/memory-stargraph-product-strategy-todo-list](http://127.0.0.1:8788/?slug=notes%2Fmemory-stargraph-product-strategy-todo-list), prior Strategy report, current UX/SRE/X Runs and reports, recent Learnings, health, Search, Settings, activation, resolver, Ask Yoda logs, tags, setup/deployment documentation, and git history.
- Source and deployed product did not move during the week: clean/current `main == origin/main == a46d4630`; dashboard-managed V1.0.231 / GBrain V0.46.28.0 remains healthy and loaded.
- Authoritative backlog is planned=15, implementing=0, failed=2, completed=33. SG-0248, SG-0249, and SG-0250 were added since the last Strategy review; none of the prior twelve planned items advanced.
- All fifteen planned children are still tagged `capture-recovery`. The authoritative `active` tag lane is empty. This repeats the lifecycle-convergence symptom already recorded under completed SG-0227 and current SG-0246/SG-0247 evidence; Strategy did not mutate tags or create a duplicate.
- The November 15 SRE report records disk at 94.685% with 13,329,784,832 bytes free, 2.685 points beyond its 92% critical threshold. Restore proof is 6,987,406 seconds old, 4,309,006 seconds beyond critical. The emitted disk status remains `ok`; SG-0240 and SG-0234 own the operational evidence paths.
- A forced Settings refresh remains degraded at weekly outcomes 7/9 and customer readiness 5/9. Weekly evidence still omits the current implementation inventory under SG-0246. SRE numeric evidence still says ready/current because backup freshness is current even though selected disk and restore values are critical; SG-0247 owns that interpretation defect.
- Retrieval remains 10/10 answers, 10/10 recall, and 9/9 expected sources. Backup evidence is current. Configured-target attestation remains source-mismatched and grants no deployment authority.
- Activation remains privacy-safe at 1/6. SG-0241 owns the sample detail and receipt defect before a credible new-customer walkthrough.
- Ask Yoda remains backend `codex`, model `gpt-5.6-sol`, runtime unavailable. The sampled log is 29/30 test or synthetic; the only production row is the unchanged October 28 fallback after 7.551 seconds. SG-0238 owns runtime recovery.
- Persistent Search is ready and idle but its write-safety operating contract remains missing. Cumulative metrics are 36,732 calls, 35,889 successes, 843 errors, 738 timeouts, and 499 CLI fallbacks. The latest UX journey was clean, so aggregate automation traffic does not prove a distinct interactive defect.
- Resolver health is ready through the read-only local ledger fallback, pending=0, and auto-approval=false. Detailed authoritative resolver health remains unavailable.
- Latest UX evidence reproduced only existing SG-0235, SG-0248, SG-0249, and SG-0250 scopes; exact and natural Search, navigation, and lifecycle checks were otherwise clean.
- [learnings/gbrain-x-intelligence-20261115-agent-factories-need-human-paced-backpressure-scoped-identities-budgets-and-acceptance-gates](http://127.0.0.1:8788/?slug=learnings%2Fgbrain-x-intelligence-20261115-agent-factories-need-human-paced-backpressure-scoped-identities-budgets-and-acceptance-gates) and [learnings/gbrain-x-intelligence-20261113-parallel-agent-control-planes-need-attention-queues-output-receipts-blockers-and-human-acceptance](http://127.0.0.1:8788/?slug=learnings%2Fgbrain-x-intelligence-20261113-parallel-agent-control-planes-need-attention-queues-output-receipts-blockers-and-human-acceptance) provide durable strategy evidence for WIP limits, queue capacity, ownership, receipts, and human acceptance.
- No external research or browser run was needed. Current deployed evidence and already-captured primary-source-backed Learnings were sufficient.

## Perspective Review

- First-time customer: setup can report healthy while activation remains 1/6 and readiness overstates critical operating evidence. SG-0241 and SG-0247 should precede any low-friction onboarding claim.
- Daily user: deterministic retrieval is strong, but model-backed Ask Yoda remains unavailable. SG-0238 must recover before production usage or value telemetry is justified.
- Power user and agent builder: durable identities, scoped permissions, budget and queue limits, evidence receipts, and one human acceptance state are strategically coherent. They need synthetic contract validation, not immediate feature scope.
- Operator: disk and restore evidence are critical, backlog evidence is stale, readiness is falsely positive, and fifteen planned children retain staging tags. Existing SG-0240, SG-0234, SG-0246, SG-0247, and SG-0227 ownership should be sequenced before expansion.
- Product Owner: intake outpaced completion from twelve to fifteen planned rows this week. Preserve the new ideas as candidates and gate further promotion on recovery capacity, distinct evidence, and implementation throughput.

## Discovery Exercises

- WIP/backpressure review: compared the prior and current authoritative backlog. Planned work increased 12 to 15 while completed stayed 33 and implementing stayed 0.
- Readiness parity audit: forced Settings refresh still reports SRE numeric ready/current while the canonical SRE report says disk and restore are critical, reproducing SG-0247.
- Capacity trajectory review: disk rose from 92.450% on November 8 to 94.685% on November 15, an increase of 2.235 points while already beyond critical.
- Lifecycle convergence audit: all fifteen current planned children retain `capture-recovery`, while `active` is empty. This is repeated evidence for existing lifecycle ownership, not a new TODO.
- New-user evidence review: activation remains 1/6 and no direct customer completion session exists.
- Search signal separation: cumulative worker/test failures increased, while the current bounded UX journey stayed clean; no product defect was inferred from mixed traffic.

## Ranked Opportunities

Scores combine user impact, evidence strength, strategic differentiation, effort, risk, reversibility, and measurability on a 100-point scale.

| Rank | Opportunity | Score | Decision |
| ---: | --- | ---: | --- |
| 1 | Introduce capacity-first WIP and review backpressure into product planning | 98 | Strategy/process candidate; no TODO |
| 2 | Restore truthful readiness and authoritative backlog evidence | 97 | Deduped to SG-0246 and SG-0247 |
| 3 | Recover capacity and restore proof before feature expansion | 96 | Deduped to SG-0240 and SG-0234 |
| 4 | Complete a trustworthy sample-to-live first-value session | 92 | Deduped to ST-0001 and SG-0241 |
| 5 | Recover Ask Yoda, then measure privacy-safe recurring value | 89 | Deduped to SG-0238 and ST-0004/ST-0007 |

## Opportunity Proposals

### 1. Capacity-First WIP And Review Backpressure

- Target user: Product Owner, operator, and agent builder.
- Job to be done: admit work only when implementation, review, storage, and recovery channels can receive it safely.
- Evidence: planned inventory rose 12 to 15 with zero completion movement; disk and restore proof are critical; the new agent-factory Learning independently identifies human and queue capacity as the limiting resource.
- Capability or experiment: for two weekly cycles, use a manual intake gate that reports planned WIP, implementation throughput, review capacity, disk headroom, restore recency, and unresolved P1 ownership before any new promotion.
- Expected value: protects delivery focus and makes automation throughput serve customer value rather than backlog volume.
- Success metric: no unowned promotion, every exception names an owner and reason, critical recovery work receives explicit sequencing, and planned WIP does not rise without completion or a distinct safety defect.
- Smallest validation: a Product Owner operating rule and two read-only weekly receipts; no product feature or production mutation.
- Risks/privacy: an overly rigid gate could suppress urgent customer defects. Allow a documented safety exception with explicit owner, evidence, and displaced work.
- Dedupe: strategy-parent guidance, existing operational TODOs, and the November 15 Learning already own the concepts. Keep as process-level candidate.

### 2. Truthful Readiness And Authoritative Backlog Evidence

- Target user: first-time customer, operator, and Product Owner.
- Job to be done: trust one readiness surface without reconciling contradictory reports manually.
- Evidence: weekly outcomes remain 7/9 from incomplete inventory and SRE numeric remains ready despite critical disk and restore values.
- Capability or experiment: complete SG-0246 and SG-0247, then run fixture and deployed parity checks against the authoritative backlog and selected terminal SRE evidence.
- Expected value: prevents false-safe onboarding and mis-sequenced work.
- Success metric: readiness degrades on current critical disk/restore evidence; weekly counts and blocker IDs match the authoritative backlog; stale staging tags do not masquerade as lifecycle truth.
- Smallest validation: existing focused acceptance contracts; no new TODO.
- Risks/privacy: stale or malformed evidence can over-degrade the product. Keep source/freshness visible and fail closed without exposing paths.
- Dedupe: SG-0246, SG-0247, and completed SG-0227; no duplicate promotion.

### 3. Recover Capacity And Restore Proof Before Expansion

- Target user: operator and Product Owner.
- Job to be done: regain measurable storage headroom and current recovery proof without destructive improvisation.
- Evidence: disk is 94.685% and restore proof is approximately 80.9 days old.
- Capability or experiment: prioritize SG-0240's read-only attribution, approve only a documented reversible cleanup target if justified, and run SG-0234's isolated rehearsal only when capacity and quiet-time gates pass.
- Expected value: restores safe operating margin and credible recoverability.
- Success metric: approved headroom threshold is met, restore checksum and cleanup evidence are current, and no production data is lost.
- Smallest validation: read-only attribution and an approval packet. Strategy grants no deletion or restore authority.
- Risks/privacy: deleting user data or exhausting remaining capacity. Preserve the existing approval and isolation boundaries.
- Dedupe: SG-0240 and SG-0234.

### 4. Trustworthy Sample-To-Live First Value

- Target user: first-time customer.
- Job to be done: understand one synthetic memory, relationship, provenance trail, and truthful receipt before connecting private data.
- Evidence: activation remains 1/6; SG-0241 owns sample View/live-lookup and receipt failures.
- Capability or experiment: after SG-0241, run one moderated synthetic-only desktop/mobile session and measure completion time, comprehension, and privacy-boundary accuracy.
- Expected value: converts installation readiness into an inspectable first successful outcome.
- Success metric: at least 5/6 steps in under ten minutes, no live/private read, and correct sample-versus-live explanation.
- Smallest validation: one synthetic walkthrough after existing acceptance passes.
- Risks/privacy: demo/live identity mixing. Keep the walkthrough local and synthetic.
- Dedupe: ST-0001 and SG-0241.

### 5. Recover Ask Yoda, Then Measure Recurring Value

- Target user: daily user and power user.
- Job to be done: receive useful evidence-backed answers repeatedly with known quality, latency, cost, and privacy scope.
- Evidence: retrieval is strong, but model runtime is unavailable and the only sampled production request fell back; production usage evidence is otherwise absent.
- Capability or experiment: complete SG-0238, run public synthetic perturbation fixtures first, then seek explicit approval for a short privacy-safe production diary with user-owned prompts and aggregate receipts.
- Expected value: distinguishes recurring answer value from infrastructure availability and benchmark success.
- Success metric: model-backed non-fallback answers pass fixed quality and evidence checks; latency/cost are bounded; no prompt content is retained beyond approved scope.
- Smallest validation: public synthetic fixtures only until privacy and telemetry scope are approved.
- Risks/privacy: prompt retention, benchmark overfitting, and model cost. Preserve explicit consent and no routing change without review.
- Dedupe: SG-0238, ST-0004, ST-0007, and existing eval Learnings.

## Duplicates Suppressed And Ideas Deferred

- SG-0234 owns restore rehearsal; SG-0240 owns disk attribution and headroom. No deletion, cleanup, or restore is authorized.
- SG-0238 owns managed Codex runtime recovery. No production Ask Yoda diary or routing experiment is justified while runtime remains unavailable.
- SG-0241 owns the current sample activation defect. No second onboarding TODO was created.
- SG-0246 and SG-0247 own stale backlog evidence and false-ready SRE interpretation.
- Completed SG-0227 is the existing lifecycle convergence reference. The fifteen residual `capture-recovery` tags are recorded for reconciliation, not manual Strategy repair.
- SG-0248, SG-0249, and SG-0250 own the latest UX findings. No duplicates were created from the November 14 journey.
- Persistent Search aggregate errors and timeouts are mixed automation traffic; the current UX journey was clean. Retain segmented telemetry as an experiment until a user-facing reproduction exists.
- Reranker configuration and configured-target recovery remain approval-gated. No configuration or deployment action is inferred.
- No new Learning was created because the capacity/backpressure insight already exists in the November 15 durable Learning.

## Productization Insight

Memory Stargraph's differentiated product is not unlimited agent output; it is governed, inspectable compounding. The system should prove that memory, work, and agent outputs fit within user attention, review capacity, permission scope, budget, storage headroom, and recovery guarantees. When those receiving channels are saturated, slowing intake is a product capability and a trust signal.

## Required Opportunities

- Make it easier for a new customer: complete SG-0241 and SG-0247, then validate one synthetic sample-to-live session before claiming low-friction onboarding.
- Maximize recurring user value: complete SG-0238, validate public synthetic answer quality/cost first, and require explicit privacy approval before any production usage diary.

## Missing Evidence And Boundaries

- No direct first-time-customer completion session exists.
- No new production Ask Yoda use exists; the only sampled production attempt still fell back.
- No explicit approval exists for disk cleanup, restore retry, reranker change, deployment, model purchase, production telemetry, connector access, or cross-user testing.
- Mixed Persistent Search metrics do not identify operation-specific user impact.
- All fifteen planned children retain `capture-recovery`; no manual tag repair was authorized.
- Product Owner accepted the no-new-TODO result and existing-work priority order; no dispatch or operational authority was granted.

## Product Owner Delivery

- Destination task: `019faa62-6058-7643-b9cc-a2627083af07`.
- Status: `acknowledged_by_product_owner` at `2026-11-15T04:13:17-08:00`.
- Pending: false; direct Product Owner readback accepted `completed_no_new_todo_strategy_candidates` with no TODO or Learning promotion.
- Readback: prioritize SG-0240, then SG-0234, then SG-0246 and SG-0247. Preserve each ticket's existing SRE/Developer ownership. Reconcile the fifteen `capture-recovery` residues only through existing SG-0227 lifecycle ownership with canonical verification, not manual tag edits. This prioritization grants no Developer dispatch, cleanup, restore, deployment, resolver, reranker, telemetry, connector, or production-mutation authority.
- Compact payload: Product Strategy 2026-11-15 completed_no_new_todo_strategy_candidates on clean/current `a46d4630`, V1.0.231 / GBrain V0.46.28.0. No code, deploy, config, resolver, browser, backup/restore, production, strategy-parent, or TODO mutation. Authoritative backlog is 15 planned/0 implementing/2 failed/33 completed, up from 12 planned with no completion movement; all 15 planned children retain `capture-recovery` while active tags are clear. Disk is 94.685% and restore age is 6,987,406 seconds, both critical under current SRE evidence. Weekly outcomes remain 7/9 and customer readiness 5/9; SG-0246 owns stale backlog evidence and SG-0247 owns false-ready SRE interpretation. Retrieval remains 10/10 answers, 10/10 recall, 9/9 sources; activation remains 1/6 under SG-0241; Ask Yoda runtime remains unavailable under SG-0238. Top candidate is a two-cycle capacity-first WIP/review gate, followed by existing readiness, recovery, activation, and recurring-value lanes. Requested follow-up: acknowledge the no-new-TODO result, prioritize SG-0240/SG-0234/SG-0246/SG-0247, reconcile lifecycle tags under existing ownership, and approve no deployment, cleanup, restore, reranker, resolver, telemetry, connector, or production mutation from this report.

## Artifacts

- Run: [runs/memory-stargraph-divergent-product-discovery-20261115t040344-0800-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-divergent-product-discovery-20261115t040344-0800-85)
- Report: [reports/memory-stargraph-divergent-product-discovery-20261115t040344-0800-85](http://127.0.0.1:8788/?slug=reports%2Fmemory-stargraph-divergent-product-discovery-20261115t040344-0800-85)
- Learning: none; current insight was deduplicated to existing durable Learnings.

