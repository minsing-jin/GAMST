# GAMST Product Thesis: Continual, Local-First Context for Agents

**Status:** proposal  
**Scope:** GAMST / HumanSense  
**Related:** `docs/contract.md`, `docs/tracking.md`, `docs/evaluation.md`, `docs/predictions.md`

## 1. Decision

GAMST is **not** a general video-search/RAG product and should not try to replace NVIDIA VSS / DeepStream as a fleet-scale video platform.

GAMST is a local-first runtime that turns a continuous multimodal stream into a compact, evidence-backed **world state** that an agent can query and act on. Its initial wedge is an agent that can continuously observe a consenting user's work or physical workspace and give a coding/assistant agent stable, real-time context without placing raw video into the LLM context window.

> **Lightweight perception + deterministic geometry/physics + temporal state; LLM via MCP only reads the resulting evidence.**

This preserves context across time, reduces expensive VLM calls, and makes every answer inspectable.

## 2. Explicit problem

### User pain

A camera/audio stream contains relevant changes every second, while a coding or assistant agent receives isolated screenshots, clipped prompts, or a lossy textual summary. That causes:

- context loss between agent turns;
- repeated manual explanation of what changed or what the user is doing;
- expensive/slow VLM re-analysis of mostly unchanged frames;
- answers with no stable temporal or spatial evidence.

### Job to be done

> Given an opt-in continuous stream, provide an agent with the smallest reliable state needed to answer **what changed, where, when, and with what evidence** within an interactive latency budget.

The first product question is not “what vision model is best?” It is:

> Can an agent recover a relevant observation from the last N minutes faster, cheaper, and with better evidence than repeatedly sending screenshots/video to a VLM?

## 3. Product boundary

| In scope | Out of scope |
| --- | --- |
| consented local workspace / camera / microphone context | identifying, locating, or targeting people for harm |
| object/region tracking within a stream | weapons guidance, interception, autonomous targeting, or defence-offence systems |
| motion, occupancy, gesture, audio-activity and spatial relations | biometric identification, emotion/deception/intent claims without validated evidence |
| interactive evidence retrieval for Claude Code and other MCP agents | a VSS/DeepStream replacement for fleet video storage, ingestion, or GPU operations |
| simulation for benign safety, UI, robotics research and feasibility testing | models, recipes, or benchmarks that enable weapon control or evasion |

For defence-adjacent and other high-risk applications, GAMST may support non-actionable, human-reviewed monitoring only after legal, privacy, data governance, and deployment review. The repository must not claim suitability for autonomous targeting.

## 4. Differentiation: complement VSS, do not out-platform it

NVIDIA VSS/DeepStream already optimize multi-camera ingestion, GPU inference, storage and message buses. Competing at that horizontal infrastructure layer is the wrong battle.

GAMST's differentiated layer is:

1. **Personal/agent temporal context:** subject-scoped state, memory, retention and evidence.
2. **Model-agnostic recipes:** small model + tracker + deterministic estimator + quality rules, selected per task and hardware.
3. **MCP-native interaction:** a coding/assistant agent asks for state and interval evidence rather than receiving raw streams.
4. **Local-first control:** consent, pause, deletion, provenance and raw-data minimization are primitives.
5. **Feedback loop:** agents attach observed outcomes to a recipe, enabling evaluation and calibration rather than unaudited “smart camera” claims.

A future VSS/DeepStream connector can be an ingestion adapter, not a replacement.

## 5. Architecture

```mermaid
flowchart LR
  I[Video / audio / app events] --> P[Small perception plugins]
  P --> T[Stream-local tracking]
  T --> G[Geometry & physics estimators]
  G --> E[Evidence-backed signals]
  E --> W[Temporal world state]
  W --> R[Task recipe & quality gates]
  R --> M[MCP: state, changes, interval evidence]
  M --> A[Claude Code / agent]
  A --> F[Observed-outcome feedback]
  F --> R
```

### 5.1 Perception layer

Use the cheapest adequate model for each measurement: detector, segmentation, pose/face landmarks where consented, VAD/ASR, UI OCR, or application telemetry. The plugin returns measurements, confidence/quality, model provenance and evidence references.

### 5.2 World state (the common abstraction)

Track entities only at the scope justified by evidence, e.g. `track:camera-1:42`, not a verified identity. The state should encode:

- entity/track lifecycle and ambiguity;
- position, velocity and region membership in a defined coordinate frame;
- spatial relations (`near`, `inside`, `approaching`) with thresholds;
- events and interval summaries;
- observation quality, missingness and provenance.

Physical quantities are calculated deterministically from calibrated measurements. Units, coordinate frame, calibration source and uncertainty are mandatory; an LLM never invents them.

### 5.3 Agent layer

The LLM is not the vision runtime. Via MCP it can:

- retrieve current state or state changes;
- inspect the supporting interval before asserting a conclusion;
- request a targeted semantic analysis only when deterministic state is insufficient;
- record feedback/outcome against a versioned recipe.

## 6. Task recipes

A recipe is a versioned declaration of the least-cost pipeline for a task:

```yaml
name: desk-activity-change
inputs: [camera, app_events]
plugins: [person_detector, object_tracker, ui_activity]
state: [track_lifecycle, region_occupancy, activity_change]
quality_gates: [camera_calibration, minimum_track_length]
latency_slo_ms: 150
privacy: local_only
semantic_escalation: on_ambiguity
outcomes: [retrieval_precision, event_latency, operator_correction]
```

Recipes—not a universal VLM—are the product abstraction. They make model combinations measurable and portable across application domains.

## 7. Candidate wedges and sequencing

| Wedge | Why it fits | First proof | Do not do yet |
| --- | --- | --- | --- |
| **Claude Code realtime observer** | GAMST already has MCP, local capture and temporal memory | agent can answer workspace-change questions with cited intervals | broad “AI companion” claims |
| **Consented workstation / lab safety monitoring** | tracking + geometry + temporal alerts, measurable outcomes | region-entry / object-left-behind / occupancy demo | person identification or intent classification |
| **Travel / embodied-assistant context** | local contextual observations can enrich a consumer app | event timeline and opt-in place/object recall | city-scale surveillance or background identity tracking |
| **Robotics simulation recipe** | MuJoCo can test the state/estimator contract before hardware cost | reproduce a state transition under known physics | autonomous weapons, pursuit, interception or targeting |

The first wedge should be **Claude Code realtime observer**: it shares the existing integration surface, avoids custom hardware, has a clear dogfooding loop, and exposes the core proposition—context survives between turns.

## 8. Success criteria

No SOTA or “accuracy” claim is valid without a defined task and dataset. For each recipe, record:

- p50/p95 end-to-end event latency;
- FPS and CPU/GPU/RAM/power on named hardware;
- event precision/recall and track continuity on held-out scenarios;
- state retrieval precision for agent questions;
- semantic-escalation rate and cost per hour;
- user corrections and time-to-correct;
- calibration error / uncertainty coverage when a physical quantity is reported.

Compare against two baselines: (1) periodic screenshot/VLM analysis, and (2) no continuous context/manual user explanation.

## 9. Near-term milestones

1. Define a minimal `WorldState` schema and provenance/coordinate requirements.
2. Implement a stream-local tracked-entity and relation state plugin, with ambiguity rather than false identity.
3. Add a recipe manifest, validator and runtime selection report.
4. Add MCP tools for state delta and cited evidence retrieval; connect a Claude Code demonstration.
5. Build a replay benchmark comparing small-model recipes with screenshot/VLM baseline on consented data.
6. Build a MuJoCo-only benign simulation adapter for state-contract validation.
7. Add threat model, consent UX and privacy/retention test gates before any persistent deployment.

## 10. Open decisions

- Define the first observation stream for the Claude Code wedge: screen/app events, desk camera, or both.
- Choose the exact user question set and latency SLO before selecting models.
- Decide whether VSS/DeepStream is an integration target after the local recipe API stabilizes.
- Establish consent UX and retention defaults for every capture mode.
