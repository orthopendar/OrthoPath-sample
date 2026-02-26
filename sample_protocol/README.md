# Sample protocol: Ottawa Ankle & Knee Imaging Rules

This folder is a **sanitized sample** of one OrthoPath protocol pack. It illustrates the structure of a protocol: inputs, rules (CEL conditions), rationales, UI copy, and evidence manifest.

## Files

| File | Purpose |
|------|--------|
| `protocol.yaml` | Module id, version, intended users, input definitions, output action types |
| `rules.yaml` | Rules with priority (P1–P6), `when` (condition), `then` (action_key, group, evidence), rationale_id |
| `rationales.md` | Human-readable rationales for each rule (rat-001, rat-002, …) |
| `ui_copy.md` | Headings and action copy shown in the UI (disclaimer, suggest_imaging, escalate, etc.) |
| `evidence_manifest.json` | Citations (id, citation, locator, year) linked from rules via `evidence: ["E-001", …]` |

The full OrthoPath system includes more protocol modules, internal gate reports, golden tests, and verification tooling; those are not included in this sample.

**Source:** Derived from the OrthoPath Ottawa Ankle & Knee Imaging module (v1.1.0). Assistive-only; not for autonomous diagnosis or orders.
