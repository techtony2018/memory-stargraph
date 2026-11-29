---
type: report
title: Memory Stargraph Product Strategy 2026-11-29 Report
goal: goals/memory-stargraph-continuous-learning-local-knowledge-os
product: products/memory-stargraph
run: runs/memory-stargraph-divergent-product-discovery-20261129t035814-0800-85
status: completed_no_new_todo_partial_recovery_evidence_boundary
started_at: '2026-11-29T03:58:14-08:00'
completed_at: '2026-11-29T04:01:18-08:00'
automation_id: memory-stargraph-divergent-product-discovery
invocation_id: memory-stargraph-divergent-product-discovery-20261129t035814-0800-85
worker_task_id: 019fab04-dfca-7f61-b23c-9c7a6d15bee9
source_sync_preflight: passed
source_commit: dba24d761269a2c585abd83851345c5a52f763f4
ui_version: V1.0.231
gbrain_version: V0.46.28.0
created_todo_ids: []
updated_todo_ids: []
learning_slug: null
product_owner_destination_task_id: 019faa62-6058-7643-b9cc-a2627083af07
product_owner_notification_status: acknowledged_by_product_owner
product_owner_notification_pending: false
product_owner_notification_attempted_at: '2026-11-29T04:01:18-08:00'
product_owner_acknowledged_at: '2026-11-29T04:01:22-08:00'
tags:
  - completed
  - discovery
  - memory-stargraph
  - product-strategy
---

# November 29 Bounded Product Strategy Review

## Decision

**No new SG TODO or Learning.** Healthy process and improved filesystem headroom are real observations, not proof that the restored knowledge base is complete or that workers can safely resume. The priority shifts from last week's urgent disk pressure to verifying evidence continuity under the existing SRE/lifecycle investigation. Retain SG-0240 and SG-0234 ownership and the replay hold. No code, deployment, config, cleanup, restore, lease/tag repair, resolver approval, dispatch, or production/user-data mutation. Only the new Strategy evidence pair is in scope for persistence.

Goal: [goals/memory-stargraph-continuous-learning-local-knowledge-os](http://127.0.0.1:8788/?slug=goals%2Fmemory-stargraph-continuous-learning-local-knowledge-os). Product: [products/memory-stargraph](http://127.0.0.1:8788/?slug=products%2Fmemory-stargraph). Run: [runs/memory-stargraph-divergent-product-discovery-20261129t035814-0800-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-divergent-product-discovery-20261129t035814-0800-85).

## Source-Sync Preflight

- workspace_path / selected_source_path: `/Users/toddy/memory-stargraph`.
- branch `main`; upstream_ref `origin/main`; local_head and upstream_head `dba24d761269a2c585abd83851345c5a52f763f4`.
- dirty_state clean; divergent_state ahead 0 / behind 0 after fetch/prune. Required role prompt and HTTP route helper present.
- selected_source_surface: dashboard-managed .85 TLS API and current checkout; deployed_service_version V1.0.231 / GBrain V0.46.28.0, loaded. action_taken: use current checkout; no fast-forward or deployment. Preserved unrelated files, including local deployment artifacts. No product code change since the prior review.

## Evidence And Read-Only Exercises

- **What changed since Nov 22.** Reviewed the retained Nov 22 Strategy files at `dba24d76`, the canonical product/project/Goal, both TODO collections, the README setup contract and automation source-sync, SRE, delivery and deployment sections. Last week the artifact pair was acknowledged and raw-readable; both now return HTTP 404 at the same slugs. SG-0240 child and the Nov 22 lineage Learning also returned 404. Use the checked-in record as historical provenance, not as a mirror of current GBrain.
- **Backlog and lifecycle.** Canonical root currently exposes 2 planned, 0 implementing, 2 failed and 32 completed rows, versus 15/0/2/33 last week. No completion inference. Of 62 global active-tagged records (58 Runs, 3 reports, 1 concept), known older examples include a terminal UX Run and an old Developer report, per [runs/memory-stargraph-ux-20261128t203347-0800-v231-dba24d76](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-ux-20261128t203347-0800-v231-dba24d76). It matches Nov 28's count, not 62 concurrent workers. The direct staging-tag listing returned one capture-recovery row; do not infer the prior 15 were reconciled. No fresh browser exercise, lease or tabs.
- **Capacity and evidence.** Read-only `df -Pk .` shows 58% used and 103,032,840 KiB free vs last week's 97% rounded (last formal SRE sample 96.437%). These are observations, not attribution, restore verification, or clearance to run the rehearsal. Product Owner readback says Nov 29 SRE Daily deferred before any bridge request at the active-tag gate. The live digest selected older SRE evidence; daily and weekly current flags are both zero. Current backup-latest fallback (~3,532 seconds old) does not substitute for restore proof. No evidence that the last 7,591,940-second restore age was remediated.
- **Settings parity.** Forced Settings refresh: weekly passes 6/9 vs 7/9 last week; customer ready checks 4/9 vs 6/9. SRE numeric now stale, not the same false-ready reproduction as last week. Backlog gate degraded; configured-target attestation source-mismatched, not deployment authority; reranker critical and human-gated. Preserve SG-0246/0247 for their existing contracts without treating partial-state counts as canonical progress.
- **Recurring workflow parity.** Nov 29 [runs/memory-stargraph-learning-20261129t0105-0800-scheduled](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-learning-20261129t0105-0800-scheduled) was readable and independently records synthetic retrieval 10/10 answers, 10/10 recall, 9/9 sources, zero fallback/degradation/mutation. The live exact Search control SG-0235 returned its expected slug, but direct raw lookup returned unknown entity. SG-0240 and SG-0250 completed with zero hits; a natural-language lineage probe returned partial_timeout with no results. Shared evidence loss takes precedence over standalone search diagnosis. Persistent Search was ready/idle; preflight counters 4,220 calls, 4,141 successes, 79 errors, 54 timeouts and 812 CLI fallbacks are mixed process counters, not a browser failure rate or week-over-week delta.
- **First-use and model boundaries.** Activation API is privacy-safe but dropped 1/6 to 0/6, citing root_index despite readable raw index and root-loaded health metadata. That disagreement is a test candidate after recovery, not proof of a new onboarding defect. Codex CLI 0.146.0 still ready; Ask Yoda MCP 0/5, zero calls at sample. Log sample ended Oct 27 Pacific, 29 test and one production fallback, no fresh model-backed receipt; no prompt sent. Resolver summary ready via read-only local fallback, pending=0, events_24h=0, auto_approval=false. No new resolver/user correction surfaced in bounded readback.
- **Worker and Learning continuity.** Nov 29 [runs/memory-stargraph-capture-link-drain-capture-link-drain-20261129t000155-0800-scheduled-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-capture-link-drain-capture-link-drain-20261129t000155-0800-scheduled-85) says terminal_persistence_failed; 613 inspected, 500-person cap, no eligible candidate within inspected scope only. Product Owner confirmed X deferred, existing replay hold, and collection watermark at Nov 11 behind the last previously verified Nov 22 checkpoint. The historical [learnings/gbrain-x-intelligence-20261122-operational-agent-memory-should-preserve-source-to-output-lineage-from-conversations-through-product-and-release-artifacts](http://127.0.0.1:8788/?slug=learnings%2Fgbrain-x-intelligence-20261122-operational-agent-memory-should-preserve-source-to-output-lineage-from-conversations-through-product-and-release-artifacts) is linked for provenance but is not live-readable today. No replay, data reload or fresh external research was needed for this incident-bounded decision.

## Perspectives

- First-time customer: a healthy installation is not a successful sample journey; the root check contradiction makes truthful first-value receipts more important.
- Daily user: exact Search can return a destination whose content is absent. Measure complete user journeys, not only Search latency or synthetic recall.
- Agent builder: separate runtime, tool readiness, source freshness and durable evidence. A consolidated success flag would hide the current failure.
- Operator: improved disk is useful but not recovery proof; prioritize read-only inventory and review missing evidence before any correction.
- Product Owner: do not count missing rows as delivery, or re-admit old work as new. For a local-first knowledge product, demonstrable evidence continuity reduces support burden more credibly than a packaging or pricing change; neither market claim was tested.

## Ranked Opportunities

Scores out of 100 weigh user impact, evidence strength, differentiation, effort, risk, reversibility and measurability. All proposals are for review only.

| Score | Opportunity and user | Smallest next test, value and gate | Boundaries and deduplication |
| ---: | --- | --- | --- |
| 99 | Prove evidence continuity for operators and the Product Owner. | Read-only compare a fixed manifest of root/child, Run/report, X watermark and active-lease pairs to retained receipts. Each item must be readable and consistent or explicitly explained and assigned an owner. Prevents false closure and duplicate work. | Existing SRE/lifecycle investigation and prior SG-0227 reference; historical tags are not live leases. No restoration or tag changes from discrepancies. |
| 96 | Verify actual recovery headroom for operators. | Under SG-0240/0234, start with current read-only disk attribution and authoritative SRE/restore recency. Success is a sourced headroom receipt and a current, separately approved isolated restore checksum/cleanup receipt; backup freshness alone fails. | Renew quiet-time, load, storage and approval gates before any rehearsal. No deletion, restore, or incident workaround. |
| 91 | **Maximize recurring value:** verify evidence-backed retrieval and Ask Yoda for daily users. | Once continuity is verified, trace one known exact and one natural Search result through readable source content; then use SG-0238's designated synthetic model acceptance. Require both Search/raw parity and an independent non-fallback answer receipt with intact context. | SG-0238 plus existing evidence-retrieval direction ST-0002/ST-0004; don't mistake synthetic benchmark success for production, don't use private prompts or change routing. |
| 88 | **Make first use easier:** give a new customer one sample-only success. | After continuity and SG-0241 acceptance, time one desktop/mobile synthetic walkthrough. Require at least 5/6 completed in ten minutes, correct sample/live explanation, and zero private lookups. | ST-0001/SG-0241; no live-data connection or false readiness receipts. |
| 84 | Test a recovery-evidence lineage receipt for an agent builder or reviewer. | Tabletop three synthetic cases: missing Run, regressed watermark and historical active lease. Require explicit missing/stale state, retained original identity and blocked replay in all three. Value: make evidence confidence inspectable independently of process health. | Existing lineage Learning, ST-0004/ST-0007/ST-0008 and prior Strategy candidate; no new data, connector, replay, or implementation. |

## Productization And Missing Evidence

The product should distinguish **service available** from **source history verified**. A narrower workflow with complete evidence is stronger than a green badge over missing inputs. Rejected: new Search, backlog, X recovery, and lifecycle tickets from this sample; rehydrate/replay to fill gaps; declare activation or Ask Yoda complete; restart scale experiments. Existing owners, missing continuity proof and no mutation approval govern those decisions. No direct customer completion or fresh UX coverage is available. No new Learning: the existing lineage and replay/receipt concepts cover the hypothesis; this run is evidence, not a generalization. Ask the existing incident owner for the read-only parity receipt before expanding or closing recovery.

## Product Owner Delivery

Acknowledged the decision in Product Owner turn `01a2272e-5a6d-7f63-8606-585157438a0c` at 2026-11-29T04:01:22-08:00. Delivery is not pending. At acknowledgement time the artifacts had not yet been persisted, so the acknowledgement applies to the decision, not artifact verification. Product Owner preserved the existing SRE/lifecycle investigation and X replay hold; required read-only root/child, Run/report, watermark and lease parity evidence before expansion or closure; authorized no cleanup, tag edits, replay or Developer dispatch.

### Compact Payload As Sent

Worker 019fab04-dfca-7f61-b23c-9c7a6d15bee9; automation memory-stargraph-divergent-product-discovery; invocation memory-stargraph-divergent-product-discovery-20261129t035814-0800-85; result completed_no_new_todo_partial_recovery_evidence_boundary. Run [runs/memory-stargraph-divergent-product-discovery-20261129t035814-0800-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-divergent-product-discovery-20261129t035814-0800-85); report [reports/memory-stargraph-divergent-product-discovery-20261129t035814-0800-85](http://127.0.0.1:8788/?slug=reports%2Fmemory-stargraph-divergent-product-discovery-20261129t035814-0800-85) (current artifacts queued for persistence; not yet readback-verified). Promoted/updated TODOs and Learnings: none.
Evidence: clean main/origin at dba24d76, .85 V1.0.231/GBrain V0.46.28.0 loaded. Local filesystem now 58% vs last week's 97% rounded, but no current SRE/restore proof; Nov 29 SRE deferred. Weekly 6/9 vs 7/9; readiness 4/9 vs 6/9. Live root 2 planned/0 implementing/2 failed/32 completed vs historical 15/0/2/33; prior Strategy Run/report and SG-0240 child raw 404. This is a partial-recovery coverage boundary, not backlog completion. 62 global active-tagged pages, not 62 workers. SG-0235 exact Search returns its slug but raw View fetch 404; SG-0240/0250 absent from exact results and lineage Search partial. Daily Learning synthetic retrieval 10/10 answers, 10/10 recall, 9/9 expected sources does not establish restored live coverage. Activation 0/6; Ask Yoda CLI ready but MCP 0/5, no fresh model-backed receipt.
Proposals (no promotion): read-only incident continuity proof (99), refresh capacity/restore proof under SG-0240/0234 once quiescent (96), paired Search/View and Yoda acceptance under existing ownership (91), sample-only first value after recovery (88), synthetic evidence-loss lineage tabletop (84). Please acknowledge the decision, keep the existing SRE/lifecycle investigation and replay hold, and require a read-only root/child, Run/report, watermark and lease parity receipt before expansion or closure. No cleanup, restore, replay, tag edits, Developer dispatch, deployment, config, resolver or production-data change authorized.
