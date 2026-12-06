---
type: report
title: Memory Stargraph Product Strategy 2026-12-06 Report
goal: goals/memory-stargraph-continuous-learning-local-knowledge-os
product: products/memory-stargraph
run: runs/memory-stargraph-divergent-product-discovery-20261206t040126-0800-85
status: completed_no_new_todo_weekly_evidence_freshness_candidate
started_at: '2026-12-06T04:01:26-08:00'
completed_at: '2026-12-06T04:03:25-08:00'
automation_id: memory-stargraph-divergent-product-discovery
invocation_id: memory-stargraph-divergent-product-discovery-20261206t040126-0800-85
worker_task_id: 019fab04-dfca-7f61-b23c-9c7a6d15bee9
source_sync_preflight: passed
source_commit: 547666a20b631b6f429d3207a6d45cd138ce6941
ui_version: V1.0.231
gbrain_version: V0.46.28.0
created_todo_ids: []
updated_todo_ids: []
learning_slug: null
product_owner_destination_task_id: 019faa62-6058-7643-b9cc-a2627083af07
product_owner_notification_status: acknowledged_by_product_owner
product_owner_notification_pending: false
product_owner_notification_attempted_at: '2026-12-06T04:03:25-08:00'
product_owner_acknowledged_at: '2026-12-06T04:03:30-08:00'
tags:
  - completed
  - discovery
  - memory-stargraph
  - product-strategy
---

# December 6 Bounded Product Strategy Review

## Decision

No new SG TODO or Learning. The new finding is that the weekly dashboard counts historical acceptance as current for three task-specific gates. Keep the finding as a strategy candidate and use the prior acceptance records as regression baselines only. Recovery and active-lease reconciliation remain the first dependency. Do not close the incident, replay work, expand product scope or reopen missing tickets based on partial evidence.

Goal: [goals/memory-stargraph-continuous-learning-local-knowledge-os](http://127.0.0.1:8788/?slug=goals%2Fmemory-stargraph-continuous-learning-local-knowledge-os). Product: [products/memory-stargraph](http://127.0.0.1:8788/?slug=products%2Fmemory-stargraph). Run: [runs/memory-stargraph-divergent-product-discovery-20261206t040126-0800-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-divergent-product-discovery-20261206t040126-0800-85).

## Source-Sync Evidence

- workspace_path / selected_source_path: `/Users/toddy/memory-stargraph`.
- branch: main; upstream_ref: origin/main; local_head and upstream_head: `547666a20b631b6f429d3207a6d45cd138ce6941`.
- dirty_state: clean; divergent_state: 0 ahead / 0 behind; required_script_existence: role prompt and HTTP route helper present.
- selected_source_surface: clean checkout plus dashboard-managed .85 TLS API; deployed_service_version: V1.0.231, GBrain V0.46.28.0, healthy/loaded. action_taken: fetched/pruned, no fast-forward or deployment; preserved local deployment artifacts. Most recent Git change is the Nov 29 Strategy artifact commit, not product code.

## Evidence And Exercises

- **Weekly proof audit.** Two forced Settings reads returned pass/current for model-backed Ask Yoda, natural-language Search parity and Capture Link outcomes. The selected raw terminal receipts were:
  - Ask Yoda: [runs/memory-stargraph-wish-sg0167-20260729t074025-0700-936d7df](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-wish-sg0167-20260729t074025-0700-936d7df), completed 2026-07-29T08:28:18-07:00.
  - Search: [runs/memory-stargraph-wish-sg0185-20260801t204507-0700-125d15f](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-wish-sg0185-20260801t204507-0700-125d15f), completed 2026-08-01T21:09:00-07:00.
  - Capture: [runs/memory-stargraph-capture-link-drain-capture-link-drain-20260802t000254-0700-scheduled-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-capture-link-drain-capture-link-drain-20260802t000254-0700-scheduled-85), completed 2026-08-02T00:05:27-07:00.
- **Why it persists.** Read-only inspection of `verified_memory_outcomes`, `outcome_evidence` and `outcome_gate` in `server.py` confirms fixed slugs, text/availability checks and default `freshness=current` without a time-window check for these gates. This distinguishes evidence age from incident-related missing pages; still confirm ownership against SG-0186, SG-0246 and SG-0247 on a reconciled baseline. Reported weekly 6/9 and readiness 4/9 are unchanged, not validated counts of current proof. This is not a proposed score recalculation.
- **Fresh corroboration and counterexamples.** [runs/memory-stargraph-learning-20261206t0101-0800-scheduled](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-learning-20261206t0101-0800-scheduled) is independently readable: 10/10 answers, 10/10 recall, 9/9 expected sources, synthetic, zero degradation. CLI 0.146.0 reports ready but Ask Yoda MCP is 0/5; sample of 30 logs ends at 2026-10-27T20:59:36-07:00, with 29 test entries and one production fallback. No current model-backed acceptance. The latest [runs/memory-stargraph-capture-link-drain-capture-link-drain-20261205t235539-0800-scheduled-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-capture-link-drain-capture-link-drain-20261205t235539-0800-scheduled-85) is terminal_persistence_failed, 613 inspected and no global no-candidate proof. Neither fresh observation invalidates a historical success; neither supports calling it recent.
- **Live user-path audit.** SG-0235 exact Search completed with the expected slug, which failed a direct raw read; SG-0240 exact completed empty and its known child was unreadable. The lineage query was partial_timeout. Post-probe Search worker was not ready; cumulative 10,669 calls, 225 errors, 135 timeouts and 905 CLI fallbacks are process counters, not a current interactive failure rate or a causal measure. No browser exercise or tab action. Activation remained privacy-safe 0/6 with root_index failing despite readable raw index and root-loaded metadata; no end-user walkthrough or consented production test. Resolver read-only fallback: ready, 0 pending, 0 events in 24h, automatic approval false; no new correction surfaced in bounded review.
- **Recovery parity.** Read the product, project, Goal, both TODO collections, prior Strategy artifacts, setup/deployment and SRE contracts. Live root 2 planned / 0 implementing / 2 failed / 32 completed, unchanged, versus 15 / 0 / 2 / 33 before partial recovery. Nov 29 Run/report raw-readable; Nov 22 Run still missing. The repeated 62-tag count (58 Runs, 3 reports, 1 concept) matches the [runs/memory-stargraph-ux-20261205t202956-0800-v231-547666a2](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-ux-20261205t202956-0800-v231-547666a2) deferral, not concurrent workers. Product Owner confirms Dec 6 SRE deferred before probing and X deferred with its verified Nov 22 watermark versus live Nov 11. Preserve the X replay hold.
- **Operator boundary.** Local filesystem 63% rounded with 90,899,736 KiB available versus 58% and 103,032,840 KiB last week; no attribution, no critical threshold crossing inferred. No fresh restore proof; fresh backup fallback is not a rehearsal. Settings source attestation mismatch remains a boundary. Reranker health was partial at preflight, critical/unconfigured on subsequent health and Settings readback; no config action or causal attribution. No new external market evidence needed for this reproducible local finding.
- **Prior knowledge.** [learnings/gbrain-x-intelligence-2026-07-19-degraded-mode-adoption-provenance](http://127.0.0.1:8788/?slug=learnings%2Fgbrain-x-intelligence-2026-07-19-degraded-mode-adoption-provenance) and [learnings/gbrain-x-intelligence-2026-07-18-separate-demo-data-benchmark-provenance](http://127.0.0.1:8788/?slug=learnings%2Fgbrain-x-intelligence-2026-07-18-separate-demo-data-benchmark-provenance) already separate provenance, evidence and safe degraded operation. Retain them without a duplicate Learning. Strategy rows ST-0001/0002/0004/0007/0008 were inputs, not implementation authority.

## Perspectives

- New customer: readable setup data and one real sample journey matter more than a configuration badge.
- Daily user: a find/open path and a sourced answer should be judged by readable evidence, not by an API result or runtime ready signal alone.
- Power user/agent builder: make receipt age, source/service identity and synthetic versus live scope available as separate facts.
- Operator: prove recoverability and the freshness of evidence before expanding workload. Historical active tags do not establish a living lease.
- Product Owner: only count in-window, scope-matched proof as adoption or operating progress; packaging and retention remain untested.

## Ranked Opportunities

Scores out of 100 balance user impact, evidence strength, differentiation, effort, risk, reversibility and measurability. No proposal promoted.

| Score | User and opportunity | Smallest validation, value and pass condition | Boundary and deduplication |
| ---: | --- | --- | --- |
| 97 | Product Owner/operator: separate historical acceptance from current-week outcomes. | Tabletop one historical pass, one matching current pass, one current failed or blocked run and one missing receipt for the three observed gates. Require distinct baseline/current status, evidence age and source identity; only a matching, in-window pass counts. Avoids overstating outcomes. | Strategy-only under ST-0007/ST-0008; compare SG-0186 launch contract and SG-0246/0247 scope after continuity. Do not alter Settings or recalculate live scores. |
| 96 | Operator and reviewer: recover trustworthy source continuity. | Read-only manifest of root/child, Run/report, watermark and lease pairs under the existing incident. Pass when each discrepancy is verified or explicitly explained with ownership; prevents accidental replay. | Existing SRE/lifecycle ownership and SG-0227 precedent. No cleanup, tag edits or restore. |
| 91 | Daily user: **maximize recurring value** with Search-to-source and Ask Yoda acceptance. | After continuity, verify one exact and one natural query through readable sources; under SG-0238, obtain one designated synthetic model-backed, non-fallback receipt. Value is reliable repeated use, not merely a green worker. | ST-0002/0004 and SG-0238; no private prompt, model/reranker change or production telemetry. |
| 88 | First-time customer: **make first use easier** with one sample-only success. | After SG-0241 and continuity, time one synthetic desktop/mobile sample journey; target 5/6 in ten minutes, correct sample/live explanation, zero private lookups. | ST-0001 / SG-0241; no automatic live connection. |
| 86 | Operator: renew capacity and recovery proof. | Resume SG-0240 read-only attribution when eligible and assess SG-0234 restore evidence. Require sourced capacity and independent restore recency, not backup freshness alone. | Existing owners; any rehearsal separately gated and approved with isolated target. |

## Productization And Controls

A local-first knowledge OS needs evidence that explains **what was verified, when, and against which data and service**. Capability acceptance should survive as useful history without silently becoming a live product claim. Deferred: fresh live trust/retention claims, implementation-ready digest ticket, independent Search or capture persistence bug, workload expansion, replay and incident closure. Current root incompleteness and overlapping ownership prevent a clean promotion; shortlist freshness for duplicate-aware follow-up after recovery. No distinct new Learning, code, resolver approval, dispatch, deployment, config, tag/lease changes, restore or production data mutation. Only this new evidence pair was authorized for persistence.

## Product Owner Delivery

Product Owner acknowledged the decision at 2026-12-06T04:03:30-08:00 in turn `01a24b3c-cd1c-7cb1-9ac4-1d17f00ba007`: interpret the three passes as historical, retain the SRE/lifecycle investigation and X replay hold, and defer SG-0186/SG-0246/SG-0247 scope comparison until continuity is verified. No dispatch or operational change authorized. Acknowledgement covers the decision, not artifact readback, which was pending when the message was sent.

### Compact Payload As Sent

Dec 6 Product Strategy terminal decision. Worker 019fab04-dfca-7f61-b23c-9c7a6d15bee9; automation memory-stargraph-divergent-product-discovery; invocation memory-stargraph-divergent-product-discovery-20261206t040126-0800-85; status completed_no_new_todo_weekly_evidence_freshness_candidate. Run [runs/memory-stargraph-divergent-product-discovery-20261206t040126-0800-85](http://127.0.0.1:8788/?slug=runs%2Fmemory-stargraph-divergent-product-discovery-20261206t040126-0800-85); report [reports/memory-stargraph-divergent-product-discovery-20261206t040126-0800-85](http://127.0.0.1:8788/?slug=reports%2Fmemory-stargraph-divergent-product-discovery-20261206t040126-0800-85) (persistence/readback not yet verified at delivery). Promoted/updated SG TODOs, strategy rows and Learnings: none.
Material finding: forced live Settings refresh twice marks Ask Yoda, natural Search and Capture pass/current using fixed July 29/August 1/August 2 acceptance records. Raw terminal dates confirm age and source inspection shows fixed slug selection with no time-window validation for these gates. Historical success is valid regression evidence, not current-week product proof. Fresh synthetic retrieval remains 10/10 answers, 10/10 recall, 9/9 sources. No fresh model-backed Ask Yoda receipt, live Search/raw disagreement persists, latest Capture terminal persistence failed.
Baseline: clean/current 547666a2, .85 V1.0.231/GBrain V0.46.28.0 healthy/loaded; weekly 6/9, readiness 4/9 (reported), root 2 planned/0 implementing/2 failed/32 completed with incomplete history, 62 active-tagged records (not live workers), Nov 11 X watermark vs Nov 22 last verified, SRE/UX deferred, no fresh restore proof. Host disk 63% vs 58% rounded last week, no cause or restore inference. Nov 29 Strategy pair still raw-readable.
Opportunities: weekly proof date/epoch eligibility (97, strategy only), existing incident parity receipt (96), recurring Search/content and synthetic Yoda acceptance (91), sample-only first use (88), existing capacity/restore proof (86). Ask: acknowledge the finding; treat these weekly passes as historical for decisions, compare freshness scope with SG-0186, SG-0246 and SG-0247 after continuity is verified, keep SRE/lifecycle ownership and X replay hold. No dispatch, configuration, tag repair, cleanup, restore, deploy, resolver approval, or production mutation requested or authorized.
