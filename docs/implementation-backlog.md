# GAMST Implementation Issue Backlog

GitHub Issues are disabled in this repository. Until they are enabled, this file is the canonical implementation backlog. Each item is written so it can be copied into a GitHub issue without changing the scope.

## GAMST-001 — Define `WorldState` and evidence contract

**Goal:** Define the minimal common abstraction for continuous observation without claiming identity or certainty that the evidence does not support.

**Deliverables:**
- `WorldState`, `EntityTrack`, `SpatialRelation`, `ObservationEvidence` schemas;
- coordinate frame, unit, uncertainty, quality and provenance fields;
- explicit ambiguity/missingness states;
- contract examples and validation tests.

**Acceptance criteria:** A replayed stream produces versioned state deltas that an agent can inspect with cited evidence, and invalid physical units/coordinate frames are rejected.

**Safety:** No biometric identity, targeting, weapon guidance or intent inference fields.

## GAMST-002 — Implement stream-local tracking and geometry relations

**Goal:** Turn measurements into stable stream-local tracks and deterministic relations.

**Deliverables:**
- track lifecycle and association;
- position/velocity in a documented frame;
- `near`, `inside`, `approaching`, occupancy and change events;
- ambiguity handling and track continuity metrics.

**Acceptance criteria:** Synthetic/replay fixtures verify event timing, relation thresholds and track reset behavior; no track is presented as a verified person identity.

## GAMST-003 — Add versioned task recipes

**Goal:** Make model combinations a measurable, portable recipe rather than an opaque universal VLM.

**Deliverables:**
- YAML/JSON recipe schema;
- plugin, state, quality-gate, privacy, latency-SLO and escalation declarations;
- validator and runtime selection report;
- one `desk-activity-change` example.

**Acceptance criteria:** Invalid recipes fail with actionable errors; a valid recipe reports selected models, expected cost/latency and missing prerequisites.

## GAMST-004 — MCP tools for continuous context retrieval

**Goal:** Let Claude Code and other agents query state changes and supporting evidence without receiving raw video by default.

**Deliverables:**
- `get_current_state`;
- `get_state_deltas`;
- `inspect_evidence_interval`;
- provenance and uncertainty in every response;
- consent/pause/deletion behavior in the MCP path.

**Acceptance criteria:** An agent can answer a fixed question set about a replayed workspace stream with interval citations; raw media is not returned unless an explicit policy allows it.

## GAMST-005 — Claude Code realtime observer dogfood

**Goal:** Prove the first wedge: context persists between coding-agent turns.

**Deliverables:**
- local demo using screen/app events and/or an explicitly consented camera;
- fixed question set: what changed, when, where, and what evidence supports it;
- user correction loop;
- setup and limitations documentation.

**Acceptance criteria:** Demo answers the fixed questions across multiple turns and shows latency, evidence and uncertainty; no claim of general intelligence.

## GAMST-006 — Replay benchmark against screenshot/VLM baseline

**Goal:** Test whether the recipe-based continuous state layer is cheaper and more useful than repeated screenshot/VLM analysis for a defined task.

**Deliverables:**
- consented/synthetic replay dataset and annotation protocol;
- baseline implementation;
- p50/p95 latency, CPU/GPU/RAM/power, precision/recall, retrieval precision, escalation rate and cost/hour;
- reproducible benchmark command.

**Acceptance criteria:** Results include hardware, model versions, dataset split and failure cases. No SOTA claim without held-out evaluation.

## GAMST-007 — MuJoCo benign simulation adapter

**Goal:** Validate state transitions and physical estimators in a controlled, non-weapon simulation.

**Deliverables:**
- adapter for a simple object/region/trajectory scenario;
- known ground-truth state and units;
- replay comparison and estimator error report.

**Acceptance criteria:** State and relation outputs match the declared tolerance on held-out simulation seeds. The adapter must not model missiles, interception, pursuit, targeting or weapon control.

## GAMST-008 — VSS/DeepStream integration boundary study

**Goal:** Determine where GAMST complements rather than competes with NVIDIA VSS/DeepStream.

**Deliverables:**
- adapter boundary and message contract;
- benchmark plan for ingestion/storage/bus handoff;
- explicit non-goals and cost model;
- decision record: integrate, defer or reject.

**Acceptance criteria:** The decision is based on measured interface overhead and user value, not on an unsupported claim that GAMST can replace VSS.

## GAMST-009 — Consent, privacy and threat-model gates

**Goal:** Make local-first observation safe to test and deploy.

**Deliverables:**
- consent UX for every capture mode;
- pause/resume/delete tests;
- retention and raw-media policy;
- access/audit log and threat model;
- high-risk-use review checklist.

**Acceptance criteria:** A deleted observation cannot reappear through late model results; all demos visibly show consent and data policy.

## GAMST-010 — Domain evaluation matrix

**Goal:** Decide which vertical is worth pursuing after the core wedge is measured.

**Candidate domains:** coding/workspace assistance, lab/workplace safety, robotics simulation, travel/embodied assistance, and human-reviewed industrial monitoring.

**Evaluation dimensions:**
- recurring pain and buyer;
- required latency and reliability;
- data/consent feasibility;
- willingness to pay;
- differentiation from VSS/DeepStream and generic VLMs;
- safety and regulatory burden;
- route from wedge to platform.

**Acceptance criteria:** Select one primary wedge and one fallback using a numeric scorecard; explicitly reject weapon guidance, autonomous targeting and person-targeting applications.
