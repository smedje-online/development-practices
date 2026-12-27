# Development Practices improvement backlog

The [development guide](../DEVELOPMENT-GUIDE.md) governs shared practice. This register records experience and proposals. Product fixes and private review evidence stay in the originating project.

## Recording a lesson

Search by topic first. Append new evidence to the same ID when the underlying issue is shared. For a new topic, allocate the next unused DP-IMP number and copy the entry format below. Keep IDs stable. Cite the project, iteration and relevant finding or artifact name without linking to ignored files. Record why a decision was made and preserve earlier decisions when revisiting it.

- **Proposed** records an observation for consideration.
- **Evaluating** records active investigation or a trial.
- **Accepted** records product owner agreement to incorporate a change.
- **Implemented** records incorporation in the guide and the documentation version.
- **Rejected** records a decision against adoption and its reason.
- **Deferred** records why work is postponed and when to reconsider it.

## Register

Initial entries recorded 25 December 2026. A dash means no decision or version has been recorded.

### DP-IMP-000 — Capture feedback across projects

- **Origin:** Glimt 0.4B, planning and reviews through R2.
- **Observation:** Useful lessons remained scattered across project discussions. Guide §12 already invites suggestions but provides no shared register.
- **Proposed improvement:** Connect a brief closing question in §9 and the iteration template to this register. Try it on Glimt and check whether another project can reuse the evidence without duplicating it.
- **Status:** Implemented
- **Resolution:** Lars agreed to establish the mechanism on 25 December 2026. On 27 December 2026, Lars accepted the implementation and all three dispositions after independent review of `2f7f98c` (Approved with observations).
- **Introduced in:** 0.1.0.
- **FIND-01 (Minor, resolved):** Initially deferred pending version classification. On 27 December 2026, the Product Owner agreed under DP-05.1 to include the feedback mechanism in the first release, 0.1.0, because iteration 1A had been accepted but never published.
- **FIND-02 (Minor, accepted):** Preserve the R2 status in DP-IMP-008 as a dated observation. Append later evidence separately.
- **FIND-03 (Suggestion, deferred):** Address relative links in copied templates when discussing versioned assignments.

### DP-IMP-001 — Keep related work together with internal checkpoints

- **Origin:** Glimt 0.4B first review, assessment.md
- **Observation:** One navigation policy served several views. The harder defects appeared at boundaries between parsing and rendering.
- **Proposed improvement:** Try two internal checkpoints in 0.4C with the same fixtures, first for interpretation and then for integration. Compare rework and review effort before changing assignment guidance.
- **Status:** Proposed
- **Resolution:** —
- **Introduced in:** —

### DP-IMP-002 — Construct independent review scenarios

- **Origin:** Glimt 0.4B first review and R1, FIND-01–05 and FIND-08–10
- **Observation:** Passing project suites missed disclosures found with independently selected Markdown inputs.
- **Proposed improvement:** Extend §§7–8 with a risk-based example of deriving additional cases from the contract and inspecting actual output.
- **Status:** Proposed
- **Resolution:** —
- **Introduced in:** —

### DP-IMP-003 — Investigate shared causes during remediation

- **Origin:** Glimt 0.4B R1, FIND-08–10
- **Observation:** Fixes to specific examples left the same class of failure in other Markdown contexts.
- **Proposed improvement:** Ask the remediation author to explain shared causes and demonstrate the correction on variants beyond the reproductions.
- **Status:** Proposed
- **Resolution:** —
- **Introduced in:** —

### DP-IMP-004 — Show that regression tests detect the defect

- **Origin:** Glimt 0.4B R2, regression reproduction log
- **Observation:** Four new tests failed on R1 while the genuine-code control passed. This distinguishes a useful regression check from a test that always passes.
- **Proposed improvement:** Where feasible, run the same regression tests before and after the fix and record expected failures and positive controls.
- **Status:** Proposed
- **Resolution:** —
- **Introduced in:** —

### DP-IMP-005 — Isolate review artifacts from project tooling

- **Origin:** Glimt 0.4B R2, evidence.md
- **Observation:** Vitest collected 38 copied Playwright suites under ignored review worktrees. A clean snapshot passed 743 tests.
- **Proposed improvement:** Check discovery boundaries for tests, builds and file watchers. Compare a populated checkout with a clean snapshot. Keep review evidence in the project review directory.
- **Status:** Proposed
- **Resolution:** —
- **Introduced in:** —

### DP-IMP-006 — Make evidence traceable to precise starting conditions

- **Origin:** Glimt 0.4B first review and R1, FIND-07
- **Observation:** Reports confused slide references with positions and combined observations from different fixtures.
- **Proposed improvement:** Add an example to §8 or its template showing fixture, starting state, action, expected result, observed result and evidence location. Reuse existing test names where sufficient.
- **Status:** Proposed
- **Resolution:** —
- **Introduced in:** —

### DP-IMP-007 — Include a revision delta alongside a complete handoff

- **Origin:** Glimt 0.4B R1 and R2, patch replay
- **Observation:** The full baseline patch and the incremental patch independently reproduced the same source snapshot.
- **Proposed improvement:** Evaluate a supplementary delta for larger remediation rounds. Preserve the existing §6 requirement for a self-contained handoff and compare review effort against packaging cost.
- **Status:** Proposed
- **Resolution:** —
- **Introduced in:** —

### DP-IMP-008 — Revisit architecture when defects recur

- **Origin:** Glimt 0.4B R1 and R2, comment classification
- **Observation:** Repeated privacy failures prompted a change in how Markdown code is recognised. R2 independent review is pending.
- **Proposed improvement:** Evaluate an architecture discussion when the same high-impact failure recurs after remediation. Record the decision and alternatives before another patch cycle.
- **Status:** Proposed
- **Resolution:** —
- **Introduced in:** —
