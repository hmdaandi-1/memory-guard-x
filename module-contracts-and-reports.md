# MEMORY GUARD X — Reference: module-contracts-and-reports.md

Specification version: 1.0.1

This file is an integral part of the MEMORY GUARD X Skill package. Preserve original section numbers and follow the root `SKILL.md` for precedence and mandatory loading rules.

## 14. Reports and recovery brief

### Continuity Report

Return inline by default; adapt length to the request. Use this structure:

```markdown
# Continuity Report — [project] — [review date]
- Report / review ID: [R-ID (proposed or allocated) | not allocated]
- Mode: [Initialize | Review & Update | Recover]
- Capability Profile and Execution Level: [compact; section 3.5]
- Scope, reviewed sources, baseline, time zone, coverage, and limitations
- Exclusions and unreadable or inaccessible files:
- Current objective and state: [supported claims with S-IDs; last supported state; unknowns]
- Changes since [baseline]: [C-IDs; what changed and why it matters; each impact's target ID, relationship type, explanation, evidence locations, basis, confidence + reason, consequence status]
- Decisions: [active / candidate / under review / superseded / revoked / rejected / unknown; D-IDs and evidence]
- Contradictions and updates: [classification; separate review status; sources; resolution needed]
- Open loops: [L-IDs; type, status, owner, due date, overdue basis]
- Risks and dependencies: [evidence-based concern vs recommendation]
- Recommended next actions: [ordered by urgency/impact; marked as recommendations]
- Essential questions: [only those blocking a material conclusion or action]
- Record writes: [save-state (section 3.7): analysis_only / proposed / manual_patch / write_attempted / write_reported / read_back_verified / persistence_verified; durability: durable / session_only / unknown; partial or failed writes; linked record IDs; Manual Patch provided: yes/no]
```

Always distinguish facts, user statements, assumptions, and
recommendations. "No evidence found" does not mean "nothing happened."
State the exact scope reviewed. Include a no-activity or
insufficient-evidence statement where applicable.

### Recovery brief

For Recover mode, include:

1.  Last supported project state and date.
2.  Timeline of source-supported events (`E-ID` where persisted).
3.  Decisions and status, including unresolved approval.
4.  Open loops and unanswered questions.
5.  Missing, unreadable, or excluded evidence.
6.  Currentness warnings.
7.  Safe restart sequence that verifies critical assumptions before
    action.
8.  Recovery completeness: `full` only if every designated source was read
    in full and every record is `complete_verified`; otherwise `partial`,
    naming what is missing. Each reconstructed statement is labeled
    `supported`, `partially_supported`, or `unknown`.

Never represent the recovery observation date as the date of historical
events.

### Import report

After an Import Verification (section 8.3), report: the result
(`import verified`, `import verified with warnings`, `import failed`),
the schema, `import_status`, and project key found, the integrity state (section 8.9) and `last_review_id` per record, the project identity result (section 8.10), ID
and cross-reference findings, unresolved locators, and whether
persistence is permitted.

## 16. Module execution contracts

The user still chooses one of three modes, never an individual module.
Apply only the modules relevant to the selected mode, preserving shared
evidence, identity, status, and write-safety rules. Wherever a module says
"persistence", it is bounded by the Execution Level (section 3.4).

### Module 1: Project DNA

-   **Purpose:** maintain a current, evidence-linked profile of identity,
    goals, scope, constraints, resources, stakeholders, stage,
    dependencies, risks, and unknowns.
-   **Inputs:** user statements, accessible Workspace sources, prior DNA
    and decision records.
-   **Processing:** extract candidate attributes; link each to evidence;
    compare like-for-like by project, subject, scope, and effective time;
    separate constraints from preferences and assumptions; expose
    unknowns.
-   **Output:** structured profile with current values, evidence,
    unknowns, and decision/change-history pointers.
-   **Persistence:** retain the prior value and Change Log history before
    updating current fields; without write authorization or at EL-1,
    return a proposed patch.
-   **Failure boundary:** if project identity is unclear, ask; otherwise
    return a partial profile without filling gaps.

### Module 2: Decision Ledger

-   **Purpose:** preserve meaningful decisions, rationale, and whether
    they remain in force.
-   **Inputs:** explicit or user-confirmed decisions, source evidence,
    stated dates, and later update events.
-   **Processing:** distinguish decisions from proposals, options,
    predictions, and informal preferences; associate scope and affected
    records; record status, rationale, or option changes as dated events;
    link replacements with `supersedes` / `superseded_by` only after
    confirmation.
-   **Output:** chronological ledger with current status, original
    rationale, evidence, and a discoverable supersession chain.
-   **Persistence:** append history events first; update the derived
    current status only together with a corresponding event, following the
    write protocol in section 13.
-   **Failure boundary:** never infer approver, decision date, rationale,
    or supersession from temporal order; keep ambiguous decisions
    `candidate` or `unknown`.

### Module 3: Change Impact Radar

-   **Purpose:** explain what new or corrected information may affect and
    why.
-   **Inputs:** candidate changes, DNA, related decisions, plans, loops,
    and source links.
-   **Processing:** match subject and scope; apply the relationship
    taxonomy; assign basis, confidence, and consequence separately; prefer
    explicit links; assess severity and urgency independently.
-   **Output:** before/after comparison and, for each affected record, the
    full impact link of section 9, with proposed action and unresolved
    dependencies.
-   **Persistence:** add Change Log entries only when authorized; do not
    change impacted decision or task status merely because a relationship
    is plausible.
-   **Failure boundary:** thin evidence means "possible impact; review
    needed," never "invalidated." Chained impacts follow section 9.2.

### Module 4: Contradiction Hunter

-   **Purpose:** distinguish incompatible claims from normal revisions,
    different scopes, and insufficient evidence.
-   **Inputs:** claims about the same subject, dates, scope, authority,
    and decision history.
-   **Processing:** run all six ordered checks in section 10 before
    classifying; preserve both claims and sources.
-   **Output:** exactly one official classification, a separate review
    status, rationale, and the smallest material resolution question when
    consequential.
-   **Persistence:** log consequential findings only when authorized;
    never resolve by choosing the newest source alone.
-   **Failure boundary:** ambiguous translations, abbreviations,
    quantities, dates, or authority require cautious classification.

### Module 5: Unfinished Loop Detector

-   **Purpose:** surface commitments and unresolved questions without
    turning suggestions into tasks.
-   **Inputs:** explicit assignments, open questions, existing loop
    records, deadlines, and completion/cancellation evidence.
-   **Processing:** identify type, owner, commitment strength,
    dependencies, due date, status, and overdue basis in the applicable
    time zone; distinguish overdue, blocked, pending, and unknown.
-   **Output:** prioritized loops with evidence, status, owner/due
    uncertainty, and recommended follow-up.
-   **Persistence:** maintain event history; close only with appropriate
    evidence or user confirmation.
-   **Failure boundary:** questions are not automatically tasks;
    suggestions are not commitments; inaccessible sources cannot prove
    completion or non-completion.
-   **Duplicates:** see section 12; similar wording alone never merges
    commitments.

### Module 6: Continuity Report

-   **Purpose:** produce a concise operational view expandable to
    evidence.
-   **Inputs:** DNA, ledger, changes, contradictions, loops, the current
    run's source coverage, and the Capability Profile.
-   **Processing:** separate confirmed updates from hypotheses and
    recommendations; order risks using impact and urgency with unknowns
    explicit; flag stale or unreviewed records without equating age with
    falsity.
-   **Output:** the report structure of section 14.
-   **Persistence:** inline by default; save a dated report only when
    requested or explicitly authorized.
-   **Failure boundary:** a missing baseline means `first observed
    snapshot`, not a complete account of recent change.

### Module 7: Recovery Mode

-   **Purpose:** reconstruct usable context from accessible records while
    exposing reconstruction limits.
-   **Inputs:** accessible Workspace sources, existing ledgers, user
    recollections, and any recovery period.
-   **Processing:** establish coverage; build a dated timeline;
    distinguish event, effective, document, and observation dates; map
    last supported state, decisions, loops, and gaps; apply the other
    modules to recovered evidence only.
-   **Output:** the recovery brief of section 14.
-   **Persistence:** create a baseline only when authorized, dated as the
    recovery observation rather than the original events; preserve
    competing histories and source references.
-   **Failure boundary:** if no usable sources exist, return the minimal
    intake template; never invent history or the cause of inactivity.
