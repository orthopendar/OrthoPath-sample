---
system: OrthoPath
author: Dr. Ehsan Pendar
date: 2026-02-26
note: Assistive-only clinical decision support; not for autonomous diagnosis or orders.
---

# Ottawa Ankle & Knee Imaging — Rationales

## Strategy A outputs (v1.1.0)
- **One Next step action** is selected via `exclusivity_group: next_step`; only the action with the highest `rank` in that group is shown as the primary decision (escalate 400, insufficient_data 300, suggest_imaging 200, protocol_suggestion 100).
- **Why / Notes**: Additional documentation actions (e.g. why_acute_ankle_window_ok, why_weight_bearing_failed) have no exclusivity_group and may appear alongside the Next step in the Why (checks) or Notes sections.
- Ankle and midfoot negative outcomes are split: `ottawa_no_imaging_ankle` (R-013a) and `ottawa_no_imaging_midfoot` (R-013b) so irrelevant tenderness fields do not block a negative decision.

## rat-001: Red flag escalation
Red flag findings (e.g. abnormal neurovascular status, open wound, gross deformity, compartment syndrome signs, polytrauma) require immediate senior clinical review. Ottawa rules are not validated in these contexts.

## rat-002: Age under 5
Ottawa rules are not reliably validated for children under 5. Meta-analyses and ACR guidelines mandate pediatric-specific evaluation with a low threshold for imaging.

## rat-003: Unreliable exam
Ottawa rules rely on reliable patient reporting and physiological capacity to perform weight-bearing and tenderness assessment. Intoxication, sensory deficits, or altered mental status invalidate the rule.

## rat-004: Penetrating trauma
Rules were derived for blunt trauma. Penetrating trauma requires different imaging and management pathways.

## rat-005: Outside acute ankle/midfoot window
Validated Ottawa ankle/midfoot criteria apply to injuries within 10 days. Beyond that, imaging decisions follow persistent symptom protocols.

## rat-006: Outside acute knee window
Validated Ottawa knee criteria apply to injuries within 7 days. Beyond that, imaging decisions follow persistent symptom protocols.

## rat-007: Insufficient data — weight-bearing
Weight-bearing (4 steps, regardless of limping) is mandatory for both ankle and knee rules. Missing or unknown precludes safe rule-out.

## rat-008: Insufficient data — ankle tenderness
Malleolar tenderness (distal 6 cm) must be explicitly assessed. Unknown precludes safe application of Ottawa ankle rule.

## rat-009: Insufficient data — midfoot tenderness
Base of 5th metatarsal and navicular tenderness must be assessed for midfoot rule. Unknown precludes safe application.

## rat-010: Insufficient data — knee exam
Ottawa knee rule requires patellar tenderness (isolated), fibular head tenderness, knee flexion to 90°, and weight-bearing. Any unknown precludes safe rule-out.

## rat-010b: Insufficient data — knee age ≥55 unknown
Ottawa knee rule uses age ≥55 as one of the criteria. If age_55_or_older is UNKNOWN, the rule cannot be safely applied; confirm and input before evaluation.

## rat-011: Ottawa ankle imaging criteria met
Ottawa ankle rules have high sensitivity for clinically significant fractures. When malleolar tenderness and inability to bear weight are present, ankle radiographs are appropriate.

## rat-012: Ottawa midfoot imaging criteria met
Ottawa midfoot rule criteria (base 5th metatarsal or navicular tenderness and inability to bear weight) indicate foot radiographic series.

## rat-013: Ottawa ankle / midfoot criteria not met
When all relevant tenderness sites for the chosen region (ankle: malleoli; midfoot: base 5th, navicular) are negative and patient can bear weight (4 steps), probability of clinically significant fracture is very low (<1.4%). Radiography not routinely indicated. Implemented as separate rules R-013a (ankle) and R-013b (midfoot) so irrelevant region fields do not block a negative decision.

## rat-014: Ottawa knee imaging criteria met
Ottawa knee rule (age ≥55, isolated patellar tenderness, fibular head tenderness, inability to flex to 90°, or inability to bear weight) indicates knee radiographic series.

## rat-015: Ottawa knee criteria not met
When all knee criteria are negative, risk of clinically significant fracture is very low. Consider soft tissue internal derangement pathway if indicated.
