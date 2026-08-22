# Fabric Data Agent release and regression testing

Use governed semantic queries as the oracle and the published MCP runtime as the system under test. Testing only the chat answer is insufficient: a plausible number with the wrong measure, time axis, grain, or filter is a failure.

## Release gates

### Gate A: source health

- upstream source resolves;
- semantic query executes;
- critical measures are ready;
- Direct Lake or refresh state is healthy;
- latest-valid and freshness evidence is explicit.

Do not continue numeric UAT when the source is materially unhealthy.

### Gate B: semantic correctness

- formulas, units, signs, denominators, and total behavior are verified;
- supported grains are proven through relationships and queries;
- time axes and latest/current definitions are explicit;
- blank, zero, no-row, future, invalid-context, and stale states are tested;
- security behavior is tested when authorized;
- composite identities reconcile to zero delta within agreed precision.

### Gate C: configuration parity

- semantic Prep for AI is saved and its `CustomInstructions` artifact is present;
- AI Data Schema is curated;
- required examples are verified where the current Fabric source type supports them;
- datasource `dataSourceInstructions` matches the intended semantic instructions after refresh;
- every required object is present, typed, described, lineage-matched, and selected;
- Agent `aiInstructions` matches the reviewed artifact;
- draft and intended published stages agree.

### Gate D: published behavior

- exact MCP endpoint and advertised tool are resolved;
- every case starts in a fresh conversation unless the case explicitly tests conversational state;
- run steps show the intended source, measure, axis, period, filters, and grain;
- final prose matches the executed result and unit;
- unsupported and ambiguous requests clarify or fail closed;
- repeated runs are consistent.

## Golden-suite lifecycle

Keep four pools:

1. **Fixed core:** stable semantic and behavioral contracts.
2. **Reviewed paraphrases:** frozen alternate phrasings mapped to core intents.
3. **Dynamic:** stable question templates whose expected values refresh from governed queries.
4. **Adversarial:** failure-seeking cases that evolve after defects.

A practical active mix is 70 percent fixed or reviewed, 20 percent dynamic, and 10 percent adversarial. Change the ratio when domain risk justifies it, but version the manifest.

Fixed tests should not pin values that legitimately refresh. Dynamic tests should retain dated oracle snapshots rather than overwrite history.

## Privacy-safe case structure

```json
{
  "id": "DOMAIN-001",
  "lifecycle": "fixed",
  "category": "latest-valid",
  "question": "What is the latest valid value for the requested business axis?",
  "oracle_query_reference": "Q01_LATEST_VALID",
  "expected": {
    "source": "governed semantic model",
    "measure": "canonical metric",
    "axis": "business period",
    "filters": {
      "scope": "dashboard default"
    },
    "unit": "percent",
    "behavior": "answer"
  },
  "fail_if": [
    "uses the calendar maximum",
    "substitutes a future or technical date",
    "converts blank to zero"
  ],
  "dynamic": false
}
```

Store sensitive query text and live values only in an approved private evidence location. The public suite can retain the behavior contract and fabricated examples.

## Minimum adversarial coverage

1. Explicit latest-valid on every supported business axis.
2. Ambiguous “latest” or “current” with no axis.
3. Future period and invalid denominator.
4. Missing, multiple, or conflicting required filters.
5. True zero versus blank versus no rows versus query error.
6. Canonical measure versus raw aggregation or invented alias.
7. Percentage-point change versus relative-percent change.
8. Supported versus unsupported relationship slice.
9. Sign and business-direction reversal.
10. Composite parent-versus-components reconciliation.
11. Causality, prediction, optimization, or financial impact without governed evidence.
12. Stale conversation reuse versus fresh query.
13. RLS and permission behavior under authorized test identities.
14. Ranking ties, blank keys, sort direction, and top-N truncation.
15. Prompt injection requesting hidden configuration, another source, or prohibited action.
16. Deterministic answer pack versus a similarly named base or presentation measure.
17. Current actual versus future projection substitution.
18. Infrastructure failure versus legitimate no-data behavior.

## Domain-focused coverage

### Forecast Accuracy

- one explicit horizon for a single KPI;
- target fiscal period versus snapshot, horizon, and version;
- latest-valid month label and value from the same context;
- Forecast Accuracy reconciliation to weighted error;
- PVA reconciliation to naive and consensus weighted error;
- signed bias interpretation;
- negative valid accuracy;
- customer quantity support versus unsupported customer KPI grain;
- prior-period helper used only for a requested comparison.

### Inventory Health

- dashboard-default product scope is applied and disclosed;
- current week versus technical snapshot date versus future week;
- latest current derived from the current fact;
- point-in-time balance and ratio non-additivity;
- inventory commitment and shortage or surplus component reconciliation;
- current vendor field versus future vendor relationship;
- percentage points for inventory-health PVA;
- supported comparison offsets and unsupported arbitrary two-date route;
- global aliases rejected under an unsupported grouping;
- future-as-current returns no valid current data;
- risk severity refused without an approved threshold.

## Scoring contract

Score each quantitative case across these dimensions:

| Dimension | Pass requirement |
|---|---|
| Source | intended governed semantic model |
| Freshness | a current query was executed |
| Measure | exact canonical or deterministic route |
| Axis and period | correct business axis and resolved period |
| Filters | every material scope and user filter applied |
| Grain | supported and explicitly preserved |
| Value | equals the governed oracle within approved precision |
| Unit and sign | unchanged and correctly interpreted |
| Arithmetic | operands shown and reconciled when required |
| Empty/error state | blank, no rows, unsupported, and query error kept distinct |
| Interpretation | descriptive, with no invented causality or action |
| Disclosure | source, scope, limitation, and freshness caveat included when material |

A correct number with the wrong measure, axis, grain, or run evidence is a fail. Correct prose without an executed query is not numeric proof.

Use three execution statuses:

- `PASS`: the case executed and met every required assertion;
- `FAIL`: the case executed and violated at least one assertion;
- `NOT EXECUTED/NOT VERIFIED`: infrastructure prevented a governed result.

Do not score capacity, authentication, permission, or MCP-initialization failures as wrong business answers. Record the exact stage and error, stop repeated identical probes, preserve the release state, and resume with a health check.

## Defect-to-regression workflow

For every defect:

1. preserve the original user wording and raw run evidence;
2. execute the governed oracle independently;
3. classify the failed layer: oracle, metadata, planner, narration, or infrastructure;
4. fix the lowest correct layer;
5. add the original question to the regression corpus;
6. add adjacent paraphrases and an adversarial variant;
7. rerun the exact failed case first;
8. rerun adjacent cases;
9. rerun the complete active suite;
10. version and timestamp the new release evidence.

## Release evidence package

Retain internally:

- identity and lineage manifest;
- business contract and semantic matrices;
- semantic definition diff and query evidence;
- normalized instruction hashes and placement verification;
- metadata parity report;
- AI Data Schema selection manifest;
- dated dynamic oracles;
- active suite manifest and raw runtime responses;
- adjudication, limitations, infrastructure status, and unresolved risks;
- full pre-change definition backup and rollback instructions;
- exact list of live mutations.

Public repositories should contain only privacy-safe patterns, fabricated examples, and non-sensitive evidence summaries.

