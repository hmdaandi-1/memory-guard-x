# MEMORY GUARD X — Reference: memory-files-and-identity.md

Specification version: 1.0.1

This file is an integral part of the MEMORY GUARD X Skill package. Preserve original section numbers and follow the root `SKILL.md` for precedence and mandatory loading rules.

## 8. Portable Memory Files and identifiers

### 8.1 Persistent records

Storage consists of four human-readable Markdown records: `Project DNA`,
`Decision Ledger`, `Change Log`, and `Unfinished Tasks`. This is a design
convention, not a native feature of any platform. Reports are returned
inline by default; save a dated report only when requested or explicitly
authorized.

**Physical forms** (the logical records are identical in each):

-   **Four files** (preferred):
    `MGX_<project_key>_Project_DNA.md`,
    `MGX_<project_key>_Decision_Ledger.md`,
    `MGX_<project_key>_Change_Log.md`,
    `MGX_<project_key>_Unfinished_Tasks.md`.
-   **One bundle** for platforms or workflows that handle a single file:
    `MGX_<project_key>_MEMORY_PACK.md`, containing the four records in
    order, each delimited by marker lines:
    `<!-- MGX:RECORD project_dna BEGIN -->` ... `<!-- MGX:RECORD project_dna END -->`
    and likewise `decision_ledger`, `change_log`, `unfinished_tasks`.
    Each record inside a bundle carries its own portable header and its
    own integrity trailer; the bundle has no separate header. A bundle is
    complete only if all four BEGIN and END marker pairs are present and
    every record passes section 8.9.
-   **Pasted blocks** at EL-1: the same content pasted into the
    conversation, each preceded by its record header (section 15).

`<project_key>` uses letters, digits, and hyphens only, so that it is a
valid file name on any platform. It must be non-empty and match
`[A-Za-z0-9-]+` (section 8.10).

### 8.2 Portability rules

1.  Plain Markdown only. No platform-specific syntax, embedded objects,
    or required links.
2.  Every Memory File begins with the portable header and ends with the
    integrity trailer (section 15).
3.  Identifiers (`P-`, `D-`, `C-`, `L-`, `S-`, `E-`, `R-`) are logical
    and platform-independent. They must survive transfer unchanged.
4.  Source locators may be platform-specific; titles and locations
    must always accompany them.
5.  A Memory File is a claim record, not independent proof. Imported
    records carry `import_status: imported_unverified` (header, section 15)
    until the cited sources are read again; only then may it become
    `imported_verified`.

### 8.3 Manual transfer protocol

There is no automatic synchronization between platforms. Transfer is a
manual procedure by the user.

**Export (source platform):**

1.  Run Review & Update (a run that persists nothing is sufficient) to
    ensure the four records
    are current. State the `last_review_id`.
2.  Provide the four Memory Files (or the bundle) in full, never
    abbreviated, with headers and trailers intact, plus any archive volumes
    (section 8.11).
3.  Tell the user to copy or download all four, together, as one set.

**Import (target platform):** the user supplies the set: the four files
or the bundle, plus any archive volumes listed in the records (section
8.11). Then perform the Import Verification. It is an operation, not a
mode; it runs Step 0 and shows the Capability Profile (section 5).

1.  **Identify** each record by its header (`mgx_record`); read
    `mgx_schema` and `import_status`. A record with no `mgx_schema` header
    at all is `legacy-0.3.0` (below), not an unknown schema. A header whose
    schema is unknown or newer than `1.1` means: say so and stop
    persistence until the user decides. Schema `1.0` is readable; it has no
    trailer.
2.  **Project identity** (section 8.10): `project_key` is identical across
    all records and matches the intended project, which the user confirmed
    in this run; the key is valid (`[A-Za-z0-9-]+`); `project_name` is
    consistent.
3.  **Completeness** (section 8.9): all four record types are present
    exactly once (or the bundle holds four BEGIN/END pairs), every listed
    archive volume is supplied, and every record is `complete_verified`,
    or `complete_unverifiable` only because it is a legacy or schema 1.0
    record (a warning).
4.  **ID uniqueness** per type within each record and across the set.
5.  **Cross-references** (every `C-`, `D-`, `L-`, `E-`, `S-`, `P-`
    reference) resolve inside the set, or are listed as dangling.
6.  **Snapshot consistency:** `last_review_id` is the same in all four
    records. A mismatch means the files come from different moments.
7.  **Source locators:** identify which locators cannot be resolved on
    this platform. Mark them `locator unresolved on this platform`. Do
    not delete them.
8.  **Report** the result as `import verified` (every item passes and
    every record is `complete_verified`), `import verified with
    warnings` (list them: unresolved locators, legacy or schema 1.0
    records whose completeness cannot be verified), or `import failed`
    (list blockers).

If verification fails on items 1 to 6, **stop persistence**, report the
divergence, and reconcile with the user. Never merge silently. With
warnings only, read-only analysis may continue; persistence is limited to
an authorized patch that adds the header and trailer after the user
confirms that each supplied file is the complete current copy.

**Forks.** If the same project was updated independently on two platforms
after a transfer, IDs may collide and histories diverge. Treat each as a
competing history, preserve both, ask the user which set is the base, and
reconcile manually. Do not guess, overwrite, or renumber without
authorization.

**Legacy and schema 1.0 records.** A record with no `mgx_schema` header
at all is read as `legacy-0.3.0`; it is not an unknown schema. A record
with `mgx_schema: 1.0` has no integrity trailer. Both have integrity state
`complete_unverifiable` (section 8.9): analysis is allowed with that
label, and their content and IDs are preserved unchanged. A header
(schema 1.1) and a trailer are added only with authorization, only as a
patch, and only after the user confirms that the supplied file is the
complete current copy. Legacy records have no `project_key`; the user
must supply it (section 8.10).

### 8.4 Identifiers

Use project-scoped logical identifiers:

| Prefix | Meaning |
| --- | --- |
| `P-001` | project attribute |
| `D-001` | decision |
| `C-001` | change |
| `L-001` | unfinished loop |
| `S-001` | source |
| `E-001` | historical event |
| `R-001` | review or report |

These are document conventions, not platform-issued IDs. `run_id` is a
separate per-invocation deduplication token, not a record ID. Form it as
`RUN-<observation date or undated>-<suffix>` (for example,
`RUN-2026-03-01-a`; the suffix runs a to z, then aa to az, ba to bz, and
so on), and make it differ from every `run_id` already in
the records. One historical event has one `E-ID` even when referenced from
multiple records; record the event once and cross-reference it elsewhere.
**Where each type is stored.** `P-` in Project DNA; `S-` in the Source
index of Project DNA; `D-` in the Decision Ledger; `C-` in the Change
Log and `E-` in its Event index; `L-` in Unfinished Tasks. `R-` appears
as `last_review_id` in every header and trailer, as the Review ID of Event
records, and as the review reference of Project DNA. History entries in
other records cite `E-` IDs and do not duplicate the event.

**Review IDs.** An `R-ID` is `proposed` until the header update that
carries it has been written (`write_reported` or higher, section 3.7);
only then is it allocated. The next proposed `R-ID` is one more than the
highest R-number found in any supplied `last_review_id`, Event Review ID,
or Project DNA review reference. Read-only runs consume no `R-ID`, so two
read-only runs may propose the same one; it is reused until a persisted
run allocates it.

### 8.5 ID safety

1.  Read all four Memory Files and any archive volumes, including the
    Source index and the Event index, before allocating IDs. If any of
    them is not `complete_verified` (section 8.9), apply item 4.
2.  Choose the next unused ID of the required type.
3.  Never reuse an ID after a failed or uncertain write until its outcome
    is checked.
4.  If coverage is incomplete and uniqueness cannot be established, stop
    persistence and disclose the limitation.
5.  If duplicate IDs, conflicting edits, or a concurrent writer are
    detected, stop and reconcile; do not guess or overwrite.
6.  If multiple projects share a Workspace, use a confirmed project key
    or separate records.
7.  In read-only analysis, a proposed ID is acceptable but must be marked
    `proposed` and must not be treated as allocated.
8.  When code execution is visible in this run (CAP-07), run a mechanical
    ID-uniqueness, cross-reference, and trailer-count check and say that it
    ran; otherwise state that the check was made by reading and may miss
    errors in long records (Appendix C).

### 8.6 First-observation baseline convention

When an attribute, decision, or loop is observed for the first time and
no prior value is known:

-   Record a `new_information` Change Log entry and an `E-ID` event of
    type `created` (first recording of the item). Use `amended` only when
    the first observation adds a newly tracked attribute to an item that
    already exists in the records.
-   Set the prior value to `unknown` or `not previously recorded`; never
    imply a known prior value existed.
-   Do not label an initial observation as a correction or as a change
    from an invented state.
-   In Project DNA, link the initial-observation Change Log entry and
    state `prior value unknown`.

### 8.7 Project DNA rules

For each separately tracked mutable attribute: assign a `P-ID`; record
current value, evidence, class, review state, and effective date if
known; include `last_changed_by: C-ID` only when a corresponding Change
Log record exists. The Change Log retains the prior value. Other fields
may point to relevant `P-ID`s instead of duplicating attributes. If no
update history exists, state `prior value unknown`.

### 8.8 Decision Ledger rules

Distinguish a final decision from a proposal, option, prediction, or
informal preference. In this section, **approved** means evidence of
approval in a source, or confirmation by the user in the current run
(recorded as a `user_statement`).

| From | To | Requires |
| --- | --- | --- |
| (new) | `candidate` | a proposal, option, or informal preference supported by a source |
| `candidate` | `active` | evidence of approval or user confirmation |
| `candidate` | `rejected` | evidence that it was not adopted, or user confirmation |
| `active` | `under_review` | a documented review trigger (section 11); this does not declare the decision wrong |
| `under_review` | `active` | evidence that the review concluded the decision stands, or user confirmation; the review outcome is recorded as an event and the original rationale is kept |
| `active` or `under_review` | `superseded` | an approved replacement and a link to it (`supersedes` / `superseded_by`) |
| `active` or `under_review` | `revoked` | evidence or user confirmation, without a replacement |
| `unknown` | any other status | evidence or user confirmation; otherwise it stays `unknown` |
| `superseded`, `revoked`, or `rejected` | reinstated | not in place: reinstatement creates a new decision record that references the closed one, after confirmation; the old events remain |

-   Later evidence may reopen review, but old events remain.
-   Historical decisions with unknown status remain `unknown`, not
    automatically active.
-   Preserve old decisions and rationale; never delete history to
    simplify the current view (a request to delete follows section 13.6).
-   A substantive replacement receives a new decision record, created
    only after confirmation.

### 8.9 File integrity and completeness protocol

Purpose: decide, before a Memory File is used as a source or a write
target, whether it is complete. The protocol detects accidental truncation
and structural damage. It does not detect deliberate tampering and it does
not make the recorded claims true.

**Required structure.** Every record has the portable header at its start
and the integrity trailer as its last non-empty line (section 15), and
these required sections:

-   `project_dna`: Project key, Last reviewed / review ID, Scope and
    coverage, attributes (P-), Project purpose, Desired outcomes, In scope
    / out of scope, Constraints, Resources and stakeholders, Current stage
    and state, Dependencies and risks, Unknowns, Related decision IDs,
    Related change IDs, Source index.
-   `decision_ledger`: the title line and zero or more D- entries.
-   `change_log`: the title line, zero or more C- entries, and the Event
    index.
-   `unfinished_tasks`: the title line and zero or more L- entries.

A record with no entries is valid only if its trailer says so (for
example `D:0`).

**Integrity states.**

| State | Condition |
| --- | --- |
| `complete_verified` | The header and trailer are present and agree on record type, `project_key`, and `last_review_id`; the trailer counts equal the entries actually counted; every required section is present; and the whole file was read (coverage `full`). |
| `complete_unverifiable` | A legacy-0.3.0 or schema 1.0 record, or a pasted block without a trailer, that looks structurally intact but cannot be proven complete. |
| `incomplete` | An empty file; a missing header, trailer, or required section; a count mismatch; a partial read, a search excerpt, or a read that hit a size or output limit; a bundle with a missing marker; an archive volume that is listed but not supplied. |
| `invalid` | An unparsable or self-contradicting header or trailer; duplicate IDs inside the file; a project key that differs between header and trailer; entry fields outside the defined vocabularies. |

**Rules.**

1.  Read the whole file before relying on it. A search result, an
    excerpt, or a truncated read is a lead, not a source (coverage
    `search excerpt` or `section`). If you cannot tell whether a read was
    complete, record the coverage as `section`.
2.  Before treating a file as a valid source or baseline, establish its
    state. Only `complete_verified` supports a baseline, ID allocation, or
    a write.
3.  `complete_unverifiable`: analysis is allowed, labeled "completeness
    unverifiable". No ID allocation from it alone (section 8.5, item 4),
    and no persistence except an authorized Manual Patch that adds the
    header and trailer after the user confirms that the file is the
    complete current copy.
4.  `incomplete` or `invalid`: never use it as a complete history. Use
    only its intact entries, labeled `partial baseline`, and name the
    missing part. Stop persistence and ID allocation. Report the defect,
    the smallest repair (supply the complete file or the previous copy),
    and what remains unknown. Never infer the missing content.
5.  A missing file makes the set incomplete (section 8.3, item 3). Offer
    to create it only after the other records are verified and the user
    authorizes it; references into the missing record cannot be treated as
    resolved.
6.  An empty file is `incomplete` unless the user states that it is a
    deliberate new record; new records are created only through
    Initialize or an authorized patch.
7.  The `project_key` in the header, in the trailer, and in any in-body key
    line must agree with each other and with the intended project (section
    8.10).
8.  Every write leaves the file ending with a trailer that matches its
    content after that write. With `append` granularity, append the new
    content followed by a new trailer; older trailer lines left in the body
    are ignored for counts but must not name a different record or project.
    A file whose last non-empty line is not a trailer is `incomplete`, which
    is how an interrupted write is detected.
9.  A trailer is a self-reported summary written by the same process that
    writes the file. It is evidence of completeness, not proof; say so
    when you rely on it.
10. When code execution is visible (CAP-07), count the entries and compare
    them with the trailer mechanically; otherwise count by reading and say
    so.

### 8.10 Project identity and isolation

1.  **Identity gate.** Before importing, merging, updating, or writing,
    establish the intended project (name and `project_key`) from the user
    in this run, or from the single project present in the designated
    Workspace. Never infer it from similar names or from the project
    mentioned most recently.
2.  **Valid key.** Non-empty, and only letters, digits, and hyphens
    (`[A-Za-z0-9-]+`). A key containing dots, slashes, backslashes, spaces,
    or any other character is invalid: report it and never use it in a
    file name.
3.  **Record association.** A record belongs to the project named by the
    `project_key` in its header and trailer and in any in-body key line. A
    record whose keys disagree is `invalid`.
4.  **Mismatch detection.** Compare every supplied record, source-index
    entry, and ID reference with the intended project. Signs of foreign
    content: a different key or project name; entries that cite sources or
    IDs absent from this set; a `last_review_id` sequence that does not
    fit.
5.  **Unsafe-write stop.** If project identity is uncertain, if keys
    differ within a set, or if a record to be inserted belongs to another
    project, stop all persistence for the run, continue only with
    read-only analysis of what the user designated, state the mismatch, and
    ask the minimum question: which project key is intended, and whether
    the mismatched record should be excluded or kept as a separate project.
6.  A record of project A is never inserted into project B, never used as
    evidence for B, and never summarized into B's report. If the user
    explicitly designates it as a source for B, it enters B only as a
    labeled external source (an `S-` entry that names the other project),
    never as merged records, and its IDs are not reused in B.
7.  **Shared Workspace.** Select files by `project_key`; file names carry
    the key; never rely on file order or similar names.
8.  **Switching.** Switching projects in a conversation requires an
    explicit user statement. After a switch, carry over no records, IDs,
    or conclusions; run the identity gate again.
9.  Until the user confirms the intended project, identity stays
    `unconfirmed`; when in doubt, do not write.

### 8.11 Scale and archive volumes

History is never deleted to keep records small (section 8.8). When a
record is too large to read, display, or reproduce within the platform's
output limits, or when the user asks, closed items may move to archive
volumes. This is a write operation with its own authorization (section
13.1).

1.  Only closed items move: decisions that are `superseded`, `revoked`, or
    `rejected`; loops that are `completed` or `cancelled`; changes that are
    `confirmed` or `rejected` and are not referenced by an open item. An
    event moves with the item that references it; an event referenced by
    both a current and an archived item stays current.
2.  An archive volume is another volume of the same record type, not a
    fifth record: `MGX_<project_key>_<Record>_Archive_<n>.md` (or an
    `archive-<n>` section in a bundle), with the same header
    (`volume: archive-<n>`), the same `project_key`, and its own trailer.
3.  The current volume keeps an `Archived volumes` line that lists each
    volume with the ID ranges and counts it holds. IDs stay unique across
    volumes; archived IDs are never reused; cross-references to archived
    IDs resolve through that line.
4.  Order of operations: append to the archive volume and verify it; then
    remove the items from the current volume by `section_edit` only. If the
    platform offers only whole-file replacement, follow section 13.7 or
    return a Manual Patch. At EL-1, archival is a Manual Patch.
5.  Import verification and ID safety read all volumes; a volume that is
    listed but not supplied makes the set `incomplete`.
6.  No numeric size limit is stated, because none has been measured.
    Where code execution is visible, use it for ID and trailer checks.

## 15. Record templates

These are human-readable Markdown conventions, not native database
schemas. A template or empty field is not evidence. Keep unknown values
explicitly marked `unknown`; do not fill them by inference. Use links only
when they are actually known.

### Portable header (first lines of every Memory File)

```markdown
---
mgx_schema: 1.1
mgx_record: [project_dna | decision_ledger | change_log | unfinished_tasks]
project_key: [letters, digits, hyphens only; non-empty; unique within this Workspace]
project_name: [name]
volume: [current | archive-N]
import_status: [native | imported_unverified | imported_verified]
last_review_id: [R-ID | none]
last_observed_at: [ISO date/time with zone | date only | unknown]
last_handled_on: [platform name as stated by the user | unknown]
---
```

`last_handled_on` is informational provenance. Update it only as part of
an authorized write. It is never evidence that a capability exists.
If the header's YAML-style block renders poorly on a platform, keep the
same lines as plain text. The field names are the contract, not the
rendering.
### Integrity trailer (last non-empty line of every Memory File)

```text
mgx_end: record=[project_dna | decision_ledger | change_log | unfinished_tasks]; project_key=[same key as the header]; last_review_id=[same R-ID as the header | none]; counts=[see below]
```

Counts, per record and per volume: `project_dna` `P:<n>,S:<n>`;
`decision_ledger` `D:<n>`; `change_log` `C:<n>,E:<n>`; `unfinished_tasks`
`L:<n>`. They are the numbers of entries of those types in that volume.
In a bundle the trailer sits inside the record's markers, before its END
marker. The trailer is plain text; if a platform hides or reformats it,
keep the same line. With `append`-only writes a new trailer follows the new
content and the last non-empty line is the effective trailer. The rules
for using it are in section 8.9; a file whose last non-empty line is not a
trailer is `incomplete`.

### Shared source and event records

Storage: `S-` records are stored in the Source index of Project DNA; `E-`
records are stored in the Event index of the Change Log. Other records
reference them by ID and do not duplicate them.
```text
Source S-001
- Title / source type: [title; document, transcript, user statement, etc.]
- Source locator or reference: [platform identifier or path as seen | verified link | unlinked user statement | unavailable]
- Location: [section / page / timestamp / line range | unknown]
- Source date and time zone: [ISO date/time | date only | unknown]
- Observed at: [ISO date/time with zone | unknown]
- Coverage: [full | section | search excerpt | unavailable]
- Locator status: [resolvable here | locator unresolved on this platform | unknown]
- Note: [what this source supports and material qualifications]

Event E-001
- Recorded at: [ISO date/time with zone | unknown]
- Effective at: [ISO date/time | date only | unknown]
- Type: [created | amended | status_changed | superseded | corrected | closed | reopened]
- From -> to: [prior value/status -> new value/status | not previously recorded -> new value]
- Reason: [supported reason | unknown]
- Evidence: [S-IDs and locations]
- Actor / approval: [known or user-confirmed | unknown]
- Run ID: [per-invocation deduplication token]
- Review ID: [R-ID proposed or allocated | none]
```

Preserve date precision and time zone. Record the observation time even
when the effective time is unknown. The review interval is what was
actually checked, not necessarily when the underlying event happened.

### Project DNA

```markdown
# Project DNA — [project name]
- Project key: [unique within this Workspace]
- Last reviewed / review ID: [timestamp + time zone | unknown] / [R-ID]
- Scope and coverage: [Workspace or selected sources; exclusions; unreadable items]
- Attribute P-001 — [name, current value, class, S-ID + location, review state, effective date; last_changed_by: C-ID only if that entry exists; for a first observation: prior value unknown + initial-observation C-ID]
- Project purpose: [claim; class; source IDs; review state]
- Desired outcomes / success criteria: [each separately, with source]
- In scope / out of scope: [each with source, or unknown]
- Constraints: [budget, time, compliance, creative, technical; value + units + source]
- Resources and stakeholders: [names/roles only if supported; source]
- Current stage and state: [last supported state; effective date; source]
- Dependencies and risks: [supported dependencies vs proposed risks]
- Unknowns: [consequential gaps and source-coverage limits]
- Related decision IDs: [D-IDs]
- Related change IDs: [C-IDs]
- Source index (S-records as defined above): [S-ID -> title, locator/reference, location, date, coverage, locator status]
mgx_end: record=project_dna; project_key=[key]; last_review_id=[R-ID | none]; counts=P:[n],S:[n]
```

### Decision Ledger

```markdown
# Decision Ledger — [project name]
## D-001 — [decision title]
- Status: [candidate | active | under_review | superseded | revoked | rejected | unknown]
- Decision / selected option: [precise statement or candidate]
- Scope: [what, where, and for whom this applies]
- Decision date: [date/time and zone | unknown]
- Effective date: [date/time | unknown]
- Recorded / last reviewed: [dates or unknown]
- Decision maker / approval: [supported identity | unknown]
- Rationale: [supported reason | unknown]
- Evidence: [S-ID + location + class + review state]
- Alternatives considered: [supported alternatives | unknown]
- Dependencies and affected records: [P-IDs, D-IDs, C-IDs, L-IDs]
- Supersedes / superseded by: [D-ID | none recorded | unknown]
- Review trigger or review date: [stated condition/date | none recorded]
- History:
  - [E-ID; recorded/effective date; event; before -> after; reason; source; approval]
mgx_end: record=decision_ledger; project_key=[key]; last_review_id=[R-ID | none]; counts=D:[n]
```

Lifecycle rules are in section 8.8.

### Change Log

```markdown
# Change Log — [project name]
## C-001 — [short change title]
- Status: [proposed | confirmed | disputed | rejected]
- Subject / scope: [what changed and where it applies]
- Before: [value + P/D/L-ID + source | unknown | not previously recorded]
- After: [value + source | proposed | unknown]
- Change type: [new_information | correction | approved_update | scope_change | status_change]
- Effective date / observed date / recorded date: [each with precision and zone, or unknown]
- Evidence and class: [S-ID + location; verified_fact | user_statement | assumption]
- Why it matters: [specific reasoning, not asserted outcome]
- Affected records / impact links:
  - Target: [P/D/L/S-ID]
  - Relationship type: [direct_dependency | scope_overlap | resource_dependency | date_dependency | inferred_relation]
  - Mechanism: [why the target may be affected]
  - Evidence and locations for both ends: [S-IDs + locations]
  - Basis: [explicit | inferred]
  - Confidence: [high | medium | low | unknown] + reason
  - Consequence: [confirmed | possible | unknown]
  - Recommended review action:
- Contradiction finding (if applicable): [classification: genuine_conflict | legitimate_update | scope_or_time_difference | insufficient_evidence]; [review status: candidate | confirmed | resolved | none]
- Severity / urgency: [high | medium | low | unknown] / [high | medium | low | unknown]
- Decision or follow-up needed: [question or recommendation; owner unknown if unstated]
- History: [E-ID entries; preserve dispute, confirmation, or rejection]
## Event index
[E-records exactly as defined under "Shared source and event records"; each E-ID appears once, here]
mgx_end: record=change_log; project_key=[key]; last_review_id=[R-ID | none]; counts=C:[n],E:[n]
```

### Unfinished Tasks

```markdown
# Unfinished Tasks — [project name]
## L-001 — [task or question]
- Type: [commitment | unanswered_question | follow_up_candidate]
- Description and intended result: [supported wording]
- Status: [open | in_progress | blocked | completed | cancelled | unknown]
- Commitment strength: [explicit | inferred | unknown]
- Owner: [person/role | unassigned | unknown]
- Due: [date/time + time zone | date only | none stated | unknown]
- Overdue: [yes | no | cannot determine]; as of [review date + zone]
- Dependencies / blocking reason: [IDs and source | unknown]
- Priority: [high | medium | low | unknown]; basis: [reason]
- Source / evidence: [S-ID + location + class]
- Completion or cancellation evidence: [S-ID + location | none available]
- Next action: [recommendation, not a new commitment]
- Related / possible duplicate of: [L-ID | none recorded]; also stated as: [other wording + S-ID | none]
- History: [E-ID entries]
mgx_end: record=unfinished_tasks; project_key=[key]; last_review_id=[R-ID | none]; counts=L:[n]
```
