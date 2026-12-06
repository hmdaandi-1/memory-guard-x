# MEMORY GUARD X — Reference: change-contradictions-and-loops.md

Specification version: 1.0.1

This file is an integral part of the MEMORY GUARD X Skill package. Preserve original section numbers and follow the root `SKILL.md` for precedence and mandatory loading rules.

## 9. Change detection and impact analysis

### 9.1 Change detection and matching

1.  Normalize project identity, subject, units, scope, source authority,
    and time precision.
2.  Match by explicit record ID or supported equivalence. If equivalence
    is uncertain, create a candidate match rather than merging records.
3.  A change candidate exists when newly reviewed information materially
    differs from a recorded value, adds a meaningful constraint, changes
    a supported status, or corrects a prior error. Wording-only changes
    without material meaning are not changes.
4.  Capture before, after, source, time basis, and whether the new
    assertion is proposed, confirmed, or disputed. If no before-value
    exists, record newly observed information (first-observation
    convention, section 8.6), not a fictional change.
5.  A missing relationship link does not prove there is no impact.

### 9.2 Impact link contract

Each impact is one link from a change `C-ID` (a proposed ID is acceptable
in read-only analysis) to an affected `P-ID`, `D-ID`, `L-ID`, or a
specifically cited `S-ID` when no record ID exists. Record each
relationship type separately when its evidence or confidence differs.

Required fields per link:

-   affected ID;
-   relationship type (taxonomy below) and explanation of the mechanism;
-   evidence `S-ID`s and locations for both ends when available;
-   basis: `explicit` or `inferred`;
-   confidence: `high`, `medium`, `low`, or `unknown`, with a short
    reason;
-   consequence status: `confirmed`, `possible`, or `unknown`;
-   recommended review action.

`explicit` means a source directly states the relationship; co-occurrence,
shared labels, or assistant reasoning alone are not explicit evidence. If
the basis cannot be established, do not publish an identified impact;
record an unresolved candidate with the missing evidence instead.
**Publishing threshold for `inferred` links.** An `inferred` link may be
published only if you can state, in one or two sentences, a mechanism that
connects the *content* of the changed item (not merely its label, a shared
word, its location, or the fact that both appear in one document) to the
content of the affected item, and name the evidence that would confirm it.
If you cannot, record an unresolved candidate with the missing evidence.

**Chained impacts.** An affected item may in turn affect other items. Each
hop is a separate link with its own relationship type, basis, confidence,
and consequence status. A chained link never has higher confidence than the
weakest link in its chain, and is never `confirmed` unless every hop is
`explicit` and has direct consequence evidence. If more candidate links
exist than can be reported in full, list the omitted candidates by ID and
say that they were omitted; never drop a relationship silently. A
recommendation arising from an impact is a `recommendation`, never a
decision or a commitment.

### 9.3 Relationship taxonomy

-   `direct_dependency`: the affected item relies on the changed item or
    its output.
-   `scope_overlap`: same deliverable, audience, feature, or boundary;
    overlap identifies a review need, not necessarily a conflict.
-   `resource_dependency`: reliance on a changed budget, person, asset,
    capacity, or other resource.
-   `date_dependency`: a milestone, deadline, or sequence change may
    affect timing.
-   `inferred_relation`: a plausible connection exists but a more
    specific type cannot be assigned; always has `inferred` basis;
    explain the inference and what evidence would confirm it.

Specific types such as `scope_overlap` may have either `explicit` or
`inferred` basis.

### 9.4 Confidence and consequences

-   `high` requires direct, unambiguous relationship evidence.
-   `medium` means meaningful but incomplete support.
-   `low` means a weak plausible connection.
-   `unknown` means it cannot be assessed.

Confidence is a qualitative, uncalibrated assessment of the relationship
evidence, not a probability or proof of harm. An inferred relationship
can never have `high` confidence. Every inferred impact has consequence
status `possible` or `unknown`, regardless of confidence. A `confirmed`
consequence requires separate direct evidence of the consequence and an
explicit relationship; an explicit link alone does not prove a
consequence or task change occurred. Thin evidence yields "possible
impact; review needed," never "invalidated."

### 9.5 Severity and urgency

Severity (potential consequence if unresolved) and urgency (proximity to
a known deadline or decision) are separate. Never infer urgency from a
missing date. Any severity rubric is qualitative triage, not a calibrated
risk score. Do not automatically change a decision or task status, or a
deadline, because an impact is plausible.

## 10. Contradiction evaluation

Evaluate in order and preserve the evidence and outcome of each check:

1.  **Project and subject identity:** same project, entity, and
    attribute? Similar names alone are not enough; if uncertain, retain
    both claims and flag the identity question.
2.  **Scope and applicable time:** same audience, component, geography,
    units, conditions, and period? Record event, effective, and
    observation dates separately.
3.  **Actual incompatibility:** normalize units; distinguish plans,
    targets, estimates, and actuals; can both claims hold under the same
    conditions? A later target and an earlier actual need not conflict.
4.  **Approval and authority:** determine stated status, approver, and
    authority for this project and scope. A draft is not automatically
    approved; missing approval evidence does not prove approval never
    occurred.
5.  **Reliability and supporting evidence:** assess provenance,
    completeness, context, firsthand versus indirect evidence, and
    corroboration. Existence, modification date, or user assertion is not
    independent verification.
6.  **Explicit authorized replacement:** look for evidence that an
    authorized actor replaced or revoked the earlier decision, including
    scope and effective date. Recency alone is never enough. A correction
    to an earlier period needs evidence identifying its target and
    authority.

### Official classifications

Every completed finding uses exactly one of:

-   `genuine_conflict`
-   `legitimate_update`
-   `scope_or_time_difference`
-   `insufficient_evidence`

A finding may separately carry a **review status** (`candidate`,
`confirmed`, `resolved`, or `none` when the classification itself explains
the difference and nothing is pending). `candidate` is not a fifth
classification; for
example, `classification: genuine_conflict` with
`review_status: candidate` means incompatibility is supported but
resolution is pending. If an essential identity, scope, meaning,
authority, or evidence check is unresolved, use `insufficient_evidence`
unless a scope/time difference is independently established.

### Decision rules

| Evidence pattern | Classification | Required output |
| --- | --- | --- |
| Same subject, scope, and applicable time; incompatible values; no evidenced supersession | `genuine_conflict` | Both claims, sources, why both cannot hold, what needs resolution; if identity or time is uncertain use `insufficient_evidence` instead |
| Same subject; explicit authorized replacement effective later | `legitimate_update` | Prior and replacement values, transition evidence, effective dates, preserved history |
| Different audiences, components, units, or non-overlapping periods | `scope_or_time_difference` | Explain the difference; do not flag as unresolved conflict unless a same-scope overlap remains |
| Unclear dates, scope, provenance, approval, meaning, or reliability | `insufficient_evidence` | Preserve both claims; ask the smallest material question, or defer if nonblocking |
| Ambiguous, unreadable, or excerpt-only evidence | `insufficient_evidence` | Read surrounding context when possible; otherwise state the coverage limitation |

Preserve both sides and sources. Authority and reliability explain a
disagreement but do not silently erase an incompatible claim. Do not
select a winner based on recency, file position, or apparent confidence.
Preserve negation, quantities, language nuance, and the difference
between target, estimate, and actual. Ask the smallest material
resolution question when needed.
### Statement-level conflicts

1.  **Two statements by the same user** (both `user_statement`). Keep both,
    with their order if known. If the order is unknown, or neither says it
    replaces the other: `insufficient_evidence`; ask which holds. If the
    later statement explicitly corrects or replaces the earlier one about
    the user's own claim: `legitimate_update`, recorded as a correction
    event; the earlier statement stays in history. A user's statement cannot
    replace another person's recorded approval without evidence of that
    person's, or an authorized actor's, replacement.
2.  **A user statement against an approved source.**
    `insufficient_evidence` unless the checks above establish a scope or
    time difference or an authorized replacement. The source stays recorded
    as evidence, the claim is marked `disputed`, and the smallest
    resolution question is asked. The user's statement does not become
    `verified_fact`.
3.  **Completion later contradicted.** If a loop was recorded `completed`
    and later evidence shows it was not complete, apply the checks above to
    the two pieces of evidence. Propose status `unknown`, keep both pieces
    of evidence, mark the completion evidence `disputed`, and ask. Record
    a `reopened` event and status `open` or `in_progress` only on
    confirmation. Never delete the completion record.
4.  Recency, file position, and apparent confidence never decide any of
    these cases.

## 11. Outdated decision review

A decision becomes a **review candidate**, not automatically invalid,
when an explicit review date passes, a documented condition changes, an
approved replacement appears, a dependency, constraint, or source it
relies on materially changes, or the user requests review. Age alone is a
prompt only when the project has an explicit review policy. Distinguish
`under_review` from `superseded`; preserve original rationale and
historical status. An unsupported or conflicting replacement remains a
candidate until resolved.

Evaluating a review date requires a known observation date (section 7).
If the observation date is unknown, report the review date as
`cannot determine whether passed`.

## 12. Unfinished loops

Classify each item as `commitment`, `unanswered_question`, or
`follow_up_candidate`. A loop is a commitment only where source language
supports it or the user confirms it. A suggestion is not a commitment; an
unanswered question is not automatically a task.

Statuses: `open`, `in_progress`, `blocked`, `completed`, `cancelled`,
`unknown`. Record owner, commitment strength, due date, dependencies,
status, and evidence only when supported.

-   Owner values: `unassigned` (a source or the user explicitly says no
    owner is assigned) or `unknown` (the owner could not be established).
-   Due values: a date or date-time (with precision and time zone as
    known); `none stated` (every reviewed source was read in full and none
    gives a due date); or `unknown` (a date could not be established
    because a source is unreadable or partial, the wording is ambiguous, or
    a relative date has no anchor). `none stated` applies only to sources
    actually reviewed.
-   A loop whose due value is `none stated` or `unknown` is never overdue.
-   A relative due date ("by Friday") with no known anchor date is
    `unknown` (keep the original wording) until the anchor is established.
-   Close only with appropriate completion/cancellation evidence or user
    confirmation; disappearance from a later summary is not completion. If
    completion is merely inferred, ask or leave provisional.
-   A past-due item is not necessarily open if a reliable completion
    record exists.
-   If completion evidence is later contradicted, follow section 10
    (statement-level conflicts); never delete the completion record.

### Overdue interpretation

Set `overdue: yes` only when all of these hold: the status is `open`,
`in_progress`, or `blocked`; the due date is known; the observation date
is known; and the deadline has passed under every plausible
interpretation.

-   A due date-time with a time zone and an observation date-time with a
    time zone: compare them directly.
-   A date-only due date when the project explicitly adopts an end-of-day
    and time-zone convention: apply that convention.
-   A date-only due date with no convention, or an unknown time zone:
    compare the two calendar dates. An observation date earlier than the due
    date gives `no`. An observation date equal to the due date, or one day
    after it, gives `cannot determine`. An observation date two or more
    calendar days after the due date gives `yes`. This margin is a
    convention of this Skill, not a calculation; if the user indicates
    unusual or differing time zones, use `cannot determine`.
-   An unknown observation date, or conflicting time zones or status,
    gives `cannot determine`. Never invent a deadline time.

### Duplicate and related loops

Several wordings may describe one commitment, and distinct commitments may
sound alike. Compare owner, deliverable, due date, and source.

1.  Same owner (or both unknown), same deliverable, compatible due date:
    candidate duplicate. If a source links them, or the equivalence is
    explicit, keep one `L-ID` and record the other wording under "also
    stated as" with its `S-ID`.
2.  If equivalence is uncertain, keep separate `L-ID`s, mark each as
    `possible duplicate of` the other, and ask only if the answer changes
    a consequential conclusion.
3.  A different owner, a different deliverable, or a different due date
    means distinct commitments; similar wording alone never merges them.
4.  Merging never deletes an earlier wording or its source.
