# Trace a correction

This worked example shows how a buyer and supplier trace a reported defect from a single fictional case family to the deliveries, splits, runs and pending jobs that depend on it. It illustrates the workflow described in Chapter 9 (*Returning a correction*) of *The Data Merchants* using invented data only.

- **Status:** worked example for [milestone `v1.2.0`](https://github.com/ipto-ai/.github/milestone/2) (issue [#6](https://github.com/ipto-ai/.github/issues/6))
- **Credit:** MuronaQwQ — contributor
- **Reviewed:** 2026-12-27

## Fictional scenario

An accountant reports a defect in lot `AP-17` (`rev-2`), family `FAM-04`: a credit memo was issued but never applied, so the reference answer wrongly treated the account as settled. Her correction report contains only:

- the affected family identifier (`FAM-04`)
- the disputed rule (`credit_memo_applied`)
- the minimum evidence needed to reproduce the error (no customer record)

In the fictional lineage log below:

- `FAM-04` appears in `delivery:ap-17-rev2-train` (which feeds `split:fin-train-v2`, `run:policy-201` and `job:pending-retrain-301`) and `delivery:ap-17-rev2-eval` (which feeds `run:eval-102`).
- `FAM-07` is an unrelated control family in `delivery:ap-18-rev1-train` (which feeds `split:fin-ctrl-v1` and `run:policy-202`) and must **not** be flagged.

## Correction report and lineage fixture

Save the following JSON as `lineage-example.json` (invented fixture):

```json
{
  "correction": {
    "report_id": "corr-2026-001",
    "lot": "AP-17",
    "revision": "rev-2",
    "family": "FAM-04",
    "disputed_rule": "credit_memo_applied",
    "second_review_required": true
  },
  "artifacts": [
    { "id": "family:FAM-04", "kind": "family", "lot": "AP-17", "revision": "rev-2" },
    { "id": "family:FAM-07", "kind": "family", "lot": "AP-18", "revision": "rev-1" },
    { "id": "delivery:ap-17-rev2-train", "kind": "delivery", "inputs": ["family:FAM-04"] },
    { "id": "delivery:ap-17-rev2-eval", "kind": "delivery", "inputs": ["family:FAM-04"] },
    { "id": "delivery:ap-18-rev1-train", "kind": "delivery", "inputs": ["family:FAM-07"] },
    { "id": "split:fin-train-v2", "kind": "split", "inputs": ["delivery:ap-17-rev2-train"] },
    { "id": "split:fin-ctrl-v1", "kind": "split", "inputs": ["delivery:ap-18-rev1-train"] },
    { "id": "run:policy-201", "kind": "run", "inputs": ["split:fin-train-v2"] },
    { "id": "run:eval-102", "kind": "run", "inputs": ["delivery:ap-17-rev2-eval"] },
    { "id": "run:policy-202", "kind": "run", "inputs": ["split:fin-ctrl-v1"] },
    { "id": "job:pending-retrain-301", "kind": "pending_job", "inputs": ["run:policy-201"] }
  ]
}
```

## Reproducible check

Run this zero-dependency check with Node.js 22+ (tested on Node `v24.21.0`):

```js
// Save as trace-correction.mjs and run: node trace-correction.mjs lineage-example.json
import { readFileSync } from "node:fs";

const fixture = JSON.parse(readFileSync(process.argv[2] ?? "lineage-example.json", "utf8"));
const rootId = `family:${fixture.correction.family}`;

const downstream = new Map();
for (const item of fixture.artifacts) {
  for (const input of item.inputs ?? []) {
    if (!downstream.has(input)) downstream.set(input, []);
    downstream.get(input).push(item.id);
  }
}

const byId = new Map(fixture.artifacts.map((a) => [a.id, a]));
const seen = new Set();
const queue = [rootId];
while (queue.length) {
  const current = queue.shift();
  for (const next of downstream.get(current) ?? []) {
    if (!seen.has(next)) {
      seen.add(next);
      queue.push(next);
    }
  }
}

const affected = [...seen].sort().map((id) => ({ id, kind: byId.get(id).kind }));
const unaffected = fixture.artifacts
  .map((a) => a.id)
  .filter((id) => id !== rootId && !seen.has(id))
  .sort();

console.log(JSON.stringify({
  report_id: fixture.correction.report_id,
  root: rootId,
  affected,
  unaffected,
  actions: {
    pause_pending_jobs: affected.filter((a) => a.kind === "pending_job").map((a) => a.id),
    flag_runs_for_recompute: affected.filter((a) => a.kind === "run").map((a) => a.id),
    second_review_required: fixture.correction.second_review_required,
  },
}, null, 2));
```

## Expected result

Running `node trace-correction.mjs lineage-example.json` prints:

```json
{
  "report_id": "corr-2026-001",
  "root": "family:FAM-04",
  "affected": [
    { "id": "delivery:ap-17-rev2-eval", "kind": "delivery" },
    { "id": "delivery:ap-17-rev2-train", "kind": "delivery" },
    { "id": "job:pending-retrain-301", "kind": "pending_job" },
    { "id": "run:eval-102", "kind": "run" },
    { "id": "run:policy-201", "kind": "run" },
    { "id": "split:fin-train-v2", "kind": "split" }
  ],
  "unaffected": [
    "delivery:ap-18-rev1-train",
    "family:FAM-07",
    "run:policy-202",
    "split:fin-ctrl-v1"
  ],
  "actions": {
    "pause_pending_jobs": ["job:pending-retrain-301"],
    "flag_runs_for_recompute": ["run:eval-102", "run:policy-201"],
    "second_review_required": true
  }
}
```

### Negative control

Checking a family that has no downstream dependencies or pointing `correction.family` at `"FAM-07"` isolates only `delivery:ap-18-rev1-train`, `split:fin-ctrl-v1` and `run:policy-202`, leaving `AP-17` artifacts in `unaffected`. Checking an unknown family (for example `"FAM-99"`) returns `"affected": []`.

## Reporting the correction

A minimal correction notice sent back through the supply network includes:

- `report_id`, `lot`, `revision` and `family` (no personal or customer records)
- the disputed rule and minimal reproduction steps
- the affected deliveries, runs and paused jobs from the trace above
- the requirement that a second independent reviewer verifies the revision before closing the dispute, as described in Chapter 9 of *The Data Merchants*

## Limitation

This trace can only identify deliveries, splits, runs and jobs that were recorded in the lineage log. It cannot find unrecorded local exports, ad-hoc notebook copies, cached prompts or downstream model checkpoints trained outside tracked pipelines. Matching a family or revision ID also does not prove that a second reviewer adjudicated the dispute or that consent, rights and payment terms were satisfied.

## Primary sources

- [The Data Merchants, Chapter 9 (`v2.0.0`, released 2026-12-26; reviewed 2026-12-27)](https://github.com/ipto-ai/the-data-merchants/blob/v2.0.0/chapters/network.tex) — fictional lot `AP-17` revision 2 and the *Returning a correction* workflow
- [Awesome AI Data Provenance (`v1.0.0`, released 2026-12-27; reviewed 2026-12-27)](https://github.com/ipto-ai/awesome-ai-data-provenance/releases/tag/v1.0.0) — overview of dataset documentation, lineage and withdrawal checks
- [W3C PROV Overview](https://www.w3.org/TR/prov-overview/) — data model for entities, activities and agents (linked from Awesome AI Data Provenance)
- [OpenLineage](https://github.com/OpenLineage/OpenLineage) — standard for capturing dataset inputs and job outputs (linked from Awesome AI Data Provenance)
