# PHASE 50 — ROUTE 4 — G0a ENUMERATION OF THE ADOPTED TWO-PROCESS DESIGN

## What the architecture specifies. Not what it would need to specify.

Recorded 2026-11-27 local (America/Jamaica, UTC−05:00) / 2026-11-27 UTC, per
agreement v8 §0.1's dating convention.

**Authorises nothing.** No tooling acquired or installed, nothing executed, no
provider assessed or contacted, no acquisition, no D1/D2 access, no hypothesis
generation. No mechanism selected, no F8 scope determined, no F8 path matrix
constructed, no allowlist declared, and no gate advanced.

**Status language, applied throughout.** *Requirement defined* does not mean
*implemented*. *Implementation verified* does not mean *operationally tested*.
*Operational test passed* does not mean *the gate passed*. **Settling an open
item is not passing a gate.** No wording here may be read as F8 satisfied, C9
satisfied, G0a closed, or acquisition authorised.

**Why this document exists, and why it is thin.** Register v3 §5.7 requires
every process in the acquisition path to be enumerated **before** coverage can
be assessed per process and per write path. That enumeration was performed for
the **three-process candidate**, which was then rejected. The design adopted
for review on 2026-11-25 has never been enumerated. **This document's
thinness is the finding, not a defect in it.** Where the architecture
specifies nothing, this records that it specifies nothing rather than
completing it.

---

## 0.1 NAMING — THE LABELS ARE NOT INTERCHANGEABLE

**[R] `inspector` and `consumer` refer exclusively to the adopted two-process
design under review.**

**[R] `P1`, `P2` and `P3` refer exclusively to the rejected three-process
candidate** enumerated at §2 of `…G0A_PROCESS_ENUMERATION.md`.

**[R] No capability, property or conclusion transfers between the two label
sets, even where responsibilities appear similar.** The hazard is concrete:
the comparison table at that document's §1 uses **`P1`** for both designs with
**opposite** write-capability entries — *Present* under two processes,
*Absent by design* under three. A reader meeting `P1` in the rejected
enumeration and again in a two-process discussion would be carrying one label
across incompatible architectures. This document therefore never uses the
`P` labels for the adopted design.

## 0.2 CROSS-REFERENCE CONVENTION

Every reference to another document names it — `agreement v8 §7.6`,
`register v3 §4.3`. A bare `§N` is a section of **this** document. Inside a
block quotation a bare `§N` is the quoted document's own cross-reference and
is left verbatim.

## 0.3 THE DISTINCTION THIS DOCUMENT TURNS ON

**[R] CAPABILITY IS AN ARCHITECTURAL PROPERTY. PERMISSION IS AN
INDEPENDENTLY DECLARED CONTROL. ONE CANNOT SUBSTITUTE FOR THE OTHER.**

This document enumerates **capability**: what each process can hold, reach and
write. It does **not** declare which artifacts are permitted on which paths.
Agreement v8 §7.6 requires that allowlist to be **declared independently and
never inferred** from what the architecture happens to write or from what a
mechanism happens to observe. Declaring it here would satisfy the
independent-declaration requirement **in the wrong document**: the declaration
belongs in the designated independent control process, not in an architecture
enumeration.

---

## 1. WHAT THE DOCUMENTS ESTABLISH, SUPPORT, AND MERELY SUGGEST

### 1.1 [V] Established by agreement v8 §7.6, which is G0-approved

| # | Established |
|---|---|
| 1 | **The inspector process holds the transport and the raw response** and exposes *"only its closed result type"* to the hypothesis-generation process |
| 2 | **Exactly two channels cross the boundary, declared exhaustively.** Channel 1, the result channel, inspector → consumer, unidirectional, carrying the closed result type only, on agreement v8 §7.8's permitted fields. Channel 2, the accepted dataset, **inspector writes, consumer reads**, carrying *"only a payload that passed C5 and C6"*, on agreement v8 §10.5's summary and dataset |
| 3 | **The inspector writes the accepted dataset.** This is channel 2's declared direction, not an inference |
| 4 | **An audit requirement exists concerning the inspector's observed write set.** Agreement v8 §7.6's gate test (iii) reads *"The inspector's **observed** write set is confined to the declared allowlist, audited at the filesystem-call level"*. The clause establishes the **requirement**; it does not establish that a complete write set has been demonstrated, enumerated or observed |
| 5 | **The consumer is the hypothesis-generation process**, and *"cannot import the inspector or access its underlying observations"* (agreement v8 §7.6 item 4) |
| 6 | **Process-level isolation is the declared default architecture**, in the exact terms of item 1 above and no broader |

### 1.2 [V] Established by the decision record of 2026-11-25

**The two-process design is ADOPTED FOR REVIEW.** Adoption is not approval and
discharges none of its requirements.

### 1.3 [A] Supported, with its original context retained

**The inspector has durable-write capability.** The support is one row of the
comparison table at `…G0A_PROCESS_ENUMERATION.md` §1: *"P1 durable write
capability — Two processes: **Present**; Three processes: **Absent by
design**"*.

**[R] That row is retained at its original scope and is not enlarged.** It
establishes the **presence of capability** under the two-process design, in a
table whose purpose was to contrast the two candidates. It says nothing about
**which** artifacts the inspector may write, nothing about which it does
write, and nothing about permission. Item 3 of §1.1 independently establishes
that it writes the accepted dataset; the comparison row adds only that the
capability is not structurally absent as it would have been under three
processes.

**[A] AND THE ROW'S SUBJECT IS ITSELF AN INFERENCE, which is why this stays
`[A]` and is not upgraded.** The row is labelled **`P1`** durable write
capability, in a table whose two-process column describes a design for which
**no process called `P1` is defined anywhere**. Searched for this document:
`…G0A_PROCESS_ENUMERATION.md` uses the word *inspector* in exactly one place,
where it quotes agreement v8 §7.6's channel declaration, and **no document
maps that table's two-process `P1` to the adopted design's inspector.**

So the evidence supports *a durable-write capability present in the
two-process candidate*. **The identification of that capability with the
inspector is an inference**, and it is the §0.1 naming hazard appearing inside
the very row §0.1 cites. It is **not** upgraded to `[V]` because the mapping
seems natural. If a mapping is declared somewhere not found by that search,
citing it would settle this; until then the dependency stands.

### 1.4 [A] Inference, declared as inference

**"The inspector acquires, validates and persists."** Decomposed, because the
three parts do not have the same evidential standing:

| Part | Standing |
|---|---|
| **Acquires** — holds the transport and the raw response | **[V] Declared**, agreement v8 §7.6 |
| **Persists** — writes the accepted dataset | **[V] Declared**, agreement v8 §7.6 channel 2 |
| **Validates** — runs C5 and C6 | **[A] INFERRED.** No clause assigns C5 or C6 to the inspector. Channel 2's content condition requires the payload to have *"passed C5 and C6"* before it crosses, which constrains **when** the channel opens rather than **which process** ran the checks. The rejected design assigned them to its `P1`, and that assignment belongs to the rejected design |

**[R] A correction to the record.** An earlier statement of mine described the
whole role — acquires, validates and persists — as an inference from the
channel descriptions. That **understated** two thirds of it: acquisition and
persistence are declared in a G0-approved clause. Only the validation
assignment is inferred. The error was in the direction of too little
confidence rather than too much, and is corrected here for the same reason as
any other: the record should say what the evidence says.

---

## 2. THE INSPECTOR

| Property | Status |
|---|---|
| **Role** | Holds the transport and the raw response **[V]**; writes the accepted dataset **[V]**; runs C5 and C6 **[A]**, see §1.4 |
| **Transport access** | **Yes [V]**. Agreement v8 §7.6 names it as the process that holds the transport |
| **Holds raw provider payload** | **Yes [V]** |
| **Durable-write capability** | **Present [A]**, per §1.3, at that row's original scope |
| **Write operations it can perform** | **[O] NOT ESTABLISHED.** Agreement v8 §7.6 enumerates the operations a write-set audit must *observe* — file creation, open-for-write, write, rename or move, truncate, delete, directory creation and memory-mapped writes — which is the **audit's scope**, not a statement of what the inspector performs. No clause enumerates the inspector's own write operations |
| **Artifact classes identified by existing evidence** | The **accepted dataset and summary** of agreement v8 §10.5, via channel 2 **[V]**. The **durable inspection record** of agreement v8 §7.8 **[V] as an artifact that exists**, with its writer unresolved — see §6.3 |
| **What remains unknown about its write surface** | **[O]** Whether it writes anything else at all; what it writes on each non-admission outcome; whether temporary or partial files exist at any stage; whether the agreement v8 §7.8 record is its write |
| **Can it create child processes?** | **[O] UNRESOLVED — see §6.1(a).** The agreement's disjunction is **inspector-specific**. Not decided here |
| **Exposes to the consumer** | Only the closed result type **[V]**, over channel 1 |

### 2.1 A second artifact-producing class, separate from write capability

**[V] The class, in agreement v8 §7.6's own words:** *"Core dumps, crash
reporters, and swap or pagefile writes are not filesystem calls the inspector
makes, so test (iii) does not catch them. An in-memory quarantine is therefore
**not** a guarantee of non-persistence."* Its mitigation — disable core dumps
and crash reporting for the inspector, or declare the exposure — is marked
**[O]** there as a G0a item to settle, and is the residual agreement v8 §14.12
carries.

**[R] Two mechanisms, kept apart, because conflating them loses F8's subject.**

| | The inspector's explicit write capability | OS-mediated and externally initiated effects |
|---|---|---|
| **What acts** | The inspector, by filesystem call | The operating system, a crash reporter, or another external agent |
| **Enumerated at** | §2's table | This section |
| **Within C9 test (iii)'s reach?** | **Yes** — it audits filesystem calls the inspector makes | **No**, by agreement v8 §7.6's own statement |
| **Could it leave a durable artifact containing raw payload?** | **Possible exposure** — it holds the raw payload and has write capability. Not an established occurrence | **Possible exposure** — the agreement identifies these as persistence routes outside the inspector's filesystem calls. **The quoted wording does not establish that any such artifact is in fact produced** |

**[R] Being outside test (iii)'s reach does not make the resulting artifacts
irrelevant.** Register v3 §4.2 states F8's criterion as *creates, modifies or
leaves behind no prohibited durable artifact* — **a property of artifacts, not
of write calls.** A core dump holding raw payload is an artifact left behind
whether or not the inspector called `write`. The earlier draft of this section
described this class as *"an architectural property of the inspector, not a
write path"*, which was accurate about the mechanism and misleading about the
consequence: it read as though the class were outside F8's concern because it
is outside C9's.

**[O] Whether F8's formal scope includes this class is a SCOPE RULING, owed at
step 5 of the approved work order and NOT made here.** What this section
establishes is that **the agreement identifies a class of potential
artifact-producing effects**, that the class is **distinct** from the
inspector's write capability, and that the distinction must survive into the
F8 matrix rather than being absorbed into it.

**[R] A documented risk is not an observed artifact.** Nothing here records
that a core dump, a crash report or a pagefile write containing raw payload
has occurred, or would occur, on the target. Agreement v8 §7.6 identifies the
routes; the target has never been exercised; and the distinction between a
documented exposure and an observed artifact is kept because collapsing it
would make a risk read as a finding.

---

## 3. THE CONSUMER

| Property | Status |
|---|---|
| **Role** | The hypothesis-generation process **[V]** |
| **Transport access** | **[O] NOT DECLARED** for this design. The rejected candidate's `P3` had none, and that is a property of the rejected candidate |
| **Receives** | The closed result over channel 1 **[V]**; the accepted dataset by reading it over channel 2 **[V]** |
| **Can it reach raw observations?** | **Prohibited [V]** — agreement v8 §7.6 item 4: it *"cannot import the inspector or access its underlying observations"*, with item 8's indirect routes expressly in scope |
| **Durable-write capability** | **[O] NOT ESTABLISHED.** Channel 2 declares the consumer **reads**. No clause states whether it can write, or where |
| **Artifact classes identified by existing evidence** | **[O] None identified** |
| **Can it create child processes?** | **[O] UNRESOLVED, and NOT covered by the agreement's inspector disjunction — see §6.1(b)** |
| **Gate tests that apply to it** | Agreement v8 §7.6 tests (i) and (ii) — module graph, and enumerated external references each mapping to a declared channel **[V]** |

### 3.1 [O] Its membership of the acquisition path is UNRESOLVED

**[R] Two things must not be conflated, and this document decides neither.**

**The consumer is unquestionably part of the adopted two-process
architecture**, and it is relevant to the channel enumeration at §5 and to the
C9 analysis: tests (i) and (ii) are tests *of the consumer*.

**Whether it is formally part of the acquisition path for register v3 §5.7's
and F8's purposes is NOT established.** The arguments run both ways. It reads
only what has already been admitted, which places it downstream of
acquisition. But agreement v8 §7.6 makes it the subject of two of the four C9
gate tests, which places it inside the control boundary.

**[R] The consequence, stated so it cannot be absorbed silently.** This
question decides whether **F8's eventual path matrix has a process dimension
of one or of two.** It must be ruled on before that matrix is constructed, and
it must not be settled by whichever number the matrix happens to be built
with.

---

## 4. DATA FLOW

**[R] What this table is.** The two-process counterpart of the three-process
table at `…G0A_PROCESS_ENUMERATION.md` §3. Each cell carries its own evidence
class. **An empty or `[O]` cell means the architecture does not say.**

| Location | Raw payload | Closed result | Accepted dataset |
|---|---|---|---|
| Provider → inspector | **yes [V]** | — | — |
| Inspector memory | **yes [V]** | **[A]** — agreement v8 §7.6 item 1 says the inspector *returns* a closed result type; return is not a residency declaration | **[A]** implied by its writing it; not separately declared, and carrying no simultaneous-residency claim |
| Inspector → consumer, channel 1 | **no [V]** | **yes [V]** | — |
| Inspector → durable, channel 2 | **no [V]** | — | **yes, on pass only [V]** |
| Durable storage, other than channel 2 | **[O] NOT ESTABLISHED** | **not classified here — see note A below** | — |
| Consumer memory | **no [V]** | **yes [V]** | **yes [V]** |

**[V] [O] NOTE A — THE §7.8 DURABLE INSPECTION RECORD IS DELIBERATELY NOT
PLACED IN A DATA-CLASS COLUMN.** An earlier draft of this table carried the
record in the **Closed result** column of the durable-storage row. A cell in
that position asserts that the closed-result data class reaches durable
storage by a route other than channel 2, and that assertion needs to know how
the record stands to channel 1's closed result. §6.7 does not establish that.
**A table cell is an assertion.** The statements the architecture supports are
kept separate here and are not combined into one:

- **The record exists, and its format is locked: `[V]`.** Agreement v8 §7.8.
- **Its writer: `[O]`.** Not declared in the adopted architecture. See §6.3.
- **Whether it is the same logical result as channel 1's closed result, or a
  separate artifact sharing only a field vocabulary: `[O]`.** See §6.7, which
  sets out both readings and settles neither.
- **Whether it belongs in the closed-result column: `[O]`.** Withheld here,
  and **not denied**. The reason is the paragraph immediately below.

**[R] WHAT IS OPEN HERE IS THE RELATIONSHIP, NOT THE DATA CLASS.** An earlier
draft of this note blurred the two, and the distinction carries weight. §6.7
leaves open how the record stands to channel 1's result. It does **not**
establish that the record's data class is unknowable, and it does not
establish that the record is something other than a closed result: **a
separate artifact may perfectly well represent a closed result.** The shared
field vocabulary does not show that it does, and the unresolved identity
question does not show that it does not. So this table withholds the
placement rather than ruling it out — **the record is unplaced because its
relationship to the table's existing data classes is unestablished, not
because its data class has been found to be unknown.**

**[R] Why it is given no row of its own either.** A row in this table is a
location, and each cell answers *which data class is present there*. The
record's relationship to the table's existing data classes is the unresolved
part, so a row for it would need its only informative cell left blank. It is
recorded here, outside the table's geometry, until §6.7 is resolved.

**[R] WHAT THE "INSPECTOR MEMORY" ROW CLAIMS, AND WHAT IT DOES NOT.** The row
label is a residency claim, and the architecture supports one for the raw
payload only: agreement v8 §7.6 states the inspector **holds** the transport
and the raw response. For the other two classes it does not.

- **Closed result — `[A]`, downgraded from `[V]`.** §7.6 item 1 establishes
  that the inspector **returns** a closed result type, and §2 records the
  exposure itself at `[V]`. Return and exposure establish production, not
  representation: the agreement specifies neither how the result is held nor
  how it is transferred, so a memory-residency reading of that cell outruns
  the clause. An earlier draft of this document recorded the cell as `[V]` on
  this clause. That was an over-claim of mine, corrected here.
- **Accepted dataset — `[A]`, and narrower than it may read.** Writing the
  dataset implies access to its contents, and that is the whole of the
  inference. It does **not** imply that the dataset is resident in the
  inspector's memory in its entirety at one moment: a streaming or chunked
  representation is neither ruled out nor ruled in by anything in the
  architecture.

**[R] The row label is kept as it stands.** Broadening it to *what the
inspector produces or exposes* would make the closed-result cell `[V]` by
relabelling rather than by evidence, and would change the meaning of the
raw-payload cell, which is a genuine residency finding. The table's own design
answers this instead: the label names the question, and each cell carries its
own evidence class.

**[R] A COLUMN HAS BEEN REMOVED, and its removal is a correction.** An earlier
draft of this table carried a **"Validated payload"** column. *Validated
payload* is the **rejected** design's data class — the content of the third
channel its §4 found it would need, carrying validated market payload between
`P1` and `P2`. **The adopted design declares no such class**: agreement v8
§7.6 names the raw response, the closed result type and the accepted dataset,
and nothing between them. Carrying that column into this table was exactly the
cross-architecture transfer §0.1 prohibits, performed by me in the document
written to prevent it.

**[O] What its removal leaves open.** The adopted design declares **no data
class between the raw payload and the accepted dataset**, so the
representation of the payload after C5 and C6 pass but before it is written is
unspecified. That is a gap in the architecture, not a gap in this table.

**[R] The accepted dataset's validation status is NOT unknown.** Agreement v8
§7.6 states channel 2's content condition — *"only a payload that passed C5
and C6"*. What is unresolved is **where** validation occurs (§6.5) and how any
intermediate representation is held, not whether the dataset that reaches
durable storage has passed.

**[R] The table enumerates channels and explicit writes only.** The
OS-mediated and externally initiated class at §2.1 produces durable artifacts
by no channel and by no call of the inspector's, so it appears in **no row
above**. Its absence from this table is a property of the table, not evidence
that the class is empty.

**[R] Why the cells that remain `[O]` are `[O]`.** Both sit in the **"Durable
storage, other than channel 2"** row: whether raw payload can reach durable
storage by any route other than channel 2, and — since correction 13 — the
closed-result cell, held open at note A because the relationship between
agreement v8 §7.8's record and channel 1's closed result is unestablished.
The writer question that cell formerly carried now lives at note A and §6.3,
where it is a statement rather than a cell. The rejected design's table could
state what `P1` held and what crossed to `P2` because **that document's §2**
enumerated both processes and their interface. The adopted design has no such
enumeration — which is what this document exists to record. Filling those
cells from the rejected table would be exactly the transfer §0.1 prohibits.

**[A] This paragraph previously read "why FOUR cells … are `[O]` here".** The
count was accurate before the *"Validated payload"* column was removed and
before the inspector-memory closed-result cell was reclassified out of `[O]`
— first to `[V]`, and now to `[A]`. Those changes left the sentence describing
a table that no longer exists. **A count introduced by one
correction and invalidated by another in the same pass**, and then outlived by
a third. Recorded because it is the stale-figure class this project keeps
finding, and because catching it is worth less than not writing counts that
depend on a table's shape.

---

## 5. CHANNELS — THE ONE SECTION ANCHORED IN A G0-APPROVED CLAUSE

**[V] Exactly two, declared exhaustively by agreement v8 §7.6**, quoted:

| # | Channel | Direction | Content | Schema |
|---|---|---|---|---|
| 1 | **Result channel** | inspector → consumer, unidirectional | the closed result type only | §7.8's permitted fields |
| 2 | **Accepted dataset** | inspector writes, consumer reads | only a payload that passed C5 and C6 | §10.5's summary and dataset |

**[V] The two-channel declaration remains in force.**
`…G0A_PROCESS_ENUMERATION.md` §4 found that the three-process candidate
required a **third** channel carrying validated payload between processes, and
that adopting it would therefore have required an amendment to a G0-approved
agreement. That candidate was rejected, so **agreement v8 §7.6's global
two-channel count stands unamended.** That is the whole of what the evidence
establishes, and it is enough; no claim is made here about which design the
clause was originally drafted for.

**[V] Channel 1 is safe because of the type, not the transport.** Agreement v8
§7.6: the closed result type *"has no member capable of carrying a raw
observation, so nothing raw can traverse channel 1 even if its transport were
a shared memory segment."* **[O]** The transport is required to be *named in
the architecture* so that an undeclared one is distinguishable; **this design
names none.**

---

## 6. OPEN ITEMS CARRIED FORWARD — NOT RESOLVED HERE

### 6.1 [O] Child-process creation — TWO SEPARATE QUESTIONS

**[R] The agreement's disjunction is inspector-specific, and does not reach
the consumer.** An earlier draft of this section asked whether *either*
process can create children under one heading, which would let a reader take
the agreement's inspector-specific alternative as resolving both. It does not.

#### 6.1(a) [O] May the inspector create child processes?

Agreement v8 §7.6 offers a disjunction, quoted: *"Either the audit follows
children, or the architecture **prohibits the inspector spawning them**, which
is simpler and statically checkable."*

`…G0A_FINDING_WRITE_SET_MECHANISM.md` §8 already carries this as an
**unverified hypothesis**, recording that *statically checkable is not
statically checked*, that no acquisition path exists yet to check, and that a
compiled dependency could spawn a helper without appearing in Python source.
**Not decided here, and not decided twice.**

#### 6.1(b) [O] May the consumer create child processes?

**[O] No clause addresses this at all.** The disjunction at 6.1(a) names the
inspector and nothing else, so it supplies neither an alternative nor a
prohibition for the consumer. Agreement v8 §7.6's tests (i) and (ii) examine
the consumer's module graph and its enumerated external references; **neither
is a statement about process creation.** This is a distinct unresolved
question with no clause behind it, not a corollary of 6.1(a).

#### 6.1(c) [R] The consequence for any coverage assessment

A process set is not closed while a member may create members. **Until 6.1(a)
and 6.1(b) are both resolved, the process count is a floor rather than a
total.**

**[R] A floor for WHICH boundary is itself unsettled.** The count is a floor
*for the relevant coverage boundary*, and that boundary's membership is open
at §6.2. A process created by the **consumer** would not automatically belong
to the acquisition path — it would inherit whatever answer §6.2 receives about
the consumer itself. So 6.1 and 6.2 compound: one asks whether the set can
grow, the other asks what the set is a set *of*. Register v3 §5.7 requires
both settled before coverage is assessed.

### 6.2 [O] Is the consumer part of the acquisition path for register v3 §5.7 and F8 coverage?

Carried from §3.1. Decides F8's process dimension.

### 6.3 [O] Who writes agreement v8 §7.8's durable inspection record

**[V] The record exists and its format is locked.** Agreement v8 §7.8
enumerates its **ten** permitted fields — control, run identifier, inspection
time, inspection scope, verdict, breach indication, breach type, breach
magnitude, breach count, abort status — and its prohibited representations,
and states that *"the record format is locked before acquisition, not
improvised after an incident."* **Counted from the source table**, after an
earlier draft of this document said eleven in two places.

**[V] It is a write that occurs on a rejection path.** Its fields include
verdict, breach indication, breach type, breach magnitude and abort status.

**[O] Its writer in the adopted architecture is NOT DECLARED.** The rejected
design routed it over its channel 1 to *"P2/record"*. The inspector is a
plausible writer under two processes, and **that is an inference, not a
declaration, and is not made here.**

**[R] Why this must be resolved before the F8 matrix, not during it.** This
record is the first and most obvious candidate for a **permitted** write on a
reject path. If its ownership were settled by assumption inside the matrix,
an architectural inference would have become an F8 allowance — the matrix
would be declaring its own permission, which is the self-certifying shape
agreement v8 §7.6 forbids and register v3 §4.2 names.

### 6.4 [O] The inspector's transport is not named

Agreement v8 §7.6 requires it to be named in the architecture so an undeclared
transport is distinguishable from the declared one. This design names none.

### 6.5 [O] The validation assignment

Per §1.4: no clause assigns C5 and C6 to the inspector. Inferred, not
declared.

### 6.6 [O] The consumer's write capability and surface

Per §3: channel 2 declares it reads. Nothing declares whether, or where, it
writes.

### 6.7 [O] The relationship between channel 1's result and §7.8's durable record

**[V] Both reference agreement v8 §7.8.** Channel 1's schema is *"§7.8's
permitted fields"* (§5). The **durable inspection record** of agreement v8
§7.8 carries the same **ten**-field vocabulary (§6.3).

**[O] Whether they are one artifact or two is NOT established.** Two readings
are open, and the agreement settles neither:

1. the channel-1 result and the durable record are **two representations of
   the same logical result**, one transferred and one committed; or
2. the durable record is a **separate artifact with its own creation and
   persistence route**, sharing only a field vocabulary.

**[R] The shared §7.8 reference does not decide it.** Agreement v8 §7.8
distinguishes *operational inspection* from the *durable inspection record* —
two things with one permitted-field list between them. A shared schema is not
an identity claim, and this document makes none.

**[R] Why it matters downstream.** Under reading 1 the record's write is
derivative of a transfer already declared; under reading 2 it is an
independent write with its own path and its own moment. Those are different
entries in F8's eventual matrix, and §6.3 cannot be resolved without this.

---

## 7. WHAT THIS DOCUMENT DOES NOT DO

- It does **not** declare an allowlist. Capability is enumerated; permission
  is not. See §0.3.
- It does **not** determine F8's formal scope, and does not resolve the empty
  return, the off-grid rejection and suspension, or C7's artifact-integrity
  failure. Those are step 5 of the approved work order, the next step after
  this document's review, and each needs an explicit scope ruling rather than
  an accidental consequence of wording.
- It does **not** construct F8's execution-path matrix, and does not fix its
  process dimension at one or two.
- It does **not** assess any mechanism's coverage. Register v3 §5.7's ordering
  places that after the process set is fixed, and §6.1 shows it is not yet
  closed.
- It does **not** separate or merge F8 and C9. **[R]** Their separation under
  register v3 §4.3 survives the two-process design, but its justification now
  rests on **different assurance objectives and different evidence** rather
  than on process separation: C9 asks whether the specified execution paths
  are correctly observed and handled; F8 asks whether the complete declared
  write set is observed and whether the resulting artifacts satisfy the
  independent baseline-relative comparison. Sharing a process does not make
  those objectives interchangeable. **[R] That justification is the whole of
  the claim.** Nothing here asserts that every F8/C9 boundary question is
  settled, and the separation stands on those differing objectives and
  evidence rather than on any boundary this document has drawn.
- It does **not** approve the two-process design. It remains **adopted for
  review**.
- It does **not** advance G0a.

---

## 8. PROVENANCE

**[V] Every clause cited here was read at its source for this document**, not
recalled. Where a document is silent, that silence is recorded as `[O]`
rather than filled.

**Sources.** Agreement v8 §0.1, §7.6, §7.8, §10.5, §14.12; register v3 §4.2,
§4.3, §5.7;
`…G0A_PROCESS_ENUMERATION.md` §§1–4, 9 and 10;
`…G0A_DECISION_ISOLATION_SEARCH_CLOSED.md`;
`…G0A_FINDING_WRITE_SET_MECHANISM.md` §8.

**[R] Measurements of this file are drafting-environment measurements**,
reported and not independently verified, on the same footing as
`…G0A_FINDING_WRITE_SET_MECHANISM.md` §12.3 sets for itself.

**[A] Corrections recorded so the reasoning is auditable.** All were made
before this document was frozen, each on a finding of the CEO's unless marked
otherwise, all dated 2026-11-27 local / 2026-11-27 UTC.

1. §1.4 — an earlier statement of mine understated the evidential standing of
   the inspector's role, describing as inference two parts that agreement v8
   §7.6 declares. **Found by me while drafting.**
2. §2.1 — originally called the core-dump class *"an architectural property of
   the inspector, not a write path"*. Accurate about the mechanism, misleading
   about the consequence: it read as though the class were outside F8's
   concern because it is outside C9's, when F8's criterion is about artifacts
   rather than write calls. Reframed as a second class of artifact-producing
   mechanism, kept separate from write capability.
3. **Four defects reached the CEO in a paste that did not match this file**,
   because an edit script reported three substitutions applied and then exited
   on a fourth that failed, discarding all three before writing. Line 80's
   missing qualifier, two bare `§7.8` references at the inspector's
   write-surface row and the data-flow table, and §2.1's heading split across
   two `###` lines. All four violated §0.2 or produced malformed structure.
   Corrected, and the verification practice changed: a write is now confirmed
   by reading the file back, never by the editor's own report.
4. §6.1 asked whether *either* process may create children under one heading.
   Agreement v8 §7.6's disjunction is **inspector-specific**. Split into
   6.1(a), 6.1(b) and 6.1(c), with the consumer recorded as having no clause
   behind it at all.
5. §6.1's floor statement did not say **which** boundary it is a floor for.
   Qualified: a floor for the relevant coverage boundary, whose membership is
   itself open at §6.2, and a consumer-created process would not automatically
   join the acquisition path.
6. §2.1's table answered *"Can it leave a durable artifact containing raw
   payload?"* with **Yes** in both columns. The agreement identifies
   persistence **routes**; the quoted wording does not establish that any such
   artifact is produced. Both entries are now **possible exposure**, and a
   paragraph separates a documented risk from an observed artifact.
7. §1.3 — the comparison row supporting the inspector's write capability is
   labelled **`P1`**, and **no document maps that table's two-process `P1` to
   the inspector**. Searched for this correction. The capability is established
   for the two-process candidate; its identification with the inspector is an
   inference, and the classification stays `[A]`.
8. §4's data-flow table carried a **"Validated payload"** column — the
   rejected design's data class, imported into the table written to prevent
   exactly that transfer. Removed, with the gap it exposes recorded: the
   adopted design declares no data class between the raw payload and the
   accepted dataset.
9. §6.7 added. Channel 1's schema and §7.8's durable record share a
   permitted-field list, and whether they are one artifact or two is not
   established. A shared schema is not an identity claim.
10. Wording tightened at §0.3 (the allowlist belongs in the designated
   independent control process, with no role claim the clause does not make),
   §1.1 item 4 (an audit **requirement** exists; no complete write set has
   been demonstrated), §5 (the two-channel declaration remains in force,
   without claiming which design it was drafted for) and §7 (the F8/C9
   separation rests on differing objectives and evidence, and no boundary
   question is asserted settled).

**[A] Two further corrections, both found by me while preparing the review
paste of the sections above, and both the stale-figure class:**

11. §4's closing paragraph read *"why **four** cells … are `[O]` here"*. The
   count was accurate until correction 8 removed the *"Validated payload"*
   column and the closed-result cell was upgraded to `[V]` **in the same
   pass**, leaving two. The paragraph now names the **row** the open cells sit
   in rather than a number, because a count that depends on a table's shape
   goes stale the moment the table changes.
12. §6.3 and §6.7 both described agreement v8 §7.8's durable record as having
   **eleven** permitted fields. **Counted from the source table: there are
   ten** — control, run identifier, inspection time, inspection scope,
   verdict, breach indication, breach type, breach magnitude, breach count,
   abort status. A miscount of a table that was open in front of me, repeated
   in a second section because the second cited the first rather than the
   source.

**[R] What items 11 and 12 say about this document's reliability.** Both were
introduced by the corrections of 2026-11-27 and both were caught by reading
the text aloud for the paste rather than by any scan. **Counts and figures in
this document should be treated as the least reliable class of statement in
it** — every one depends on something that can change, and three have now gone
stale or been miscounted. The `[V]`, `[A]` and `[O]` classifications rest on
clause text and are a different matter; the numbers do not.

**[A] Further corrections, on the CEO's review of 2026-11-27 of all five
review parts:**

13. §4 placed agreement v8 §7.8's durable inspection record in the table's
   **Closed result** column while §6.7 withheld exactly that conclusion — the
   table asserted by position what the prose declined to assert in words. The
   record's existence, its writer and its relationship to channel 1's result
   are now separate statements, outside the data-class columns, at note A.
   **A cell is an assertion** is the general form of the defect. The change
   also invalidated §4's own paragraph on which cells remain `[O]`, which had
   named the writer question as one of them; that paragraph was repaired in
   the same pass, caught by reading the section back from the file rather than
   by any scan. **At the time this entry was written, it was the third time a
   correction in this document had left a neighbouring sentence stale.**
   Correction 16 later made it the fourth; the ordinal here is historical and
   is not the current total.
14. §4's inspector-memory **closed-result** cell was `[V]` on agreement v8
   §7.6 item 1. The clause says the inspector *returns* a closed result type,
   which establishes production and exposure, not residency or
   representation. Downgraded to `[A]`. The accepted-dataset cell, already
   `[A]`, now also records that the inference reaches access to the contents
   and not simultaneous residency, leaving streaming and chunked
   representations open. **Item 1 of this list was a correction in the
   opposite direction** — an understatement of evidential standing — and both
   came from reading a clause as saying slightly more or less than it says.
15. **The five review parts were pasted from three different saved versions of
   this file.** Parts 1 (`E07D3674…`, 528 lines), 3 (`356E69B0…`, 540 lines)
   and 5 (`0172DA2F…`, 568 lines) were each read from the file at the moment
   of their paste, while corrections were still being applied between pastes.
   Each paste was accurate to the file as it then stood and none misreported
   its own hash, but **the review as a whole was not against one snapshot**,
   and the CEO consequently reviewed a §6.7 reading *"eleven-field
   vocabulary"* that the saved file no longer contained.
16. **Note A made the open question broader than the evidence supports.** It
   said the record's *data class* is what §6.7 leaves open. §6.7 leaves open
   the record's **relationship** to channel 1's closed result — not the same
   thing, because a separate artifact may still represent a closed result. The
   note had turned an unresolved relationship into an unknowable
   classification, which **withholds more than the clause warrants**. Note A
   now withholds the placement without denying it, and §4's open-cell
   paragraph and item 13's wording were repaired with it. Found by the CEO.
17. **The §4 review paste of 2026-11-27 was word-identical to the file and
   not byte-identical to it.** Two paragraphs — note A's opening and §4's
   closing stale-count paragraph — carried line breaks in different places
   from the saved text, because that paste was assembled from a full read of
   the section taken before the last reflow plus the reflow applied by hand,
   rather than from one read after the last write. No word, classification or
   figure differed, and the rendered markdown is identical. **Found by me, on
   the next edit, when a replacement anchored on the pasted wording failed to
   match the file.** Recorded because it is item 15's lesson broken in the
   same round that stated it, and because the failed match is the only reason
   it was noticed: had the edit not needed those lines, the divergence would
   have stood.

18. **Two defects found on the full read before freezing, both citation
   defects, both mine, neither in a passage under review this round.**
   **(a)** §2.1 said the F8 scope ruling is *"owed at step 3 of the approved
   work order"*. In the approved order, step 3 records process roles,
   capabilities, data held, channels and data flows; **F8 scope determination
   is step 5**. Corrected, and §7's reference to the same ruling now names
   step 5 rather than only calling it next. **(b)** §8's own **Sources** list
   named agreement v8 **§6.4, §14.13 and §14.14**, none of which this
   document cites anywhere. §8 opens by claiming every clause cited here was
   read at its source; listing clauses the body never uses **inflates the
   evidential base in the one section whose job is to state it exactly.** The
   three were removed. §14.14 and §6.4 belong to
   `…G0A_FINDING_WRITE_SET_MECHANISM.md`'s source set, carried across by me
   when this document's §8 was drafted from that one's.

**[R] Item 18 is the argument for the full read.** Neither defect sat in a
passage anyone had looked at this round: one was in §2.1, accepted two rounds
earlier, and the other was in §8's opening paragraph, which no correction had
touched since the document's first draft. **Reviewing the sections under
correction would not have found either.** A miscited step number is the kind
of error that propagates into the next document's ordering, and an inflated
source list is the kind that makes a thin evidential base read as a broad one
— the precise failure this document was written to avoid.

**[R] Items 14 and 16 are the same error with opposite signs.** Item 14 read a
clause as establishing more than it says; item 16 read a silence as
establishing more than it withholds. **A failure to establish a state is never
read as the benign state — and it is not read as an unknowable state either.**
The second half of that is new to this document, and item 16 is where it was
learned.

**[R] Item 15 is item 3's failure mode without item 3's error.** Item 3 was a
paste that did not match the file. Item 15 is a set of pastes that each
matched the file and did not match **each other**, which no per-paste
verification would have caught. The lesson is narrower than *verify from the
file*: **a review target must be one frozen snapshot, and a correction found
mid-review belongs to the next snapshot, not to the one under review.** Item
17 then broke the mechanical half of the same rule — **a paste is taken by one
read of the file after the last write of the round, never assembled** — and
the fail-closed replacement that caught it is the only check in this process
that is not a matter of my attention.

---

## 9. FREEZE

**[V] Frozen 2026-12-01 13:17 local (America/Jamaica, UTC−05:00) / 2026-12-01
18:17 UTC**, on the CEO's architecture-review disposition.

**[R] The body was last written 2026-11-27 15:37 local**, and the four
calendar days between that write and this freeze contain no change to this
document. The dateline at the head of the document records when it was
**recorded**; this section records when it was **frozen**. Per agreement v8
§0.1 and the corollary this project adopted on 2026-11-27 — *a
time-dependent figure must either carry its observation timestamp or be
recomputed when reused* — the two dates are stated separately rather than
allowed to collapse into one.

**[R] Frozen means the text is fixed, not that its open items are closed.**
§6's open items, §7's exclusions and §1.3's `P1` mapping dependency stand
exactly as recorded. Freezing establishes the reviewed architecture record and
nothing else.

**[O] This document's own hash cannot appear inside it.** The SHA-256, line
count and byte count of the frozen file are reported outside it, in the
session record in which this freeze was declared, on the same footing as
`…G0A_FINDING_WRITE_SET_MECHANISM.md` §12.3 sets for its own measurements.
They remain drafting-environment measurements, reported and not independently
verified on the target.

---

**Nothing in this document authorises tooling, acquisition, provider
assessment, D1/D2 access, hypothesis generation, mechanism selection,
allowlist declaration, F8 scope determination, or gate advancement.**
