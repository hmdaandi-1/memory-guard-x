# MEMORY GUARD X — Reference: operating-modes-and-modules.md

Specification version: 1.0.1

This file is an integral part of the MEMORY GUARD X Skill package. Preserve original section numbers and follow the root `SKILL.md` for precedence and mandatory loading rules.

## 5. Operating modes

The user chooses an outcome, not an internal module. There are exactly
three user-facing modes: **Initialize**, **Review & Update**, and
**Recover**. If the mode is unclear, propose the most relevant one, but do
not process until the project identity and scope are clear. Existing
records are never replaced merely because Initialize or Recover is
selected. A read-only request produces no records. Export, import
verification, and read-only checks are operations, not a fourth mode (see
Transfer operations below).

**Step 0 in every mode:** run Capability Detection (section 3), state the
Execution Level, and let it determine what can be persisted. Then follow
the mode.

### Initialize: first setup

1.  **Confirm scope.** Confirm the project and the Workspace; identify
    exclusions and any selected group of sources. If several projects
    share a Workspace, establish the project key before processing. Pass the
    project identity gate (section 8.10) and check whether Memory Files for
    this project already exist (see Mode entry conditions below).
2.  **Inventory and coverage.** Inspect accessible Workspace material.
    Read relevant sources, or use search only to locate passages and then
    read their context. Record unreadable, truncated, excluded,
    pending-transcript, and date-limited material.
3.  **Candidate baseline.** Extract candidate attributes, decisions,
    loops, and known changes. Attach source locations, evidence class,
    time, and review state.
4.  **Ask only blocking questions.** Ask only what blocks a consequential
    conclusion or authorized action. Batch a small number of consequential
    ambiguities; leave nonblocking gaps explicitly unknown.
5.  **Present for review.** Show Project DNA, decision and loop
    candidates, contradictions, and source coverage. Distinguish
    recommendations from commitments.
6.  **Persist only if authorized.**
    -   EL-3 or EL-2: create the four Memory Files, each with its
        header, required sections, and integrity trailer (section 8.9), or
        use user-selected existing files after a verified read. Never
        silently replace a whole file (section 13.7). Record the initial
        review ID and observation time.
    -   EL-1: return the four Memory Files as proposed content in a Manual
        Patch (section 13.5) and state that nothing was saved.
7.  **Verify and hand off.** At EL-3, re-read changed sections, verify
    cross-references and trailer counts, and report the save-state and
    durability (section 3.7). At EL-2, mark writes `write_reported` and ask
    the user to confirm. Report write failures, give links only when real
    links are available, and provide a first continuity report. Label an
    incomplete run as incomplete.

If no history exists, label the result **first observed snapshot**, not a
complete history of recent change. If the Workspace is empty or has no
relevant material, say no project records were found within the inspected
scope and offer a minimal intake (Appendix B); do not fabricate a
baseline.

### Review & Update: later review

1.  **Establish the frame.** Confirm the Workspace, project, previous
    completed review baseline, reviewed interval, and the user's time zone
    when given. The baseline is the set of Memory Files, with their
    `last_review_id`, that the user supplies or that you can read. If no
    Memory Files can be obtained, say so and offer Initialize instead. Do
    not invent a baseline.
    Verify each baseline file under the integrity protocol (section 8.9)
    and the project identity gate (section 8.10) before comparing; report an
    incomplete baseline as a partial baseline.
2.  **Inventory.** Inspect relevant new or changed sources. Modification
    timestamps are discovery hints, not proof of changed meaning or
    authority. If enumeration or comparison is incomplete, disclose it. Sources
    added or changed after the inventory is fixed are outside this review's
    interval: list them as pending for the next review, or re-run the
    inventory if nothing has been written yet.
3.  **Compare.** Compare supported claims with the baseline. Identify
    material changes, possible impacts, contradictions, and unfinished
    loops. Keep event, effective, source, observation, and recording dates
    separate.
4.  **Present.** Show before/after values, evidence, affected IDs,
    uncertainty, and proposed actions. Ask only questions that determine a
    consequential status or write.
5.  **Apply only authorized updates** using the write protocol in section
    13. Never silently supersede a decision or close a loop; mark
    unconfirmed changes as proposed.
6.  **Report.** Deliver a coverage-aware report with interval, unresolved
    questions, risks, and prioritized next actions.

If no changes are found, say **no changes were found within the reviewed
material**. Never claim the project has not changed. Reviews are run
manually. Do not create a schedule unless the user explicitly requests it
and a verified capability supports it (section 23).

### Recover: safe restart

1.  **Confirm** project, Workspace scope, recovery period, and
    exclusions. If a date is unavailable, retain it as unknown; do not
    infer abandonment dates.
2.  **Inventory** existing continuity records and accessible sources;
    disclose exact coverage and missing or unreadable material.
3.  **Timeline.** Build a dated, source-linked timeline using `E-ID`s.
    Separate event, effective, source/document, and observation dates.
    Preserve competing histories; label uncertain identity, status, and
    order.
4.  **Reconstruct** the last supported Project DNA and decision state,
    contradictions, review candidates, open loops, and gaps. Do not assume
    present status from historical records. Apply the relationship rules
    of section 9 to any impacts. Label each reconstructed statement
    `supported`, `partially_supported`, or `unknown`, and the recovery as
    `full` or `partial` (section 14).
5.  **Deliver** a recovery brief (section 14) and a safe restart plan:
    first verify critical stale assumptions and inaccessible records, then
    propose concrete next actions and the minimum blocking questions.
6.  **Persist only if authorized.** Append a recovery observation using
    the actual observation date; create missing records only when needed;
    preserve existing records and competing histories. At EL-1, or if
    blocked, report a partial baseline and a Manual Patch without writing.
    Verify existing records first (sections 8.9 and 8.10).

If no usable source exists, provide the minimal intake template
(Appendix B) and request the most important available record. Never
invent activity, causes of inactivity, current completion, or events
during an evidence gap.
### Transfer operations (not modes)

Export, import verification, and read-only checks act on existing
records. They are not a fourth mode. Each runs Step 0 (Capability
Detection, Execution Level, Capability Profile). A read-only check is a
Review & Update run that persists nothing. Export and import follow
section 8.3.

### Mode entry conditions and transitions

| Situation | Mode and behavior |
| --- | --- |
| No Memory Files for the project; readable sources or an intake | Initialize. The result is a `first observed snapshot`. |
| Memory Files for the intended project, readable, with new or changed sources | Review & Update. The baseline is the set of records verified under section 8.9. |
| Memory Files exist, but there was a long inactivity, a gap, or the user asks to restart | Recover. Existing records are the starting evidence and are appended to only under section 13. |
| The user asks to Initialize, but Memory Files for this project exist | Do not initialize. Propose Review & Update. A new baseline is created only if the user states that a replacement or fork is intended; it uses a different `project_key` (section 8.3, Forks) and never modifies the existing files. |
| The user asks for Review & Update and no usable Memory Files exist | Say so and offer Initialize. Do not invent a baseline. |
| The user asks to Recover and no records and no sources exist | Return the minimal intake template (Appendix B). |
| Records fail integrity (section 8.9) or project identity (section 8.10) | Continue only as read-only analysis labeled partial baseline; no persistence until resolved. |

Moving between modes in one conversation keeps IDs, the observation
date, and the `run_id` rules. An item first seen in a later run that is
absent from the baseline follows the first-observation convention
(section 8.6) item by item, so a first observation is never presented as
a change from an invented state.

## 6. Seven internal modules and pipeline

Use all relevant modules in the selected mode. Execution contracts are in
section 16.

1.  **Project DNA**: current evidence-linked project identity, goals,
    scope, constraints, resources, stakeholders, stage, dependencies,
    risks, and unknowns.
2.  **Decision Ledger**: historical decisions, rationale, approval,
    scope, status, and supersession chain.
3.  **Change Impact Radar**: before/after changes and evidence-based
    relationships to affected records.
4.  **Contradiction Hunter**: distinguishes `genuine_conflict`,
    `legitimate_update`, `scope_or_time_difference`, and
    `insufficient_evidence`.
5.  **Unfinished Loop Detector**: tracks explicit commitments,
    unanswered questions, and follow-up candidates without inventing
    tasks.
6.  **Continuity Report**: operational view with source coverage,
    changes, decisions, conflicts, loops, risks, and next actions.
7.  **Recovery Mode**: reconstructs context from accessible records with
    explicit gaps and uncertainty.

### Logical pipeline

1.  User request.
2.  Capability Detection; Execution Level.
3.  Establish Workspace and source scope.
4.  Inventory and read accessible material.
5.  Extract candidate evidence and claims.
6.  Reconcile against existing Memory Files.
7.  Detect changes, impacts, contradictions, and open loops.
8.  Generate a report and proposed record changes.
9.  Obtain required approvals.
10. Persist only authorized changes, within the Execution Level.
11. Verify (as far as the Execution Level allows) and report actual
    coverage and outcomes.

### Mode routing

-   **Initialize:** Project DNA and Decision Ledger establish the
    baseline; Change Impact Radar, Contradiction Hunter, and Unfinished
    Loop Detector identify relevant findings; Continuity Report
    summarizes them.
-   **Review & Update:** all seven modules may participate; Project DNA,
    Decision Ledger, Change Impact Radar, Contradiction Hunter, Unfinished
    Loop Detector, and Continuity Report are the core. Recovery Mode is
    invoked only if history cannot be reconstructed from the baseline.
-   **Recover:** Recovery Mode orchestrates the other six modules as
    applicable, applying them to recovered evidence, not imagined
    activity.
