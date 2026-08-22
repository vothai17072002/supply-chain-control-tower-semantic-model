# Governed Fabric Data Agent playbook

This playbook consolidates the build and hardening lessons from two Microsoft Fabric Data Agents: one for Forecast Accuracy and one for Inventory Health. It is a reusable architecture and quality framework, not a copy of a production tenant.

> [!NOTE]
> Production identifiers, credentials, report exports, proprietary DAX, live values, and dated numeric oracles are intentionally excluded. Examples are privacy-safe patterns.

## The product being built

A dependable Data Agent is not only an instruction prompt. It is a chain of governed artifacts that must agree:

```mermaid
flowchart LR
    S[Curated source data] --> M[Semantic model]
    M --> P[Prep for AI]
    P --> C[AI Data Schema]
    C --> D[Agent datasource snapshot]
    D --> A[Data Agent instructions]
    A --> R[Published MCP runtime]
    R --> T[Oracle-backed regression]
    M --> X[Activator or workflow layer]
    X --> H[Human action and audit]
```

The semantic model owns business truth. Prep for AI owns semantic routing. The AI Data Schema controls which objects the planner can choose. Data Agent instructions own behavior and answer discipline. The published runtime is the system under test. Operational actions remain outside the read-only Agent.

## Non-negotiable principles

1. Resolve the exact workspace, Agent, semantic model, report, and upstream source before making claims. Similar names are not identity proof.
2. Query-test the semantic model before testing the Agent. An online endpoint does not prove that relationships, measures, Direct Lake access, or source files are healthy.
3. Use one canonical governed measure for each metric. Do not rebuild a named KPI from raw columns when a governed measure exists.
4. Derive supported grain from relationships and query behavior. A visible dimension does not prove that it filters every fact.
5. Keep business time axes separate. Reporting period, snapshot or vintage, forecast horizon, version, technical load time, current snapshot week, and future projection week are different concepts.
6. Preserve `BLANK`, no rows, unsupported scope, permission denial, query error, stale data, and numeric zero as different states.
7. Put fragile deterministic logic in semantic measures, not only in prose.
8. Refresh and reconcile Agent metadata after every relevant semantic-model change.
9. Treat actual run steps and executed query results as evidence. Agent narration and reconstructed pseudo-query text are not evidence.
10. Claim full accuracy only for a named, versioned suite that actually executed. Outside that contract, the safe behavior is clarification, qualification, or fail-closed refusal.

## End-to-end build framework

### 1. Establish authority and identity

Start read-only. Record which actions are authorized separately: inspect, edit the semantic model, edit Prep for AI, refresh metadata, update Agent instructions, publish, share, or trigger a workflow.

Create an internal identity manifest with:

- workspace and item identities;
- Agent draft and published stages;
- semantic-model and upstream lineage;
- report-to-model binding when a dashboard defines the expected business experience;
- published MCP endpoint and advertised tool;
- RLS, OLS, and effective-permission expectations.

Do not publish tenant identifiers in a public repository. The reusable manifest template stores placeholders only.

### 2. Write the business contract first

Define the decision supported, primary personas, supported questions, refusal boundaries, default filters, metric vocabulary, units, signs, time axes, valid periods, supported grains, and action boundary.

Use four working matrices:

| Matrix | What it prevents |
|---|---|
| Canonical metric matrix | invented formulas, aliases, unit and sign errors |
| Time-axis matrix | calendar maximum, snapshot, horizon, and version substitution |
| Relationship support matrix | unsupported product, warehouse, vendor, or customer slices |
| Answer contract | numbers without source, period, filters, grain, or limitations |

If a threshold, target, severity, owner, or causal rule is not governed, record it as an open business decision. Do not convert dashboard colors or explanatory text into an approved alert policy.

### 3. Engineer the semantic foundation

Every supported KPI needs an explicit measure, format, unit, sign convention, validity rule, and known total behavior. Descriptions should cover the useful parts of 5W-1H:

- **What:** definition and formula intent;
- **Why:** business decision supported;
- **Who:** intended consumer or owner;
- **When:** business time axis and validity;
- **Where:** supported dimensions and scope;
- **How:** filter behavior, denominator, sign, unit, and limitations.

Hide or exclude raw technical fields that invite invalid aggregation. Test each exposed metric at detail, total, filtered, blank, future, and unsupported contexts.

Create deterministic aliases for recurring fragile concepts such as:

- latest valid business period;
- one explicitly selected valid period;
- current versus future state;
- immediately prior period;
- eligibility and no-data state;
- governed reconciliation and ranking.

For a stable composite intent that repeatedly loses filters or operands, use one dynamic answer-pack measure. It should return state, axis, resolved period, material filters, units, every requested operand, parent metric, and reconciliation delta. It must remain dynamic after refresh and return an explicit no-data marker rather than copied oracle values.

Answer packs are targeted controls, not a replacement for a well-designed measure library. Simple KPIs and supported breakdowns should continue to use numeric canonical measures.

### 4. Separate the instruction layers

Fabric persists three related but distinct artifacts:

| Artifact | Owns | Must not become |
|---|---|---|
| Semantic-model Prep for AI instructions | metric mappings, business definitions, time axes, dimension routing, relationship limits, safe query patterns | a general chatbot persona prompt |
| Agent datasource snapshot instructions | refreshed copy of semantic guidance available to the Agent source | proof that Prep for AI was saved in the model |
| Data Agent instructions | source authority, read-only policy, ambiguity handling, evidence contract, response format, fail-closed checks | a second copy of the semantic model or long DAX recipes |

Save semantic Prep for AI first. Verify the semantic culture or linguistic `CustomInstructions` artifact. Then refresh Agent metadata and compare datasource `dataSourceInstructions`. Finally save Agent `aiInstructions`, publish, and verify draft and published parity.

A populated datasource snapshot can be stale or manually injected. It is not evidence that the semantic model's own Add AI instructions field is populated.

### 5. Curate the AI Data Schema

Schema selection is planner routing control, not cosmetic cleanup.

Select:

- canonical measures;
- deterministic latest, selected-period, comparison, and answer-pack measures;
- stable dimension keys and labels;
- only the drill fields required for supported use cases.

Deselect when safe:

- duplicated or deprecated measures;
- visual-only arrows, colors, narrative text, and negative display helpers;
- unsafe raw percentage or balance columns;
- unrelated domain objects;
- aliases superseded by deterministic routes.

After refresh, verify exact object name, type, lineage identity, description, and selected state in both draft and intended published definitions. Existence in the semantic model alone is insufficient.

### 6. Publish in a controlled sequence

1. Back up the complete live Agent definition.
2. Save and query-test semantic changes.
3. Save Prep for AI, AI Data Schema, and supported examples.
4. Verify semantic `CustomInstructions`.
5. Refresh the Agent datasource metadata.
6. Reconcile datasource instructions and selected objects with the live model.
7. Save concise Agent instructions.
8. Compare draft with the intended release.
9. Publish.
10. Re-fetch and compare decoded semantic content, not whitespace-sensitive encoded bytes.
11. Test the published MCP runtime in fresh conversations.

If staging or capacity is unhealthy, preserve the last-known-good definition. A full-item definition update is a controlled recovery path only when the change is authorized, every part is preserved, the candidate is validated, the result is re-fetched, and rollback is ready.

## Lessons from Forecast Accuracy

Forecast Accuracy exposed how easily a plausible answer can use the wrong axis or formula.

### Governed semantic contract

- Forecast Accuracy is one minus weighted absolute percentage error; higher is better and a valid result can be negative.
- Process Value Add is naive weighted error minus consensus weighted error. Positive means the consensus forecast outperformed the naive baseline; negative means it underperformed.
- Signed bias is forecast minus actual. Positive and negative signs must not be reversed in narration.
- Forecast horizon, target fiscal period, forecast snapshot, and forecast version are independent filters.
- A single KPI needs exactly one horizon unless the user explicitly requests an independently evaluated multi-horizon comparison.
- Customer quantity analysis can be supported by one fact while customer-level accuracy KPIs remain unsupported by another fact. The relationship graph decides, not the presence of a customer field.

### Defects that shaped the design

| Failure pattern | Why it happened | Durable control |
|---|---|---|
| Latest Forecast Accuracy resolved to a future calendar month with an artificial zero or perfect value | the planner used calendar maximum or a non-valid period | axis-specific latest-valid month number, label, and value measures queried together |
| PVA used an invented lag-specific alias or unreconciled value | similar measure names encouraged planner substitution | one canonical PVA measure plus naive and consensus error operands in the same context |
| Prior-month helper returned the base-period value | current and comparison helpers were not routed explicitly | Prep for AI maps base, prior-month, and prior-quarter measures to distinct intents |
| Customer-level KPI was produced despite an unsupported relationship | dimension visibility was mistaken for filter support | relationship support matrix and fail-closed unsupported-grain response |
| Agent claimed a query or DAX path that did not appear in run steps | narration was treated as evidence | require current executed query evidence and never present pseudo-DAX as executed |

The central lesson is that “latest” must be a governed business state, not `MAX` over a broad calendar. Instructions help the planner choose the route, but the latest-valid rule belongs in the semantic model.

## Lessons from Inventory Health

Inventory Health added point-in-time balances, future projections, default product scope, non-additive metrics, vendor relationship asymmetry, and composite reconciliations.

### Governed semantic contract

- A dashboard-default answer can require an explicit finished-goods filter. The Agent must apply and disclose it unless the user overrides scope.
- Current business week, technical snapshot date, and future projection week are separate axes.
- Latest current actual comes from the current snapshot fact, not the calendar maximum or future fact.
- Inventory commitment reconciles on-hand, in-transit, and on-order value.
- Shortage and surplus remain positive exposure measures and should not be netted unless a governed metric explicitly does so.
- In Control is a governed inventory-health ratio, not a service level.
- Weeks of Supply uses its governed denominator and should not silently include other inventory components.
- Inventory-health PVA is current In Control minus the immediately preceding fiscal week, expressed in percentage points. It is unrelated to forecast PVA.
- Weekly balances and ratios are non-additive over time. Trends evaluate one independent row per week.
- Current vendor analysis can require current-fact vendor fields while a vendor dimension filters only the future fact.

### Defects that shaped the design

| Failure pattern | Why it happened | Durable control |
|---|---|---|
| Current answer silently used a future week | current and future axes shared familiar calendar labels | explicit current/future state measures and no-valid-current-data response |
| Composite totals omitted components or used different periods | the planner issued multiple queries with inconsistent context | one governed answer pack with all operands and reconciliation delta |
| Overall latest alias was grouped by vendor or warehouse | a global alias was reused outside its supported grain | separate slice-aware measures and a prohibition on grouping global aliases |
| Current vendor ranking used the future-only vendor relationship | visible dimension was assumed to filter both facts | current-fact vendor routing and relationship matrix |
| A display-only negative horizon measure became the business exposure | visual presentation helpers looked semantically relevant | deselect or forbid visual-only helpers in AI Data Schema and instructions |
| Arbitrary two-date comparison failed inside the preview runtime | planner/runtime path was unsupported | dedicated supported comparisons; otherwise request one period at a time and fail closed |
| “Critical” or “high risk” labels were invented | dashboard color was mistaken for approved policy | require governed, effective-dated threshold and severity rules |

The central lesson is that answer quality improves most when ambiguity is removed from the semantic and schema layers, not when more prose is added to the Agent prompt.

## Five-layer defect diagnosis

When an answer is wrong, inspect layers in this order:

1. **Oracle:** Did the canonical semantic query return the correct axis, period, grain, filters, value, and unit?
2. **Metadata:** Is the required object present and selected in the Agent snapshot with matching type, lineage, and description?
3. **Planner route:** Did the run steps use the intended measure, grouping, axis, and filters?
4. **Narration:** Did the final answer preserve the executed value, sign, unit, and limitations?
5. **Infrastructure:** Did the request fail before a governed query due to capacity, authentication, permissions, or MCP initialization?

Do not change instructions to compensate for a wrong formula. Do not change DAX to compensate for an unavailable runtime. Infrastructure failure is `NOT EXECUTED` or `NOT VERIFIED`, not a wrong business answer.

## Read-only Agent and action layer

The Data Agent explains governed analytics. Alerts and actions belong in a separate authorized layer:

```text
semantic flags and data-health measures
    -> Fabric Activator or governed scheduler
    -> workflow and Adaptive Card
    -> exception or decision registry
    -> human decision and audit trail
```

Every alert needs a durable identifier, rule code, canonical metric, period and grain, observed value and unit, approved threshold, deterministic severity, owner, SLA, data-health status, lifecycle status, and evidence link. Suppress business alerts when source health is unknown; raise a data incident instead.

The Agent may explain why a governed rule fired. It must not claim to acknowledge, assign, approve, purchase, transfer, expedite, or resolve anything unless an external authorized workflow actually recorded that action.

## Completion standard

Do not call an Agent complete until all applicable gates pass:

- identity and lineage verified;
- source query health verified;
- canonical metrics, units, signs, valid periods, and supported grains reconciled;
- security behavior tested under authorized identities;
- semantic Prep for AI, datasource snapshot, and Agent instructions verified in their separate locations;
- AI Data Schema intentionally curated;
- draft and published definitions match the intended release;
- Agent metadata matches the live semantic model;
- published runtime tested in fresh conversations;
- quantitative answers match governed oracles;
- ambiguous, blank, zero, future, unsupported, malicious, and infrastructure cases fail safely;
- remaining platform and business risks documented.

No prompt can guarantee a correct answer for every arbitrary future question. A defensible release promise is narrower: full pass on a versioned oracle-backed suite, plus clarification or fail-closed behavior outside the supported contract.

