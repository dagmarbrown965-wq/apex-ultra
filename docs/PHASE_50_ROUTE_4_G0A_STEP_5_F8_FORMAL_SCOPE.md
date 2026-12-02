# PHASE 50 — ROUTE 4 — G0a STEP 5: F8'S FORMAL SCOPE

## Three scope outcomes: two ruled here, one by the CEO. Scope only — not permission, not ownership.

Recorded 2026-12-01 local (America/Jamaica, UTC−05:00) / 2026-12-01 UTC, per
agreement v8 §0.1's dating convention.

**Authorises nothing.** No tooling acquired or installed, nothing executed, no
provider assessed or contacted, no acquisition, no D1/D2 access, no hypothesis
generation. No mechanism selected, no execution-path matrix constructed, no
allowlist declared, no artifact ownership assigned, and no gate advanced.

**Status language, applied throughout.** *Scope determined* does not mean
*criterion satisfiable*. *Criterion satisfiable* does not mean *implemented*.
*Implemented* does not mean *run*. *Run clean* does not mean *the gate
passed*. **Determining what F8 must cover is not evidence that F8 passes.**

**Where this sits.** Step 5 of the approved work order, entered on the CEO's
ruling of 2026-12-01 that F8 scope determination precedes architecture
closure, which in turn precedes the step 6 matrix. The step 1–4 architecture
record is frozen at `…G0A_TWO_PROCESS_ENUMERATION.md`, SHA-256
`465F3754…`, and its open items remain open.

---

## 0.1 WHAT A SCOPE RULING IS, AND THE TWO THINGS IT IS NOT

**Three questions, kept apart, because answering one as though it were
another is how a test ends up certifying itself.**

| Question | Answered by | Answered here? |
|---|---|---|
| **Scope** — which execution paths must F8 observe? | This document | **All three: two from the text, the third by CEO ruling (§2.6)** |
| **Criterion content** — which durable artifacts are *prohibited* on those paths? | An independent permission determination; §1.5 holds open what supplies it | **No** |
| **Ownership** — which process performs a given write? | Architecture closure, which the approved order places after step 5 and before step 6 | **No** |

**[R] The CEO's constraint, adopted as this document's governing limit.** A
scope ruling *"must not silently determine which process owns an operation,
who may write an artifact, or what is permitted"*, and must not be used to
settle the unresolved relationship between channel 1's closed result and
agreement v8 §7.8's durable inspection record. Where a ruling below touches
any of those, it stops and says so.

## 0.2 CROSS-REFERENCE CONVENTION

**Cross-reference convention:** A passage may identify Agreement v8 once and
use bare section references for subsequent references to that agreement
within the same passage, provided those references cannot be confused with
sections of this document. Where a section number could refer to either
document, the reference must name the document explicitly. References to the
frozen two-process enumeration must identify that document by name.

Every other reference to another document names it — `register v3 §4.2`.
Any other bare `§N` is a section of **this** document. **Inside a quotation**
— block or inline, of another document or of this document's own earlier
wording — section references are left verbatim, as the quoted text had them.
Where a quoted reference's number also exists in this document, the sentence
quoting it names the source.

**Adopted 2026-12-01 on the CEO's direction, after a collision check.** An
earlier version said every reference to another document names it, which
this document's own practice did not follow. The convention above, in the
CEO's wording, describes that practice and states its conditions. The check
found passages citing agreement v8 sections without naming it anywhere in
the passage; each now names it at its first reference (item 23). The
quotation rule was widened from block quotations to all quotations, because
inline quotations of register v3 and of this document's withdrawn wording
carry section numbers that also exist here. Three such quoted references were
found — register v3's *"F1–F8 of §4"*, quoted twice, and its *"(§2)"* — and in
each the quoting sentence already names register v3.

`register v3` means
`…G0A_CONTROL_TO_GATE_TRACEABILITY_v3_CORRECTED_v3.md`, SHA-256
`AA63E58C…`; the plain-named `…_v3.md` is pre-correction and is not read
from.

**Nested quotation marks are rendered, not altered.** Where a source's
quotation contains its own double-quoted terms, they appear here as single
quotes inside the outer quotation — *"reported as 'no data'"* for the source's
`reported as "no data"`. **The words are unaltered; only the quote marks
differ.** Declared here so the difference is on the record rather than
discovered, per the paste-fidelity lesson at
`…G0A_TWO_PROCESS_ENUMERATION.md` §8 item 17.

**Evidence tags follow agreement v8 §0, applied narrowly.** **`[R]`** marks
only a passage that records a ruling — the CEO's, or one of this document's
scope rulings accepted on review (§§3.2, 4.1). **`[A]`** marks only a declared
unvalidated assumption. Analysis, explanation and correction history carry no
tag. An earlier version applied `[R]` to analysis and `[A]` to correction notes
throughout; retagged on the CEO's finding of 2026-12-01 (item 21). **`[V]` and
`[O]` were not audited in that pass.** The frozen enumeration and the frozen
write-set mechanism finding inherit the same inconsistency and are **not**
retagged; it is drafted as a separate documentation issue for the repo's
deferred-fixes list.

## 0.3 THE ONE INFERENCE THIS DOCUMENT IS FORBIDDEN TO MAKE

**[V] Agreement v8 §7.6 enumerates seven execution paths** for **C9's**
write-set audit, at minimum: *pass, C5 failure, C6 failure, malformed-entry
rejection, **empty return**, transport error, and an uncaught-exception path.*

**[V] Register v3 §4.3 prohibits carrying that scope to F8**, and register v3
records a correction of 2026-11-26 in which exactly this was done and
reversed: *"applying that scope to F8 is exactly the inference §4.3
prohibits… deriving a scope from an audit's own enumeration is the
self-confirming defect agreement v8 §7.6 names in the same clause."*

**Consequence for §2, stated before §2 so it cannot be smuggled in.** The
seven-path list **names the empty return**. It would be the quickest possible
support for including that path and it is **not available**. §2 cites it
nowhere as evidence.

**And the prohibition is NOT why §2 is referred — a narrower statement
than an earlier draft made.** That draft said §2 *"could not establish the
empty return's inclusion from any other clause"* once this list was shut out,
which implies the list was the decisive missing evidence. **It is not.** Even
if the list were admissible, it enumerates **C9's** audit paths; it would
still not establish that an empty return is a **rejection under F8's
trigger**, which is the classification question §2.2 leaves open. So:

> **The C9 list cannot be used to settle F8's trigger. The remaining clauses
> do not expressly classify the empty return as a rejection, and do not
> expressly exclude it. The question is therefore referred.**

**Both statements are needed, and neither substitutes for the other.**
The prohibition keeps a tempting shortcut out; the classification gap is what
actually leaves §2 unresolved. Corrected on the CEO's finding of
2026-12-01.

**Referred, and since ruled.** The CEO ruled on 2026-12-01 that F8's
trigger expressly includes the empty-return outcome (§2.6). The ruling
settles scope by decision; it does not make the C9 list admissible, and it
does not change what the remaining clauses establish.

---

## 1. WHAT F8 IS, AT SOURCE

### 1.1 [V] F8's criterion, and that it has two components

Register v3 §4.2, quoted: the rejected response **creates, modifies or leaves
behind no prohibited durable artifact**, established by

1. a **snapshot** of the durable artifact locations before the fixture runs;
2. after the run: **no new path, no modified path** (content hash and mtime),
   and **no partial or temporary file left behind**;
3. **and** write-set observation showing no write to a durable path at all —
   because a **partial write followed by cleanup** leaves no filesystem trace
   yet still put rejected data on disk.

**[V] Both components are required.** Register v3: *"Neither alone is F8's
acceptance evidence."* Component 3 is why: artifact comparison alone cannot
see a write that was undone.

**[O] Component 3's own wording is in tension with agreement v8 §10.5, and
the question is opened at §5.1 rather than resolved here.**

### 1.2 [V] F8 is the tenth fixture of the C6 suite, and its trigger is textual

Register v3 §4's suite maps fixtures to agreement v8 §6.4's seven
requirements. The nine fixtures below cover those requirements; **F8 is
listed against no §6.4 requirement at all**, under a dash, with the trigger:
*"after any rejection above, assert the rejected response creates, modifies
or leaves behind no prohibited durable artifact, measured against a pre-run
baseline."*

**[V] The fixtures "above" F8 are nine, not seven, and they are named
individually here rather than as a range.** Register v3 §4's suite is **ten
fixtures** — its own words, *"Ten fixtures, not six"* — because its
requirement 5 carries three:

| Fixture | Path |
|---|---|
| **F1** | out-of-bounds entry positioned mid-payload |
| **F2** | compliant payload delivered unordered |
| **F3** | out-of-bounds entry a sort-and-trim or dedup step would remove |
| **F4** | unparseable epoch |
| **F5a** | payload a truncated iteration would still reconcile against |
| **F5b** | entry yielding **zero** extractable timestamps |
| **F5c** | entry yielding **two** |
| **F6** | **empty payload** |
| **F7** | **off-grid**, `t % G != 0` |

**F8 is the tenth**, and the nine above are the **C6 fixture paths**.

**Two notation points, both checked at source.** Register v3 does use
range notation for the whole set — its §3 writes *"F1–F8 of §4"* — so a range
is its own convention; but **`F1–F7` as a label for these nine elides F5a,
F5b and F5c**, and no document declares an ordering that makes a range across
the `F5` sub-labels unambiguous. They are therefore enumerated. Corrected on
the CEO's finding of 2026-12-01.

**Called *paths*, not *failures*, deliberately.** An earlier draft called
them collectively *C6 §6.4 failures*, which **prejudges F6's
classification** — the question §2 refers. Corrected on the CEO's finding of
2026-12-01.

### 1.3 [V] F8 is a requirement, not a passed test

Register v3: *"F8's acceptance evidence is a requirement, not a passed test.
The audit is unimplemented and unrun, it remains detection, one-way (§2), and a
clean result would establish nothing about an unexercised path."* — the
`(§2)` is the register's own cross-reference, retained per §0.2. Nothing in
this document changes that. **Nothing below enlarges what has been
exercised** — only what must be.

### 1.4 [O] F8's CRITERION CONTAINS AN UNDEFINED TERM, AND THIS IS THE HINGE

**[V] "Prohibited durable artifact" is register v3 §4.2's phrase.** Agreement
v8 never uses it. Searched case-insensitively for *prohibit* across agreement
v8, every occurrence is something else: §7.2's prohibited **tiers** (deferred
price data; analytical use), §7.6's prohibition on **undeclared channels**,
§7.6's optional prohibition on the **inspector spawning children**, and
§7.8's prohibited **representations** inside the inspection record. **What
the scan establishes is only that: the phrase is the register's, not the
agreement's.** It does **not** establish the wider claim an earlier draft drew
from it, which §9 records as withdrawn.

**[V] The agreement DOES state an intended output rule for a failing
response**, and an earlier draft of this section wrongly denied it. Agreement
v8 §10.5's containment invariant: *"A response that fails is **rejected
whole** and no acquisition summary is produced for it; the only durable output
is the magnitude-only inspection record of §7.8."* Agreement v8 §10.5's own
step 6 says *"Commit only the **allowed** durable artifacts"*, and **leaves
"allowed" undefined**.

**Why that invariant cannot serve as F8's pass condition.** It is the
agreement's **claim about what a rejection leaves behind**. F8 is the **test
of that claim**. Taking the claim as the test's pass condition would make F8
derive its criterion from the assertion under test — the self-certifying
shape agreement v8 §7.6 forbids for the write allowlist and register v3 §4.3
names for scope. The invariant is therefore recorded here as the **hypothesis
F8 exists to falsify**, and not as its oracle.

**THE HINGE, STATED AT THE WIDTH THE EVIDENCE SUPPORTS.**

> **No independently declared, path-complete allowlist currently supplies F8's
> criterion.** Agreement v8 §10.5 states the intended containment invariant,
> but that invariant is the claim F8 exists to test and cannot independently
> serve as its acceptance oracle. The §7.8 record it names has its own
> unresolved C5/C6 applicability question (§5.2), and §10.5's branches are
> not expressly extended to every outcome the C6 fixture paths produce
> (§2.4).

**An earlier draft of this section said instead that *no clause defines
which durable artifacts are prohibited on a rejection path*.** That was too
wide: agreement v8 §10.5 does state an output rule. The defect in §10.5 for
F8's purposes is **not absence but dependence** — it is the thing under test.
Corrected on the CEO's finding of 2026-12-01.

### 1.5 [O] WHETHER AN ALLOWLIST SUPPLIES F8'S CRITERION, AND THE TRANSFER THIS QUESTION COULD SMUGGLE BACK IN

**[V] Agreement v8 §7.6's allowlist is C9's.** Its wording is *"The inspector's
**observed** write set is confined to the declared allowlist, audited at the
filesystem-call level"* — gate test (iii), C9's write-set audit.

**[O] Whether F8 needs its own allowlist, or shares C9's artifact
permissions, is NOT ESTABLISHED.** **Three identified positions** are open —
identified, not exhaustive, and the documents settle none of them:

1. F8 needs a **separate** path-complete allowlist of its own;
2. the **artifact permissions** are shared with C9 while **execution-path
   scope** stays independent per register v3 §4.3; or
3. agreement v8 §10.5's invariant, once tested and held, becomes the
   permission statement for rejection paths — which cannot be assumed, for the
   reason above.

**WHY NAMING THIS MATTERS MORE THAN ANSWERING IT.** Position 2 is the
dangerous one, because it is **half of the transfer §0.3 prohibits**. Sharing
artifact permissions while keeping path scope separate may be perfectly sound
— or it may be the same self-confirming move re-entering by the permission
door after being shut out of the scope door. **This document takes no
position**, and records that **any determination of what supplies F8's
criterion must state which of these it is, or name another**, because one
adopted without saying would decide the transfer question by default. **The
list is not closed by enumeration here.** Raised, and then narrowed from
*three positions* to *three identified positions*, on the CEO's findings of
2026-12-01.

**THE SEPARATION ALL OF THIS FORCES, AND IT IS THE MAIN RESULT OF THIS
DOCUMENT.** F8's **scope** is determinable from the text for two of the three
questions put to it, and is determined below; the third is settled by the
CEO's ruling at §2.6. F8's **criterion is not evaluable** by anything now in
hand, because "prohibited" has no independently declared referent. **Step 5
can therefore complete without step 6 becoming possible**, and no scope
ruling may be read as bringing F8 nearer to being runnable.

---

## 2. THE EMPTY RETURN — REFERRED, THEN RULED BY THE CEO

### 2.1 [V] What the agreement says about the path

Agreement v8 §6.4 requirement 6, quoted: *"**An empty return is its own
outcome, not a pass.** A universal predicate over an empty set is vacuously
true; an empty payload is reported as 'no data', never as 'boundary
respected'."*

Register v3 §4's F6, quoted: *"empty payload; must report 'no data', never
'boundary respected'."*

### 2.2 [V] What the text establishes about the classification, and what it does not

**[V] The evidence, stated at exactly its width — four steps, no inference.**

1. Agreement v8 §6.4 requirement 6 calls the empty return **its own outcome**
   and says **it is not a pass**.
2. It does **not** expressly classify that outcome as a **rejection**.
3. It does **not** expressly say the outcome is **not** a rejection either.
4. Therefore the relationship between that outcome and F8's trigger — *"after
   any **rejection** above"* — **remains unresolved on the text.**

**An earlier draft went further and called it *"a third category, distinct
from both pass and failure"*.** The quotation establishes only **not a
pass**. An outcome can be separately reported and still be classified as a
failure for another purpose, so the draft proved a negative the clause does
not state. **Withdrawn on the CEO's finding of 2026-12-01.** The referral
survives the withdrawal, and rests on a weaker and sounder premise: not that
the empty return **is** a third category, but that **the text does not say
which category it is**.

**[O] Agreement v8 §10.5's containment invariant does not settle it either.**
The invariant governs *"a response that **fails**"*. **Whether an empty
return falls under that description is the same open question**, so the
invariant can neither be applied to the empty-return path nor shown not to
apply. An earlier draft asserted the stronger claim that the empty return *"is
not described anywhere as failing"*; that too is withdrawn.

### 2.3 [O] NOT ESTABLISHED — THE QUESTION TURNS ON AN AMBIGUOUS TRIGGER, AND IS REFERRED

**An earlier draft of this section ruled the empty return WITHIN F8's
scope on two grounds it labelled `[V]`. Both are withdrawn.** They are set out
here with the reason each fails, rather than deleted, because a withdrawn
ground is evidence about how the ruling was reached.

**Withdrawn ground (a) — F6's position in the suite.** It read: F8's trigger
is *after any rejection above*, F6 sits above it, so F6 is within the trigger.
**The trigger says *any rejection above*, not *every fixture above*.** F6's
position establishes its **membership of the suite**; it establishes nothing
about its **classification**. The ground read a list position as a
classification, which is the inference it needed to prove.

**Withdrawn ground (b) — mandated reporting on a non-admitted response.** It
read: requirement 6 **mandates** a report — *reported as 'no data'* — and
forbids a specific alternative, so the path runs to a reporting outcome with a
response that is not admitted. **All of that stands as stated, and none of it
establishes that the outcome is a rejection.** It would settle the question if
F8's trigger read *non-admission*. The trigger reads *rejection*, and §2.2
records that the agreement neither applies that word to this outcome nor
withholds it. **Ground (b) argues for the wording change §2.5 refers to, not
for the ruling it was offered to support.**

**[A] Retained ground (c), at its original weight.** An artifact generator
entered with nothing to write is the canonical producer of a zero-length or
partial file that is then cleaned up — exactly the case register v3 §4.2
states component 3 exists to catch. **It was marked `[A]` when written and
remains `[A]`.** It argues that the answer **matters**; it does not argue
which answer is right.

**[O] THE POSITION, STATED EXACTLY.** Whether the empty-return path falls
within F8's scope is **not established by the present text of agreement v8
§6.4 and register v3 §4**. Two readings are open:

1. *rejection* in F8's trigger is shorthand for every non-admitting outcome
   the suite's fixtures produce, and the empty return is in scope; or
2. *rejection* is narrower than non-admission, and F8's trigger does not
   reach an outcome the agreement declines to call a pass without going on to
   call it a rejection.

**Why this is the better outcome than the ruling it replaces.** A scope
ruling resting on a list position would have put the **whole matrix's path
set** on an inference. **The C9 enumeration that also names the empty return
cannot settle F8's trigger; reading F6's position in the C6 suite as a
classification would be the same shortcut taken through a different door.**

**An earlier draft of this paragraph said §0.3 *"shut out the one clause
that names the empty return"*.** **It is not the one clause.** Agreement v8
§6.4 requirement 6 names the outcome too, and §2.1 quotes it. What §0.3
excludes is the **C9 seven-path enumeration** as evidence of F8's scope, not
every clause that mentions the outcome. The slip mattered because this
document's argument now rests on **what the available clauses establish and
what they leave unresolved** — and a sentence implying §6.4 says nothing about
the empty return undercuts §2.1 and §2.2 three sections after they quote it.
Corrected on the CEO's finding of 2026-12-01.

### 2.4 [O] What stands whichever way the referral is decided

**[O] No durable artifact is expressly declared permitted on the
empty-return path, and none is expressly declared prohibited.** Agreement v8
§10.5's invariant has two branches — a passing response may carry an
acquisition summary; a response that **fails** gets the §7.8 record only —
and **neither branch is expressly extended to the empty-return outcome.**
Whether the second branch reaches it is the same classification question
§2.2 leaves open, so this holds **whichever way §2.5's referral is decided**.

**What is missing is an expectation, not a baseline — and the distinction
is technical.** An earlier draft said F8 would observe this path *"with
nothing to compare against"*. **That is wrong about F8's mechanism**:
register v3 §4.2's component 1 takes a pre-run snapshot, so F8 always has a
baseline, and component 2 can always detect a new or modified path against
it. What is absent is **a presently declared permitted-artifact expectation
against which the resulting writes can be assessed** — F8 could observe a
write on this path and still not be able to say whether it was permitted.
Corrected on the CEO's finding of 2026-12-01.

**Recorded as an unresolved permitted-artifact question, without
assigning it to an allowlist or any other control, document or process.** If
the path is out of F8's scope, nothing else currently holds the question
either.

**An earlier draft of this paragraph said the question was *"left to the
allowlist"*.** That **appointed an owner**, contradicting §4.2, §6 and §8 —
and §1.5, which holds open whether an allowlist supplies F8's criterion at
all. **Naming what may be written is permission; naming who decides it is
allocation. This document does neither.** Found by the CEO on the review of
the 878-line revision.

### 2.5 THE REFERRAL, AND WHY IT IS NOT REPAIRED HERE

**F8's trigger would be exact if register v3 read *"after any non-admission
above"* rather than *"after any rejection above"*.** An earlier draft offered
that as a presentational recommendation. **It is not presentational: it is the
decision on which this question turns**, and the CEO's finding of 2026-12-01
is adopted on that point.

**That last sentence overstated it, as the CEO's ruling showed.** The
question turned on whether F8's scope includes the empty-return outcome, not
on the word *non-admission*. The ruling at §2.6 includes the outcome while
keeping *rejection*, so the word change was one way to answer the question,
not the question itself. Redefining the trigger as *non-admission* would also
have brought every other non-admitting outcome above F8 under a
classification no one had applied to them.

**[R] It is not made here, for the reason the CEO stated: Step 5 must
determine scope from the existing requirements, and must not create missing
permissions or silently repair an ambiguous trigger.** Editing the register to
make a ruling available, then making that ruling under the edited register, is
self-authorisation with two steps instead of one.

**What follows the decision — three branches, not two, and the third is
the one that would repeat this problem.**

1. **Settled as *non-admission*, and the decision expressly includes the
   empty-return outcome.** The empty return is in scope, on withdrawn ground
   (b)'s reasoning, which is sound once the trigger matches it.
2. **Settled as *rejection strictly*.** The empty return is out of F8's scope
   and **its artifact question needs an explicit owner**, as C7's does at
   §4.2 — it must not fall between the two.
3. **Settled as *non-admission*, but without saying whether that term covers
   the empty-return outcome.** **The classification remains unresolved and
   must then be addressed explicitly**, because the agreement establishes
   only that the outcome is its own and is not a pass — it does not establish
   that *non-admission* reaches it.

**Branch 3 is why the decision must name the outcome, not only the
term.** Replacing *rejection* with *non-admission* and leaving the
empty-return outcome unmentioned would **reproduce the present problem under
a different label**: a trigger word whose application to this outcome is
assumed rather than stated. Raised on the CEO's finding of 2026-12-01, which
identified the gap in an earlier two-branch version of this paragraph.

**The list omitted the option the CEO ruled.** A fourth branch existed and
was not offered: **keep *rejection* and add the empty-return outcome by
name.** It includes the empty return without redefining the trigger, and
leaves every other outcome's classification where it was. The omission was
in this analysis and in the decision put to the CEO, which bundled the
inclusion with a redefinition. Recorded at item 20.

### 2.6 [R] THE CEO'S RULING OF 2026-12-01

**[R] Ruled by the CEO on 2026-12-01 local / 2026-12-01 UTC:** F8's trigger
is to cover **any rejection above, and expressly includes the empty-return
outcome.** The tag is agreement v8 §0's **[R]**, *accepted requirement —
ruled*. An earlier version of this section tagged the ruling `[V]`, which
§0 reserves for a fact read from the repository or an authoritative file.

**[R] Consequence: the empty-return path is WITHIN F8's scope, by express
inclusion.** It is not brought in by reclassification. The trigger keeps the
word *rejection*, and the empty return is added to it by name.

**[R] What the ruling does not do to the trigger.** It does **not** redefine
*rejection* as *non-admission*, and so it does **not**, by itself, bring any
other outcome above F8 into scope. The outcomes of F1, F2, F3,
F4, F5a, F5b and F5c keep exactly the status §8 gives them: not ruled on
here. Whether any of them triggers F8 still depends on whether it is a
rejection, which this document does not decide.

**An earlier version of this section recorded the ruling as *"after any
non-admission above"*.** That redefined the trigger, which the CEO did not
intend: his clarification of 2026-12-01 confirms the inclusion of the
empty-return outcome and states that it does not settle every other
non-admitting outcome. **The broader wording came from the decision option I
put to him**, which bundled the inclusion with a redefinition (item 20).

**How the ruling decides, kept apart from what the text establishes.** §2.2's
four steps still describe the text accurately: the agreement calls the empty
return its own outcome and not a pass, and does not classify it as a
rejection. **The ruling does not change that.** It settles F8's scope by
**decision** — express inclusion — not by finding that the text calls the
empty return a rejection. Withdrawn ground (b)'s observation, a mandated
report on a response that is not admitted, is why including the path
matters; it is not how the path comes into scope.

**[O] What the ruling does not decide.**

- It does **not** classify the empty return as a **rejection**, or as a
  **failure** under agreement v8 §10.5's invariant. It is included in F8's
  scope by name, beside the rejections, not as one of them; whether §10.5's
  second branch reaches this outcome remains open (§2.4).
- It does **not** supply a permitted-artifact expectation for the path.
  §2.4's gap stands: F8 will observe the path against a baseline, and still
  cannot say whether a write it sees was permitted.
- It does **not** assign the empty-return artifact question to any control,
  document or process (§8).
- It does **not** extend §7.8's record to the path (§5.2).

**[O] Register v3's text is NOT YET AMENDED.** Register v3 corrected
(`AA63E58C…`) reads *"after any rejection above"* and does not mention the
empty-return outcome. This document does not edit it, for the reason §2.5
gives. **Until register v3 is revised to record the ruling, the two documents
disagree on what F8's trigger covers**, and this section is the only place
the ruling is recorded.

---

## 3. OFF-GRID REJECTION, AND OFF-GRID SUSPENSION

### 3.1 [V] These are two events, and the agreement states both

Agreement v8 §14.13, quoted: *"An off-grid result **rejects the current
response and suspends acquisition**."* Two consequences in one sentence: a
disposition of **this response**, and a state change of **the acquisition**.

Resumption requires, cumulatively: *"(a) an **independently justified**
timestamp and grid convention; (b) **recalculation** of the applicable
boundaries under it; and (c) a **recorded decision** that the acquisition path
still satisfies this agreement."* And: *"The offending response is never
silently repaired, filtered or admitted, and a halt is never cleared by
changing a parameter or by ignoring the offending entries."*

### 3.2 [R] RULING — THE REJECTION OF THE RESPONSE IS WITHIN F8'S SCOPE

**[V] This is the least contestable of the three questions put to Step 5.**
The agreement's own verb is *rejects*; the response is rejected; F7 is a
fixture above F8 and *"must halt pending §14.13 re-derivation"*. Both halves
of F8's trigger are satisfied by clause text, with no inference.

### 3.3 [O] THE SUSPENSION'S ARTIFACTS ARE NOT RULED IN OR OUT HERE, AND THE REASON IS NOT RETICENCE

**[V] The requirement, and the limit of what it states.** Agreement v8 §14.13
requires a halt that *"is never cleared by changing a parameter or by ignoring
the offending entries"*. **The agreement does not specify how that
requirement is implemented**, and therefore specifies nothing about whether
its implementation writes anything.

**An earlier draft of this section asserted that the halt *must survive
the process that declared it*.** That does not follow. A halt could remain
effective while the declaring process stays alive, through an external control
state, or by another mechanism entirely; the no-parameter-clearing requirement
does not by itself establish persistence across process termination.
**Withdrawn on the CEO's finding of 2026-12-01.** What remains is the narrower
and sufficient finding: the requirement exists, its implementation is
unspecified, and its writes are therefore unresolved.

**F8's scope is a set of execution paths. An unspecified mechanism has no
execution path to place in it.** Ruling the suspension in scope would assert
coverage of writes by a component that does not exist; ruling it out of scope
would let silence read as exemption. **Neither is supportable, so neither is
ruled.**

**[O] What replaces the conditional an earlier draft wrote.** That draft made
any future suspension mechanism's write behaviour an F8 path automatically.
**That pre-decided the question it should have preserved**, because whether
such writes fall within F8 depends on whether they are artifacts of **the
rejected response** — F8's stated subject — and that relationship is for the
architecture decision to establish, not for this document. Also withdrawn on
the CEO's finding of 2026-12-01.

**The protection that survives the withdrawal, stated as a question
rather than an answer.** When a suspension mechanism is specified, **its
relationship to the rejected response must be determined explicitly, and
silence must not be read as placing it outside F8.** That obliges a
determination; it does not predict its outcome.

**[V] Agreement v8 §14.13(c)'s recorded decision is a different artifact and
is not an F8 subject.** It is produced at **resumption**, by a governance act,
after the halt. F8's criterion concerns what **the rejected response**
creates, modifies or leaves behind. A decision record authored later is not
the response's artifact.

**[O] Which leaves the halt's own durability unspecified**, and agreement v8
§14.13 already marks its own residual: *"The exact evidence that establishes
the convention in (a) is a G0a decision."* That residual is not this
document's to close.

---

## 4. C7 ARTIFACT-INTEGRITY FAILURE

### 4.1 [R] RULING — OUTSIDE F8'S SCOPE, ON TWO INDEPENDENT GROUNDS

**Two grounds, both clause text. A third was offered and is withdrawn
below.**

**(a) [V] It is a different rejection.** Agreement v8 §8.9's disposition
table: *"**Demonstrated failure** — a probe shows substitution, granularity
non-compliance, or a **C7 artifact mismatch** → **Reject the path.**"* That
rejects the **acquisition path** — a governance disposition about the provider
and the route. F8's criterion concerns a rejected **response**. The word
*reject* carries two different objects in the agreement, and F8 attaches to
one of them.

**(b) [V] F8 belongs to C6's suite, and C7 has its own fixtures.** Register
v3 §4 is headed *the C6 fixture suite*; F8 is its tenth member, triggered by
the outcomes the nine fixtures of §1.2 produce. Register v3 §3 maps **C7**
separately — *"Fixtures 1 and 2, production path"*, category IV, gate
**G6**. Two suites, two gates. F8 is not C7's artifact test.

**(c) WITHDRAWN — and the ruling does not depend on it.** The ground read:
C7's fixtures *"**Both fixtures run through the actual production processing
and artifact-generation path**"* (agreement v8 §6.5), so the artifact's
existence is C7's own stimulus, so F8's criterion would be violated on every
C7 fixture run by the artifact C7 requires.

**It is refuted by §1.4 of this document.** F8's criterion is not *no
durable artifact*; it is *no **prohibited** durable artifact*. The existence
of a C7-generated artifact therefore establishes **nothing** about whether F8
would fail — that depends on permissions no document has yet declared.
**Ground (c) applied, as though it were defined, the very term §1.4
establishes is undefined**, two sections after establishing it. Withdrawn on
the CEO's finding of 2026-12-01, which reached it first.

**Retained as withdrawn rather than deleted**, because the ruling was
offered on three grounds and the record should show which one failed and
why. **Grounds (a) and (b) are clause text and carry the ruling alone.**

### 4.2 [O] The residual this ruling creates, recorded and NOT closed

**Out of F8's scope is not unexamined.** This ruling says the question of
what a C7 fixture run may leave behind, and what a path-rejection may leave
behind, is **outside F8 and remains to be assigned**. It does **not** say the
answer is anything at all, and it does **not** assign the question to C7 or
to the allowlist. **That formulation is mine, not a clause's**, which is why
it carries no quotation marks.

**An earlier draft said the question *"is C7's and the allowlist's, not
F8's"*.** That reads as an allocation, and §0.1 bars this document from
making one: naming who holds a question is a step toward naming who may write
the artifact. **The honest form is that F8 does not hold it and no document
yet does.** Corrected on the CEO's finding of 2026-12-01.

**Recorded as a residual rather than closed by narrowing.** The nearest
discipline in the agreement is v8 §14.14, quoted: *"If no available mechanism
covers the full scope, the shortfall is recorded as residual risk under §7.6
and is **never closed by narrowing the scope** to what the mechanism happens
to cover."*

**That clause's literal subject is NOT this situation, and saying so is
the point.** Agreement v8 §14.14 prohibits narrowing an audit's scope to fit
a **mechanism's** limits. Ruling C7 outside F8 is not mechanism-driven; it
rests on §4.1's two surviving grounds. What transfers is the clause's
**reasoning**, not its scope: a shortfall is recorded, not absorbed. **Ruling
C7 out of F8 while leaving no one holding C7's artifact question would be the
same shape of error — a question disposed of by relocation — performed across
two documents instead of one.** Cited as an analogy, labelled as one.

---

## 5. [O] TWO OPEN QUESTIONS, RECORDED INDEPENDENTLY AND RULED ON NEITHER

**They are kept separate because each can be answered either way without
answering the other**, and because whatever later determination answers one
must not be allowed to dispose of the other by implication. Raised, in this
form, on the CEO's finding of 2026-12-01.

### 5.1 [O] Does F8's write-set component prohibit EVERY durable write, or only writes outside the permitted set?

**[V] Register v3 §4.2's component 3, quoted exactly:** *"**and** write-set
observation showing **no write to a durable path at all** — because a
**partial write followed by cleanup** leaves no filesystem trace yet still put
rejected data on disk."*

**[V] Agreement v8 §10.5 permits one durable output on a failing response:**
the magnitude-only §7.8 inspection record.

**[O] The two cannot both be read literally.** If component 3 means *no
durable write whatsoever*, then **writing the permitted agreement v8 §7.8
record would itself fail F8** — the fixture would be violated by the artifact
the agreement requires. If it means *no write outside the permitted set*, then
component 3 **presupposes the very allowlist that §1.4 establishes does not
yet exist**, and the phrase *at all* is doing no work.

**[O] Which reading register v3 intends is NOT ESTABLISHED by its wording.**
The clause's stated purpose — catching a partial write followed by cleanup —
is served under either reading, so the purpose does not disambiguate the
phrase.

**Not resolved here.** Choosing the second reading would be declaring
that a permitted set exists and that F8 tests against it, which is
permission. Choosing the first would make F8 unsatisfiable on any path where
the agreement v8 §7.8 record is written. **Both choices decide more than
scope.**

### 5.2 [O] Does agreement v8 §7.8's record apply to C6 rejections, given that its Control field specifies C5?

**[V] Agreement v8 §7.8's durable inspection record has `C5` as the permitted
representation of its Control field.** The field table's first row reads
*Control | `C5`*.

**[V] Agreement v8 §10.5's containment invariant names that record as the only
durable output of a failing response** — and the outcomes the nine fixtures
of §1.2 generate arise under **C6**, not C5.

**[O] Two readings, and the agreement settles neither.**

1. The `C5` entry is the one control specified so far and the record format
   generalises to other controls' rejections; or
2. the record is **C5's record**, and **no durable record is specified for a
   C6-path rejection at all**.

**Why this is recorded here and ruled nowhere.** Under reading 2, the
off-grid path §3.2 brings into F8's scope — and the empty-return path, which
§2.6's ruling places there too — has **no expressly specified permitted
artifact**, which sharpens §2.4's gap considerably. But choosing a reading
would decide **what may be written on a rejection path**, which is
permission, and would bear directly on the frozen enumeration's §6.3 and
§6.7 — the very relationship the CEO's ruling forbids this document from
settling. **It is a new finding against the agreement, not a correction to a
frozen document.**

**§5.2 does not resolve §5.1.** Even if the agreement v8 §7.8 record is held
to apply to C6 rejections, component 3's *at all* still has to be read one
way or the other; and even if component 3 is read as *outside the permitted
set*, which record is permitted on a C6 path remains open.

---

## 6. WHAT STEP 5 HANDS TO THE REMAINING STEPS

**Once Step 5 has passed final consistency review and is frozen, register v3
must be revised to record the CEO's ruling of 2026-12-01 (§2.6)** —
*rejection* retained, the empty-return outcome added by name, no
redefinition. Until that revision is made, register v3's trigger does not
mention the empty return, and this document is the only record of the
ruling.

**An earlier version of this paragraph named the §2.5 trigger decision as
the outstanding item.** The CEO ruled it on 2026-12-01.

**To architecture closure, next in the order:** nothing new is decided. The
frozen enumeration's §6.1(a) and §6.1(b) child-process questions, and its
§6.2 acquisition-path membership question, still fix the matrix's process
dimension.

**A correction to an earlier draft of this paragraph.** It stated that
§3.3's conditional *"means a suspension mechanism, if specified during
closure, arrives already inside F8's scope"*. **That conditional was
withdrawn at §3.3 in this same correction round, and this paragraph went on
asserting it.** What §3.3 now obliges is an **explicit determination** of any
such mechanism's relationship to the rejected response — not a predetermined
answer. Caught on the full-file read the CEO asked for.

**For later permission and ownership resolution, without allocating the
questions here:** the empty-return path (§2.4), any suspension mechanism **if
specified and found to produce an artifact of the rejected response** (§3.3),
and C7 fixture runs (§4.2) each require an explicit permitted-artifact
determination **somewhere**. §1.5's separate allowlist question must identify
which allowlist, **if any**, supplies F8's criterion. **This document assigns
none of these residual questions to that allowlist.**

**An earlier draft headed this paragraph *"To the allowlist, declared
independently"* and said §1.5 *"must say which allowlist is doing the
supplying"*.** Both **allocate** — the heading hands the residual questions to
the allowlist in two words, and *doing the supplying* presumes an allowlist
supplies F8's criterion, which is one of §1.5's three identified positions
rather than a settled fact. §4.2 and §8 expressly refuse that allocation, so
§6 contradicted them. **It also implied that any future suspension mechanism
needs an F8 allowlist entry**, when §3.3 requires first a determination of
whether its writes are artifacts of the rejected response at all. Corrected
on the CEO's finding of 2026-12-01, in his wording.

**To the step 6 matrix:** F8's path set is **not closed by this document**.
Two outcomes are ruled here and the third by the CEO (§2.6). Under that
ruling F8 covers **the rejections that agreement v8 §6.4 and §14.13
generate, and the empty-return outcome by name**. The matrix must enumerate
those from the clauses rather than from this document, and **which of the
other outcomes are rejections is not decided here**. **No count of paths is
established here**, consistent with register v3's *"No count of paths is
assumed for F8 by this clause."*

## 7. THE AMENDMENT QUESTION, APPLIED ITEM BY ITEM

Per the CEO's three-case test of 2026-12-01. **These are assessments, not
determinations**; each names which case it falls in and why.

| Item | Case | Assessment |
|---|---|---|
| **Empty return in F8's scope** | **Ruled by the CEO, 2026-12-01** — a requirement whose detail was missing | **No agreement amendment.** In scope by the CEO's ruling (§2.6), which adds the outcome to the trigger by name; agreement v8 is unchanged. Register v3's text is to be revised to record the ruling and has not been yet. Before the ruling, this row read *cannot be assessed yet* |
| **Off-grid rejection in F8's scope** | Already specified | **No amendment.** §14.13's own verb is *rejects* |
| **C7 failure outside F8's scope** | Requirement whose detail was missing | **No amendment to exclude it.** But closing §4.2's residual may need one, since no clause currently assigns C7's artifact question to anyone |
| **Register v3's trigger wording** (*rejection* retained; empty return added) | Detail, not requirement — **but load-bearing** | **Decided by the CEO on 2026-12-01: the trigger keeps *rejection* and expressly includes the empty-return outcome (§2.6).** **No redefinition as *non-admission*: no other outcome's classification is changed by this ruling. Whether the existing rejection trigger applies to another outcome remains governed by its classification as a rejection.** Changes no agreed requirement. **Register v3's text has not yet been revised to record it** |
| **Suspension mechanism, if specified** (§3.3) | **Depends entirely on what is specified** | **Not assessable now.** §3.3 withdrew the claim that the halt must survive the declaring process, so nothing here implies a durable halt is required. If a specification creates a new process obligation or a new permitted artifact, an amendment question arises then; if it does not, none does |
| **F8's write-set component** (§5.1) | **Ambiguous requirement** | **Clarification needed; amendment unclear.** Which reading of *no write to a durable path at all* is intended governs whether F8 is satisfiable where the §7.8 record is written |
| **Allowlist position for F8's criterion** (§1.5) | **Potentially an agreed-boundary change** | **Must be stated explicitly.** Sharing C9's artifact permissions while keeping path scope separate may be sound or may re-import the transfer §0.3 shuts out. Adopting an allowlist without saying which decides it by default |
| **§7.8 record for C6 rejections** (§5.2) | **New binding term, or an agreed-boundary change** | **Amendment likely, and it is the sharpest of these.** §7.8 states *"The record format is locked before acquisition, not improvised after an incident."* Extending a locked format is not a finding's act |

## 8. WHAT THIS DOCUMENT DOES NOT DO

- It does **not** declare an allowlist, and §1.4 is the reason it cannot. It
  also does **not** say which allowlist, **if any**, supplies F8's criterion —
  see §1.5, where that is one of three identified positions and not a settled
  fact.
- It does **not** assign any artifact to any process, or resolve the
  relationship between channel 1's closed result and agreement v8 §7.8's
  record.
- It does **not** assign **any** of §6's residual permitted-artifact
  questions — the empty-return path (§2.4), any suspension mechanism found to
  produce an artifact of the rejected response (§3.3), and C7 fixture runs
  (§4.2) — to any control, document or process. It records that F8 does not
  hold them and that nothing yet does. **An earlier version of this bullet
  named only two of the three**, omitting the suspension question, which
  §6 lists alongside the other two.
- It does **not** close F8's path set, or fix the matrix's process dimension.
- It does **not** edit register v3's trigger wording. §2 was referred rather
  than decided under a repair of this document's own making, and is now
  settled by the CEO's ruling at §2.6, which this document records but does
  not implement in register v3.
- It does **not** rule on the outcomes of the other C6 fixture paths. The
  outcomes of **F1, F2, F3, F4, F5a, F5b and F5c** are not ruled on,
  because the CEO put three questions: this document answers two from the
  text and records the CEO's ruling on the third (§2.6). **That ruling
  expressly includes the empty-return outcome by name. It does not decide
  whether any of these other outcomes is a rejection, or whether the
  existing rejection trigger applies to them.**
  **An earlier version wrote this as the range `F1–F5c`**, which depends on an
  ordering across the `F5` sub-labels that no document declares — see §1.2.
- It does **not** assess any mechanism's coverage, which register v3 §5.7
  places after the process set is closed, and the frozen enumeration's §6.1
  shows it is not.
- It does **not** amend anything. §7 assesses; it does not determine.
- It does **not** advance G0a, and does not make F8 runnable.

## 9. PROVENANCE

**[V] Every clause cited here was read at its source for this document**, not
recalled, and every quotation was copied from the file rather than retyped
from memory. Where a document is silent, that silence is recorded as `[O]`.

**Sources, each cited in the body above.** Agreement v8 §0.1, §6.4, §6.5,
§7.2, §7.6, §7.8, §8.9, §10.5, §14.13, §14.14;
register v3 §3, §4, §4.2, §4.3, §5.7;
`…G0A_TWO_PROCESS_ENUMERATION.md` §§6.1–6.3, 6.7.

**[V] Source measurements, as read.** Agreement v8 SHA-256 `74F6B716…`;
register v3 corrected `AA63E58C…`; frozen enumeration `465F3754…`. Reported
drafting-environment measurements, not independently verified on the target.

**The search at §1.4 established a narrower result than the draft it
first supported.** The case-insensitive scan for *prohibit* across agreement
v8 returned every occurrence, and each was examined and classified. **What it
licenses is that agreement v8 nowhere uses the phrase *prohibited durable
artifact*.** It does **not** license the wider claim the first draft drew from
it — that no clause states what a rejection may leave behind — because
§10.5 does state an output rule without using that phrase. **A complete
search over one phrase is not a complete search over a concept**, and the
first draft treated it as one. Had the scan been skipped, the honest record
would have been *"not found"* rather than *"not present"*; having been run, it
still had to be read for what it covered.

**THE TERM-AUDIT'S COUNTING RULE, STATED SO THE FIGURES CAN BE
REPRODUCED.** Correction 13 introduced a mechanical sweep over the term
*allowlist*, and correction 14 made it case-insensitive. Its figures were
reported without their counting rule, which the CEO correctly identified as
leaving them uninterpretable. The rule:

- The unit counted is **a line**, and one line may hold more than one
  occurrence — so **lines and occurrences are different totals** and both are
  reported.
- The three categories are **mutually exclusive**, tested in this order,
  first match winning: **REGISTER** (the line sits at or below this
  correction register's header), then **WITHDRAWN** (outside the register and
  part of a withdrawal notice), then **BODY**.
- Because REGISTER is tested first, **the WITHDRAWN count excludes anything
  inside the register**; quotations of withdrawn wording that appear in the
  register are counted as REGISTER.

**[O] THE FIGURES THEMSELVES ARE NOT RECORDED HERE, AND THE REASON IS THE
SAME ONE THAT KEEPS THE HASH OUT.** An earlier version of this section
carried a table of counts. **Every one of them was stale before the section
was finished**: the audit counts occurrences of *allowlist*, the correction
register is full of them, and each correction that records an audit finding
adds more. A count of a document, written inside that document, **cannot
survive its own next edit** — the error of the frozen enumeration's items 11
and 12, repeated in this file.

**The counts are therefore reported where the hash is reported: in the
session record of the revision they were measured on, tied to that
revision's SHA-256.** The method above is what makes them reproducible; the
figures belong to a named revision, not to this section.

**And one correction to the figures as they were previously reported.**
*"46 occurrences"* was the **line** count; the occurrence count was higher,
because a line may hold more than one. The categories were mutually
exclusive as implemented, but the report did not say so and mixed the two
units. **A measurement reported without its method is not a measurement** —
the audit-record counterpart of this document's rule about statements and
the checks behind them. Both corrected on the CEO's findings of
2026-12-01.

**Corrections, all dated 2026-12-01 local / 2026-12-01 UTC.** Items 1–8
arise from the CEO's review of the 434-line draft; item 9 from the full-file
read that followed it; item 10 from the CEO's review of the 688-line
revision; items 11 onward each name the review they arose from. **An earlier
version of this header attributed all of them to the
434-line review**, which stopped being true when item 10 was added — the
stale-attribution counterpart of the stale counts this project keeps
finding.

1. **§1.4's hinge was too wide.** It denied that any clause defines what is
   prohibited on a rejection path; agreement v8 §10.5 states an output rule.
   Restated as a block quotation at the width the evidence supports — no
   independently declared, path-complete allowlist supplies F8's criterion —
   and the defect in §10.5 for F8's purposes recorded as **dependence, not
   absence**.

2. **§1.5 added.** The draft never said **which** allowlist, leaving open
   whether F8 shares C9's artifact permissions. Three **identified**
   positions are now named and none adopted — identified, not exhaustive —
   with the warning that position 2 is half of the transfer
   §0.3 prohibits and that an allowlist adopted silently decides it.

3. **§2's ruling withdrawn and the question referred.** Grounds (a) and (b)
   were labelled `[V]` and neither establishes that an empty return is a
   **rejection**: (a) read a list position as a classification; (b)
   establishes non-admission, which is the thing in question. Ground (c) was
   `[A]` and stays `[A]`. The trigger wording is now the referral at §2.5
   rather than a presentational note.

4. **§3.3's process-survival assertion withdrawn.** *"It must survive the
   process that declared it"* does not follow from the no-parameter-clearing
   requirement; an external control state or a live declaring process would
   also satisfy it. The automatic F8-path conditional was withdrawn with it,
   because whether such writes are the **rejected response's** artifacts is
   for the architecture decision. A duty to determine, not a predicted
   outcome, replaces it.

5. **§4.1(c) withdrawn, retained as withdrawn.** It argued a C7-generated
   artifact would violate F8 by existing — **applying as defined the very
   term §1.4 establishes is undefined**, two sections after establishing it.
   Grounds (a) and (b) are clause text and carry the ruling alone.

6. **§5 split into §5.1 and §5.2**, with §5.1 new: component 3's *no write to
   a durable path at all* against agreement v8 §10.5's permitted §7.8 record.
   Recorded independently, with a closing note that neither resolves the
   other.

7. **Agreement v8 §10 cited as §10.5 throughout.** The containment invariant
   sits in §10.5; citing the parent section was imprecise. Found by the CEO.

8. **Consequential repairs made in the same pass**, each caught by
   enumerating the dependents of corrections 1–6 **before** editing rather
   than after: the title (*three rulings* → *two rulings and one referral*),
   §0.1's table row, §0.3's consequence paragraph, §3's and §4's heading
   numbering (dropped, since ruling numbers go stale), §3.2's *three
   rulings*, §4.2's *three grounds*, §6's *three outcomes*, §8's *the CEO
   named three*, and §2.4 and §2.5 placed in order after the insertion put
   them the wrong way round.

**What correction 8 is doing in this list.** Every previous round in this
project has had a correction invalidate a neighbouring sentence, discovered
afterwards. This round the dependents were listed first and fixed in the same
pass. **§2.4/§2.5's ordering was still wrong**, and was caught by re-reading
the section map rather than by the enumeration — so the practice narrowed the
failure without eliminating it.

9. **Found on the full-file read, after corrections 1–8 were applied.**
   §6's opening paragraph still asserted that §3.3's conditional places a
   future suspension mechanism inside F8's scope — **a conclusion correction 4
   had withdrawn in the same round.** Correction 8's enumeration of dependents
   had not reached it, because §6 does not mention the suspension by any of
   the words the enumeration searched for. Repaired, and the withdrawal
   recorded in §6 itself rather than only here. Found with it: §3.3's heading
   still read *RULING* for a section that rules nothing; §1.5 cited
   *agreement §7.6* without the version, against §0.2's own convention;
   §1.3 said the rulings below *enlarge what must be exercised*; three
   paragraphs carried ragged line breaks from earlier replacements; and §2.3
   and §5.1 each had a sentence that did not parse on being read aloud.

**What correction 9 says about correction 8.** Correction 8 claimed the
dependents of corrections 1–6 were enumerated **before** editing, and they
were — by searching for the words those corrections changed. **§6 restated a
withdrawn conclusion without reusing any of its words**, so a text search
could not find it. The enumeration catches renamed things; it does not catch
**paraphrased** ones. Only reading the whole document did, which is why the
CEO required it.

10. **Found on the CEO's review of the 688-line revision, 2026-12-01.** Two
   substantive over-claims and six wording risks. **(a)** §2.2 called the
   empty return *"a third category, distinct from both pass and failure"*;
   the quotation establishes only **not a pass**, and an outcome can be
   separately reported and still be a failure for another purpose. Replaced
   by a four-step evidence statement that proves no negative the clause does
   not state. **(b)** §0.3 implied the C9 list was the decisive missing
   evidence for §2; even if admissible it enumerates C9's paths and would
   not classify the empty return under F8's trigger. The prohibition and the
   classification gap are now stated as two separate things, neither
   substituting for the other. **(c)** §1.2's *"C6 §6.4 failures"* prejudged
   F6's classification — now *the C6 fixture paths*, with the same change at
   §4.1(b) and §5.2. **(d)** §1.4's hinge said agreement v8 §10.5's branches
   *"do not cover every non-admitting outcome"*; narrowed to *not expressly
   extended*.
   **(e)** §2.4's *"nothing to compare against"* was wrong about F8's
   mechanism — component 1 always supplies a baseline; what is absent is a
   declared permitted-artifact expectation. **(f)** §4.2 said the C7 artifact
   question *"is C7's and the allowlist's"*, which reads as an allocation
   §0.1 bars; now *outside F8 and remains to be assigned*. **(g)** §1.5's
   *"three positions"* risked closing the question by enumeration — now
   *three identified positions*, not exhaustive. **(h)** §6 and §7's
   *halt-persistence mechanism* could revive the withdrawn durability
   assumption — now *suspension mechanism, if specified* throughout.

**What item 10(a) and 10(b) have in common with items 1, 3, 5 and 9.**
Every one of them is the same error: **a conclusion stated wider than the
clause that supports it.** 10(a) proved the empty return is not a failure
from a clause saying only that it is not a pass; 10(b) made a prohibition
carry a causal claim it does not support. **The document's own governing rule
covers both** — no statement outruns the check that backs it — and the rule
keeps being broken in the same direction, toward conclusions that are
tidier than the evidence.

11. **Found on the CEO's review of the 782-line revision, 2026-12-01.**
   **(a)** §2.3 said §0.3 *"shut out the one clause that names the empty
   return"*. **Agreement v8 §6.4 requirement 6 names it too, and §2.1 quotes
   it.** What §0.3 excludes is the C9 seven-path enumeration as evidence of
   F8's scope. Replaced with the CEO's formulation. **(b)** §2.5's conditional
   assumed that settling the trigger as *non-admission* would expressly cover
   the empty-return outcome. It need not. The paragraph now has **three
   branches**, the third being a decision that changes the term without
   stating how this outcome is treated — which would reproduce the present
   problem under a different label. §7's trigger row is tightened to match:
   the decision settles §2.3 **only if** it states how the outcome is
   treated.

**Item 11(a) is the first correction in this document that is not an
over-claim about the evidence.** It is an over-claim about **this document's
own prohibition** — a sentence that made §0.3 wider than §0.3 is, and in doing
so contradicted §2.1 three sections earlier. **The governing rule applies to
internal citations exactly as it does to clause citations**, and nothing in
the correction history had tested that until now.

12. **§6 allocated what §4.2 and §8 refuse to allocate.** Its handoff
   paragraph was headed *"To the allowlist, declared independently"* and said
   §1.5 *"must say which allowlist is doing the supplying"*. The heading hands
   the residual questions to the allowlist; the phrasing presumes an
   allowlist supplies F8's criterion, which §1.5 holds open. The paragraph
   also implied every future suspension mechanism needs an F8 allowlist
   entry, bypassing §3.3's prior determination. Replaced with the CEO's
   wording: the questions require a determination **somewhere**, which
   allowlist **if any** supplies the criterion is §1.5's question, and this
   document assigns none of them. Found by the CEO on the review of the
   827-line revision.

**Two residuals of correction 12, found on the targeted dependency read
of §§3.3, 4.2, 6 and 8 that the CEO required after it.** §8's
non-allocation bullet named **two** of §6's three residual questions,
omitting the suspension one; and §8's first bullet said this document does
not say *which allowlist F8's criterion should come from*, which still
presumes one does. Both repaired, and both are correction 12's own wake —
the fourth time in this document that a correction has left a neighbouring
statement inconsistent with it.

**Item 12 is item 9's failure mode in a second location, and the
difference is instructive.** Item 9 was a **paraphrased** survival of a
withdrawn claim, which a phrase search could not find. Item 12 is a
**heading** — four words that allocate — sitting directly above text that
says nothing is allocated. **Neither a phrase search nor a dependent
enumeration finds either**, because both corrections (10(f) at §4.2 and the
§8 addition) introduced the refusal without re-reading the section that had
been doing the allocating all along. §6 has now been the site of two
separate inconsistencies with its own document, both caught by the CEO's
full read rather than by any check of mine. **§6 is this document's weakest
section and should be read first on any later pass.**

13. **The surviving allocation at §2.4, and three more the CEO did not have
   to name.** §2.4's closing paragraph still read *"Recorded and left to the
   allowlist"* — an appointment of an owner, contradicting §§4.2, 6 and 8 and
   §1.5's open position. Replaced with the CEO's wording. **§7's row heading**
   *"Which allowlist supplies F8's criterion"* likewise presumed one does; now
   *Allowlist position for F8's criterion*. A sweep of **every** occurrence of
   *allowlist* in the file, run instead of reading named sections, then found
   three more presuppositions the CEO's review had not reached: **§0.1's
   table** answered *criterion content* with *"the independently declared
   allowlist"*; **§1.5** spoke of *"a determination of F8's allowlist"*, which
   presumes F8 has one; and **§5's opening** said *"the allowlist must not be
   allowed to dispose of both"*. All five repaired. Found by the CEO (two) and
   by the sweep his finding prompted (three).

**WHY THE SWEEP FOUND WHAT THE TARGETED READ DID NOT, AND WHAT THAT
MEANS FOR THIS DOCUMENT'S CHECKS.** Correction 12's targeted read covered
§§3.3, 4.2, 6 and 8 — the sections the CEO named. **§2.4 was a dependency
named inside §6's own replacement paragraph**, and reading the named sections
rather than following their references missed it. The sweep that replaced
that method is mechanical: it enumerates every occurrence of the term and
counts them by **location**, under the priority rule stated above. **A
separate semantic review** then determines whether an occurrence is live, a
refusal, or a quotation of withdrawn wording.

**Two things about that pair of classifications, both corrected on the
CEO's finding.** First, an earlier version of this note described the
mechanical sweep as itself classifying occurrences as *live, refused, or
quoted-as-withdrawn*. **It does not** — REGISTER/WITHDRAWN/BODY is a
statement about where a line sits, not about what it asserts, and a register
line can contain a live statement, a refusal or a quotation. The two systems
are now separated. Second, **the semantic review was performed on the BODY
occurrences only.** The register's occurrences were not individually
reviewed for live assertions, and this note no longer implies they were.

**The arithmetic, stated rather than summarised.** The CEO's targeted
review of §§3.3, 4.2, 6 and 8 found **two** defects. The sweep his finding
prompted then found **three** further presuppositions, at §0.1, §1.5 and §5.
**Combined: five.** An earlier version of this note said the sweep *"found
two and a half times as many defects as the reading did"*, which divides the
combined five by the targeted two — **comparing the combined total against
one of its own parts.** The sweep found three; it did not find two and a half
times two. Corrected on the CEO's finding.

**The lesson, which survives the arithmetic error.** Recorded for the
next document rather than only for this one: **when a document's corrections
turn on a single term, audit the term, not the sections** — and audit it
case-insensitively.

14. **§1.5's heading, and the sweep's own blind spot.** The heading read
   *WHICH ALLOWLIST, AND THE TRANSFER THIS QUESTION COULD SMUGGLE BACK IN* —
   *which allowlist* presupposing that one exists or must supply F8's
   criterion, which is exactly what the section holds open. **The body was
   more careful than the heading.** Now *WHETHER AN ALLOWLIST SUPPLIES F8'S
   CRITERION, …*, in the CEO's wording. Found by the CEO on the review of
   the 912-line revision.

**WHY CORRECTION 13's SWEEP COULD NOT HAVE FOUND IT: THE AUDIT WAS
CASE-SENSITIVE.** The sweep enumerated occurrences of *allowlist* in lower
case. **§1.5's heading set the term in upper case**, so the sweep could not
see it — and a heading asserts as loudly as a sentence, which item 12
established when a four-word heading allocated what the paragraph beneath it
refused. A mechanical audit replaced a reading because it was exhaustive;
**it was not exhaustive, and it reported no defect in the one place it could
not see.** Re-run case-insensitively, it returns §1.5's heading immediately.

**An earlier version of this note said *"every heading in this document
is upper case"*.** **It is not true**: §§1.1, 2.1 and 3.1, among others, are
mixed case. The finding survives at its proper width — the sweep missed an
**upper-case occurrence in a heading** — but the explanation generalised past
its evidence, which is this document's recurring error appearing inside the
account of its own checks. Found by the CEO on the review of the 1,035-line
revision.

**And the case-insensitive re-run found one more, in the same table as
correction 13's §0.1 repair.** §0.1 answered the **Ownership** question with
*"Architecture closure, step 5½ of the order"*. **The approved work order has
six steps and no step 5½.** The CEO ruled that architecture closure falls
between F8 scope and the matrix, so the **position** is right; the
**number was mine, formatted to look like a citation.** Now stated as its
position rather than as a step number. Found by me on the re-run, not by the
CEO.

15. **Three audit-record defects, none a live contradiction.** **(a)** The
   term-audit's figures were reported without a counting rule, so *"46 total,
   22 register, 4 quoted-as-withdrawn, 20 body"* could not be interpreted —
   the categories add up only if they are mutually exclusive, which the
   report never stated, and the total was a **line** count presented as an
   occurrence count. The rule and both totals are now stated above. **(b)**
   Fixture **ranges** were used where the sub-labels make a range ambiguous:
   §8's *`F1–F5c`*, and §1.2, §4.1(b) and §5.2's *`F1–F7`*, which elides F5a,
   F5b and F5c. Checked at source: register v3's suite is **ten fixtures —
   F1, F2, F3, F4, F5a, F5b, F5c, F6, F7, F8** — and while the register does
   use range notation for the whole set (*"F1–F8 of §4"*), no document
   declares an ordering across the `F5` sub-labels. All ranges replaced by
   enumeration, and §1.2 now carries the fixture table. Both found by the CEO
   on the review of the 939-line revision.

   **(c) Found by me while repairing (a).** Every *"longest line"* figure
   reported for this document and for `…G0A_TWO_PROCESS_ENUMERATION.md` was
   produced by a byte-based scan and reported as a **character** count. Since
   a multi-byte character counts as several bytes, the scan **over-reports**
   and so produces false positives but **never false negatives** — no
   overlong line was ever missed, and no figure in either document depends on
   it. The reported widths were nevertheless in the wrong unit. Re-measured,
   every prose line in this file is within an **eighty-character** target,
   where *character* means a **Unicode code point** as counted by Python's
   `len()`. **That target is a drafting convention of mine, not a project
   rule, and code points are not display columns**: a wide or combining
   character would make the displayed width differ from the count. **No
   figure is given, deliberately**: the first draft of this note stated one,
   and the very edit that repaired the overlong line made it wrong — a
   line-width measurement goes stale on the next edit, the error of the
   frozen enumeration's items 11 and 12 once again. **The same error as (a)
   in a different measurement**: a figure given without its unit, and then a
   figure given where none was needed.

   **Labelled (c), and its unit named, on the CEO's findings of
   2026-12-01.** An earlier version set this paragraph unnumbered after item
   15 under the heading *"a third audit-record defect"*, while item 15's own
   headline still said *two* — and described the target as *eighty-column*,
   a display unit the measurement never tested.

**Item 15 is the first round in which the CEO's findings were about the
RECORD rather than the reasoning.** No scope ruling changed, no allocation
was found, and no clause was misread. What was wrong was **how the document
reported its own checks** — an audit whose figures could not be reproduced,
and a fixture notation that was readable but not verifiable. **This document
spent six rounds learning not to outrun its evidence; item 15 is the same
rule applied to the evidence about itself.**

16. **Three defects in §9's account of its own audit.** **(a)** The
   case-sensitivity note claimed *"every heading in this document is upper
   case"* — untrue, as §§1.1, 2.1 and 3.1 show. Narrowed to the fact that
   §1.5's heading set the term in upper case. **(b)** The note described the
   mechanical sweep as classifying occurrences *live / refused /
   quoted-as-withdrawn*, conflating that **semantic** judgement with the
   sweep's **locational** REGISTER/WITHDRAWN/BODY counting. Separated, with
   the further admission that the semantic review covered **body occurrences
   only**. **(c)** *"Two and a half times as many defects as the reading
   did"* divided the combined five findings by the targeted review's two —
   comparing a total against one of its parts. The arithmetic is now stated:
   two from the targeted review, three from the sweep, five combined. All
   three found by the CEO on the review of the 1,035-line revision.

17. **The audit's count table removed.** The CEO observed that the table
   described an earlier revision, since the correction register has grown.
   **It was worse than stale: it was unstaleable.** The audit counts
   occurrences of *allowlist*, and every correction that records an audit
   finding adds more — so a count written inside this document is wrong
   before the section containing it is finished. **The counts now go where
   the hash goes: the session record, tied to a named revision.**

**Item 17 is the enumeration's §9 problem a second time, and I did not
recognise it.** `…G0A_TWO_PROCESS_ENUMERATION.md` §9 states plainly that a
document's own hash cannot appear inside it, and reports measurements
outside. **A count of the document's own contents is the same kind of
quantity**, and I put it in a table anyway. **The frozen enumeration's items
11 and 12, and this register's items 15 and 17, are instances of one error:
a figure about the document, recorded in the document.**

**An earlier version of this note read *"Items 11, 12, 15 and now 17 are
one error with four instances"*.** Under §0.2's own convention a bare item
number is **this** document's, and this register's items 11 and 12 are the
§2.3 citation slip and the §6 allocation — neither is a figure. The note
meant the frozen enumeration's items 11 and 12 and did not say so. **And the
count was wrong as soon as 15(c) was labelled**, which is a further instance
of the error the note describes. No count is given now.

18. **Four defects in the register's own bookkeeping, found on the CEO's
   review of the 1,101-line revision and on the dependency check it
   prompted.** **(a)** 15(c) stood unnumbered after item 15 while item 15's
   headline said *two* defects — now labelled (c) and the headline says
   *three*. **(b)** 15(c) called its target *eighty-column*, a display unit
   the measurement never tested; it measured Unicode code points, and now says
   so, and that the target is a drafting convention rather than a project
   rule. **(c)** Two passages each called themselves the **fourth**
   repetition of the frozen enumeration's stale-figure error — an ordinal
   collision, both now non-ordinal. **(d)** Item 17's note cited *"items 11,
   12, 15 and 17"* meaning the frozen enumeration's 11 and 12, which §0.2
   reads as this register's. (a) and (b) found by the CEO; (c) and (d) found
   by me while checking the dependents of (a).


19. **The CEO's two rulings of 2026-12-01, on the review of the 1,133-line
   revision.** **(a)** *Recorded too broadly; corrected at item 20.* §2.5's
   trigger decided: **branch 1**, non-admission,
   expressly including the empty-return outcome. Recorded at the new §2.6
   with what it decides and what it does not, and applied to the title,
   §0.1's table, §0.3, §1.5's closing paragraph, §5.2, §6, §7's two rows and
   §8. **§§2.2–2.5 are left as they were**, because they record what the text
   establishes and how the question came to be referred, and the ruling
   changes neither. **(b)** This register's notes reordered so each follows
   its own item, at the CEO's direction. Moved unchanged and in their
   existing relative order, and verified mechanically: the register's
   non-blank lines are identical as a multiset before and after, and the
   text before and after the register is unchanged byte for byte. Every
   positional word inside a moved note was checked by hand; none needed
   changing.

20. **The trigger ruling was recorded too broadly, and the breadth was
   mine.** §2.6 recorded the ruling as *"after any non-admission above"*.
   The CEO's clarification of 2026-12-01: the decision includes the
   empty-return outcome and is **not** intended to settle every other
   non-admitting outcome. Redefining the trigger would have brought F1, F2,
   F3, F4, F5a, F5b and F5c under a classification no one had applied to
   them, contradicting §8, which leaves their outcomes unruled. **The cause
   was the decision option I put to the CEO, which bundled two decisions —
   include the empty return; redefine the trigger — into one choice**, and
   §2.5's branch list, which never offered keeping *rejection* and adding the
   empty return by name. Corrected: §2.6 records the ruling as made; §2.5
   records the omitted branch and qualifies its claim that the question
   turned on the word; §§0.3, 6, 7 and 8 follow; item 19(a) is marked. §2.6's
   tag changed from `[V]` to `[R]`, agreement v8 §0's tag for a ruling. The
   §7 first-row wording was also repaired for readability. Found by the CEO
   on the review of the 1,207-line revision.

   **Item 20 is the governing rule broken in a new place: a decision put
   wider than the decision being asked.** Every earlier instance in this
   register was a conclusion wider than its evidence. Here the evidence was
   sound and the **question** was too wide — the CEO answered what he was
   asked, and what he was asked carried a scope change he had not been asked
   about.

21. **Wording, sequencing and tags, on the CEO's review of the 1,266-line
   revision.** **(a)** §6 put the register v3 revision *"before anything
   else"*, ahead of Step 5's own freeze; it now follows the freeze, in the
   CEO's wording. **(b)** §7's trigger row said *"no other outcome's status
   changes"*, which could be read as establishing that no other outcome is a
   rejection; replaced with the CEO's wording, which says their
   classification is unchanged and still governs. **(c)** §8 said the ruling
   *"does not reach these outcomes"*; replaced with the CEO's wording, which
   says it does not decide whether they are rejections. **(d)** §2.6 carried
   the same overstatement as (c) — the ruling *"does not reach any other
   non-admitting outcome"* — and now says the ruling does not, **by itself**,
   bring one into scope. Found by me while checking (c)'s dependents.
   **(e)** Tags retagged to agreement v8 §0's meanings: of 71 tag uses, 8
   `[R]` and 1 `[A]` were kept and 62 removed, each removal checked against its
   target line, with no line added or lost. The convention is now stated in
   §0.2. The frozen two documents were not retagged; their inconsistency is
   drafted as a deferred-fixes entry outside this document.

22. **Found on the final full-document read after item 21's corrections.**
   **(a)** §6's matrix paragraph described F8's path set as *"the set of
   non-admitting outcomes"* that agreement v8 §6.4 and §14.13 generate —
   **the broadening corrected at item 20, restated without the word
   *trigger***, which no search for the corrected wording would find. It now
   says F8 covers the rejections those clauses generate and the empty-return
   outcome by name, and that which other outcomes are rejections is not
   decided here. **(b)** §8 called F1–F5c *"§6.4's other non-admitting
   outcomes"*, and §2.6 spoke of *"any other non-admitting outcome above F8"*,
   labelling outcomes this document leaves unclassified; F2's fixture is a
   compliant payload, whose correct outcome would presumably be admission.
   Both now name the outcomes without classifying them. **(c)** §6 and §8
   cited the frozen enumeration's §6.1(a), §6.1(b) and §6.2 as bare
   section numbers, which §0.2 reads as this document's and which this
   document's practice would suggest were agreement v8's. Now named.
   **(d)** §2.6 and item 21 each ran directly into a `---` rule with no blank
   line, which in Markdown turns the preceding line into a heading.
   **(e)** §9's register header apportioned items 1–10 only; it now says
   items 11 onward name their own review. Ragged breaks at §§1.5, 3.2 and
   4.1(b) repaired. **(f) Found and not changed:** §0.2 says every reference
   to another document names it, but many bare references to agreement v8's
   sections rely on the passage having named agreement v8 earlier. None
   collides with a section number of this document, so none is ambiguous in
   practice, but §0.2 is not accurate as written. Whether to restate §0.2 or
   expand the references is the CEO's decision. All found by me.

   **(a) is item 9's failure mode again, in §6 again.** Item 9 was a
   paraphrased survival of a withdrawn conclusion, item 12 a heading that
   allocated, and (a) a paraphrase of a corrected scope. All three sat in
   §6, and none was findable by searching for the words that had been
   corrected.


23. **The cross-reference convention adopted, after a collision check, on the
   CEO's direction of 2026-12-01.** §0.2 now states the CEO's convention
   verbatim: a passage may name agreement v8 once and cite its sections bare
   thereafter, provided no reference can be confused with a section of this
   document; an ambiguous number names its document; the frozen enumeration
   is always named. **The convention was adopted only after the check its
   first sentence conditions it on.** The check found fourteen passages citing
   agreement v8 sections without naming agreement v8 anywhere in the passage
   (§§1.4, 1.5, 3.3, 4.2, 5.1 twice, 5.2 twice including its heading, 8, and
   register items 1, 6, 7 and 10); each now names it at its first reference.
   Re-run at paragraph level, **no bare reference to agreement v8 lacks a
   naming earlier in its passage, and none uses a number that is also a
   section here.** The quotation rule was widened from block to all
   quotations, and a sentence added requiring the quoting sentence to name the
   source where a quoted number also exists here; the three quoted references
   that meet that description already did. Found and made by me, on the
   CEO's direction.

---

## 10. FREEZE

**[R] Frozen 2026-12-01 15:19 local (America/Jamaica, UTC−05:00) / 2026-12-01
20:19 UTC**, on the CEO's direction of 2026-12-01: apply the §0.2 convention,
run the final consistency check against the exact revision, confirm its hash
and line count, then freeze.

**What the final check covered**, on the revision immediately before this
section was added: no CR bytes and no byte-order mark; no prose line over
eighty code points; register items 1–23 contiguous; no `---` rule directly
under a line of text; `[R]` and `[A]` used only as §0.2 states; sections in
order; no live allocation of a residual question; no live statement that F8's
trigger is non-admission; and both conditions of §0.2's convention met, by a
paragraph-level collision check. **Adding this section changed the text the
check ran on**, so the structural checks were re-run after it was added.

**Frozen means the text is fixed, not that its open items are closed.** §1.5's
allowlist question, §2.4's permitted-artifact gap, §3.3's suspension
mechanism, §4.2's C7 residual, and §5's two questions all remain open, as
recorded. Freezing determines no permission, assigns no ownership, closes no
path set, and authorises no step 6 matrix.

**The CEO had not independently inspected this text at the time of
freezing.** The freeze rests on the checks above and in item 23, and on the
review rounds recorded in §9.

**[O] This document's own hash cannot appear inside it.** Its SHA-256, line
count and byte count are reported in the session record in which this freeze
was made, as drafting-environment measurements not independently verified on
the target. **This document exists in the Claude project mirror only.** It is
not installed in `docs/`, and under filesystem-is-source-of-truth it may not
be cited as filesystem-existing until its installation is confirmed.

**Next, in the agreed order:** revise register v3 to record the CEO's ruling
at §2.6; then architecture closure; then step 6.

---

**Nothing in this document authorises tooling, acquisition, provider
assessment, D1/D2 access, hypothesis generation, mechanism selection,
allowlist declaration, artifact-ownership assignment, agreement amendment, or
gate advancement.**
