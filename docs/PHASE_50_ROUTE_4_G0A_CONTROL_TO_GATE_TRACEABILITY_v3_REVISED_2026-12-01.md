# PHASE 50 — ROUTE 4 — G0a CONTROL-TO-GATE TRACEABILITY REGISTER, v3

## G0a ARTIFACT — findings only, not an agreement revision

Revised 2026-11-24 under the CEO's four further points. Supersedes v2.
**Agreement v8 is untouched and remains approved at G0.**

**Revised 2026-12-01 local (America/Jamaica, UTC−05:00) / 2026-12-01 UTC, to
record one CEO ruling on F8's trigger and the changes it requires, and for no
other purpose.** Supersedes
`docs/PHASE_50_ROUTE_4_G0A_CONTROL_TO_GATE_TRACEABILITY_v3.md` (SHA-256
`AA63E58C…`), **confirmed present in `docs/` by the CEO's read-only check of
2026-12-01**. Every other line of that revision is carried unchanged. **This
revision was not in `docs/` at that check** — see *What changed on
2026-12-01*, below.

Authorises nothing. No candidate assessed, no tooling designed or authorised,
no acquisition, no D1/D2 access. **No first X acquisition until C1, C2, C5 and
C6 have passed implementation verification** — G9 is an operational deployment
gate, not the first occasion those controls are exercised.

### What changed in v3

| # | Change |
|---|---|
| 1 | **§4.1 — F5a's oracle.** Its expected count is now a literal declared when the fixture is authored, never computed at run time, so the test cannot reproduce the implementation's own truncation error in its reference. |
| 2 | **§4.2 — F8's criterion is baseline-relative.** "No artifact exists" could pass or fail for the wrong reason. Replaced with *creates, modifies or leaves behind no prohibited durable artifact*, measured against a pre-run snapshot — **plus** write-set evidence, because a partial write followed by cleanup leaves no filesystem trace yet still put rejected data on disk. |
| 3 | **§4.3 — shared mechanism, unshared scope.** C9's audit observes the *inspector*; F8 concerns the *acquisition and validation pipeline*. One mechanism may serve both, but coverage is per process and per write path and must be evidenced separately. **This produces an ordering requirement: the process set must be enumerated before the mechanism is chosen** (§5.7). |
| 4 | **Two corrections** — C1's provider row now reads *disconfirmation only*; §5.6's dangling reference to a non-existent "§0" is corrected to §1.2. |

Carried from v2 and accepted: the decomposed invariant (§1.2), the **AC**
category and its sub-distinction (§2), the narrowed C9 wording (§3), the
ten-fixture suite (§4), G5a (§5.2), G7 probes i–v (§5.3), the five-field
register and the standing sweep (§5.5, §5.6).

### What changed on 2026-12-01

**[R] The CEO's ruling of 2026-12-01, recorded here:** F8's trigger covers
**any rejection above, and expressly includes the empty-return outcome**
(F6). The ruling is set out, with what it decides and what it does not, in
`…G0A_STEP_5_F8_FORMAL_SCOPE.md` §2.6 (frozen 2026-12-01, SHA-256
`77B17EE9…`).

| # | Change |
|---|---|
| 1 | **§4, the F8 row.** The trigger keeps *any rejection above* and adds the empty-return outcome of F6 **by name**. |
| 2 | **§4.2, the criterion's subject.** It read *the rejected response*. On the empty-return path that phrase has no referent, because the empty return is included by name and **not** classified as a rejection; left unchanged, the inclusion would give F8 a path with no subject. It now reads *the rejected response — or, on the empty-return path, the empty-return response*. **Approved by the CEO on 2026-12-01, within the boundary stated below.** |
| 3 | **F8's summary statements name both paths**, on the CEO's direction of 2026-12-01. The F8 row's requirement label now reads *Rejection and empty-return responses must leave no prohibited durable artifact*; §4's closing sentence names both paths; and §4.2(3) states why write-set evidence is needed on the empty-return path too. Passages describing payload leakage from rejected data stay rejection-specific. |

**The boundary on change 2, as the CEO stated it.** Naming the empty-return
response as the criterion's subject makes the ruling operational. It does
**not** decide:

- what artifacts are permitted for an empty return;
- whether an empty return is a rejection or a failure;
- what the complete prohibited-artifact set is; or
- whether any particular write is permitted.

Those remain open.

**What this revision does not do.**

- It does **not** redefine *rejection* as *non-admission*.
- It does **not** classify the empty return as a rejection, or as a failure
  under agreement v8 §10.5.
- It does **not** reclassify any other outcome. Whether F1, F2, F3, F4, F5a,
  F5b or F5c triggers F8 still depends on whether its outcome is a
  rejection. F7's off-grid outcome is a rejection by agreement v8 §14.13's
  own wording, and `…G0A_STEP_5_F8_FORMAL_SCOPE.md` §3.2 rules it within
  F8's scope; this revision does not alter that.
- It does **not** change F8's criterion beyond change 2's subject and change
  3's added rationale in §4.2(3). The criterion's three components are
  unchanged: it remains baseline-relative and requires both artifact
  comparison and write-set evidence (§4.2). This revision does **not**
  supply a permitted-artifact expectation for the empty-return path; that
  remains open.
- It does **not** touch component 3's *no write to a durable path at all*,
  whose reading against agreement v8 §10.5's permitted §7.8 record is an
  open question in `…G0A_STEP_5_F8_FORMAL_SCOPE.md` §5.1.

**An earlier draft of this revision left the F8 label, §4's closing sentence
and §4.2(3) rejection-only**, reasoning that they describe the rejection
hazard and that the empty return carries no payload to leak. The CEO
corrected that on 2026-12-01: **an empty return carrying no payload does not
establish that it cannot create, modify or leave behind a durable
artifact**, and where a passage summarises F8's full requirement it must name
both paths. Change 3 applies that.

**[V] The predecessor is present in `docs/`, under its plain name.** The
CEO's read-only check of 2026-12-01, run against the verified repository
root `C:\Users\dagma\APEX_ULTRA\apex_ultra`, listed
`docs/PHASE_50_ROUTE_4_G0A_CONTROL_TO_GATE_TRACEABILITY_v3.md` with SHA-256
`AA63E58C2C1348D1CA6DA3D3AD0BC30D5A795F51EB2AB92C73AB535A69EF07F7` — the
corrected text this revision supersedes. The repository installs each
corrected revision under its plain canonical name. `…_v3_CORRECTED_v3.md`
was the drafting environment's name for the same bytes, and an earlier draft
of this revision cited that name. **This revision was not in `docs/` at that
check.**

**An earlier draft of this paragraph recorded the predecessor's presence as
not established**, because it could not be checked from the drafting
session. A first attempt at the CEO's check ran outside the repository and
printed a count of zero from a failed lookup; that result established
nothing and was not read as absence. The guarded re-run established
presence.

**Two files share the predecessor's name and differ.** The project mirror's
`…TRACEABILITY_v3.md` is the **pre-correction** text — it still carries the
withdrawn *"all six rejection paths"* sentence — and is **not** this
revision's predecessor. A byte-exact copy of the repository's file is in the
project mirror under a distinct name,
`MIRROR_COPY_docs_G0A_TRACEABILITY_v3_AA63E58C.md`; the project store
reported the same SHA-256 for it. **The project mirror is not the
repository's canonical record, and the hash, not the name, identifies the
predecessor.**

---

## 1. THE ROOT CAUSE, AND WHAT THE INVARIANT ACTUALLY RESTS ON

**1.1 Active is not tested.** Gate G9 reads *"First X acquisition … with C5,
C6, C9 active"*. That is **deployment**, not verification, but it occupies the
position where a test would sit, so C5 and C6 scan as mapped while nothing
tests them. Same class as the G6/C9 omission corrected in v8, better hidden,
because the control's name does appear in a gate row.

**1.2 What §10.5's invariant depends on — corrected.** Not C6 alone:

| Component | Role in the invariant |
|---|---|
| **C6** | The **runtime payload-validation and rejection mechanism**. Checks every returned timestamp against the permitted bound and rejects the response whole. Its implementation is **unverified** and must be tested before acquisition. |
| **C2** | The **boundary margin** against the displacement and labelling risks inside its model — including the labelling error that C6 cannot see, because C6 checks timestamps *as returned*. |
| **§4's threat model** | The enumeration both of the above are sized against. |
| **C9** | Containment of what a breach exposes, after the fact. |

So the invariant depends on the **combined boundary design and its stated
assumptions**. This makes the C6 orphan finding more precise rather than
weaker: **C6 is the critical unverified runtime enforcement component**, and
the invariant has several dependencies of which it is one.

**1.3 Proposed remedy.** §12's gate table gains a **tests / operates /
decides** column. A control named only under *operates* is untested by
construction.

---

## 2. CATEGORIES

v1 used four. A fifth is needed, because v1 forced two different things into
one box.

| Code | Meaning | Established by |
|---|---|---|
| **IV** | Implementation verification | A gate, against fixtures through the production path |
| **OT** | Operational testing | A probe against a real provider; one-way only |
| **AC** | **Analytical claim** | **Review of a derivation against its stated assumptions** |
| **EA** | External assumption | **Nothing.** Declared, never established |
| **RL** | Residual limitation | Declared; no procedure removes it |

**Why AC is not EA.** Whether a provider will comply is genuinely external —
no procedure available to this project establishes it. Whether `38h + 2P`
follows from §4.1's components is a model claim with a derivation, and that
derivation can be reviewed. A gate cannot prove it; analytical review can
establish whether it follows from the stated premises. Collapsing the two
understated what is checkable.

**[A] One honest sub-distinction inside AC.** The envelope has a derivation
available. **§4's completeness does not** — no derivation establishes that a
threat enumeration is exhaustive. Both are AC, but only the first is reviewable
to a conclusion; the second stays a declared premise however long it survives.

---

## 3. CONTROL → GATE, EVERY COMPONENT

| Control | Component | Cat. | Gate | Status |
|---|---|---|---|---|
| **C1** | Emitted request carries explicit G, start and end | IV | **G5a** proposed | **ORPHAN** |
| **C1** | Provider honours the declared G | EA | C3 — **disconfirmation only** | assumption; C3 can **refute** it, never establish it |
| **C2** | First request's end bound = `boundary − M` | IV | **G5a** proposed | **ORPHAN** |
| **C2** | `38h + 2P` follows from §4.1 | **AC** | analytical review | **not a gate item** — see §2 |
| **C3** | Granularity fidelity (probe iv) | OT | **G7** | mapped |
| **C4** | Substitution (probes ii, iii) | OT | **G7** | mapped |
| **probe v** | Error specificity, where E2 asserted | OT | **G7**, after §5.3 | **ORPHAN** — G7 reads "i–iv" |
| **C5** | Spacing-check implementation | IV | **G5a** proposed | **ORPHAN** |
| **C5** | Blind to substitution | RL | — | declared in §5 |
| **C6** | The seven §6.4 requirements | IV | **G5a** proposed | **ORPHAN — critical** |
| **C6** | Labelling errors pass C6 | RL | — | declared; margin carried by C2 |
| **C7** | Fixtures 1 and 2, production path | IV | **G6** | mapped |
| **C8** | Freshness re-probe | OT | **G8** | mapped |
| **C9** | Static tests (i), (ii), (iv) | IV | **G6** | mapped (v8) |
| **C9** | Dynamic write-set audit (iii) | IV | **G6** | mapped (v8) |
| **§4** | Threat-model completeness | **AC** | — | declared premise; no derivation available |

**[R] C9 wording, narrowed as ruled.** C9's **acceptance procedure is
incorporated into G6**. That does **not** mean runtime controls named in later
operational gates have had their implementations verified — which is precisely
why naming C9 in G6 closed its gap, while C5's and C6's gaps need a separate
fixture gate.

**[R] F8 after the 2026-11-25 isolation decision.** The three-process
architecture was rejected and the two-process design adopted for review, so
there is **no structural isolation boundary behind F8**. Its acceptance
evidence is therefore **wholly dynamic**, and §4.2 requires **both** of its
components: **baseline-relative artifact comparison** and **write-set
observation**. Neither alone is F8's acceptance evidence.

**[R] The execution-path set over which F8 must establish its criterion
remains an open G0a item.** It must be **independently defined** and must
**not** be inferred from C9's audit scope. Agreement v8 §7.6 enumerates, **at
minimum**, seven execution paths for **C9's** write-set audit — pass, C5
failure, C6 failure, malformed-entry rejection, empty return, transport error
and an uncaught-exception path — and that is a **floor, not a closed set**.
§4.3 below holds that F8 and C9 may share a **mechanism** without sharing a
**scope**: a shared audit mechanism does not establish shared scope, and a
passing C9 audit can coexist with an F8 blind spot. **No count of paths is
assumed for F8 by this clause.**

**[V] Correction, 2026-11-26.** An earlier version of this clause stated that
F8's evidence depended wholly on the write-set audit "across all six rejection
paths of §4.2". Three errors: §4.2 establishes that F8's criterion is
baseline-relative and requires **both** artifact comparison and write-set
evidence — it enumerates **no** paths; the seven-path enumeration is in
**agreement v8 §7.6**, as C9's audit scope and as a minimum; and applying that
scope to F8 is exactly the inference §4.3 prohibits. Recorded rather than
silently replaced, since deriving a scope from an audit's own enumeration is
the self-confirming defect agreement v8 §7.6 names in the same clause.

**F8's acceptance evidence is a requirement, not a passed test.** The audit is
unimplemented and unrun, it remains **detection, one-way** (§2), and a clean
result would establish nothing about an unexercised path.

---

## 4. THE C6 FIXTURE SUITE — MAPPED, AND v1'S SET WAS INCOMPLETE

The CEO's requirement: map fixtures to all seven §6.4 requirements, so a suite
is not declared complete merely because it contains several adversarial
examples. Applying it to v1's six scenarios shows they covered **four of
seven**.

| §6.4 req. | Requirement | v1 coverage | Fixture |
|---|---|---|---|
| **1** | Predicate over **every** element | **MISSING** | **F1** — out-of-bounds entry positioned **mid-payload**, neither first nor last. The core universality test, and v1 had no fixture that forced it |
| **2** | No reliance on ordering | covered | **F2** — compliant payload delivered unordered |
| **3** | Check **before** transform | **MISSING** | **F3** — out-of-bounds entry positioned so a sort-and-trim or dedup step would remove it; the check must still reject. v1's "duplicate entry" scenario did not test this |
| **4** | Malformed entries fail, never skipped | covered | **F4** — unparseable epoch |
| **5** | Independent count reconciliation | partial | **F5a** — payload where a truncated iteration would still reconcile against a loop-accumulated count. **Expected count is a literal declared in the fixture** — see §4.1 |
| **5** | **Exactly one** timestamp per entry | **MISSING** | **F5b** — an entry yielding **zero** extractable timestamps; **F5c** — an entry yielding **two** |
| **6** | Empty return is not a pass | covered | **F6** — empty payload; must report "no data", never "boundary respected" |
| **7** | Off-grid entries halt | covered | **F7** — `t % G != 0`; must halt pending §14.13 re-derivation |
| — | **Rejection and empty-return responses must leave no prohibited durable artifact** | **MISSING** | **F8** — after any rejection above, **and after the empty-return outcome of F6, which is included by name and not classified as a rejection** (CEO ruling of 2026-12-01), assert the rejected or empty-return response **creates, modifies or leaves behind no prohibited durable artifact**, measured against a pre-run baseline — see §4.2. A correct verdict with a downstream path that writes anyway is the live hazard |

**Ten fixtures, not six.** F1, F3, F5b, F5c and F8 are new. The three
requirements v1 under-covered — universality, check-before-transform, and the
one-timestamp-per-entry clause — are the three where a plausible-looking
implementation most easily passes a weak suite.

**[R] F8 matters more than the others.** Proving the validator returns a
failure verdict — or, on the empty-return path, reports *no data* — is
insufficient; the evidence must be that **rejected data cannot reach durable
artifact creation**, and that **neither a rejected nor an empty-return
response leaves a prohibited durable artifact.** An empty return carries no
payload; that does not establish that it cannot create, modify or leave
behind a durable artifact.

### 4.1 [R] F5a's oracle must be independent of the iteration under test

§6.4 requirement 5 already forbids a count accumulated by the checking loop,
and F5a tests that. But the **fixture's** expected count must also be
independent, or the test can reproduce the same truncation error in both the
implementation **and** its supposed reference, and agree with itself. **The
expected count is therefore a literal declared when the fixture is authored**,
never computed at run time by code sharing a path with the implementation.

### 4.2 [R] F8's criterion is baseline-relative, not existential

*"No summary and no dataset exists"* can pass or fail for the wrong reason — a
prior test's artifact already present, or a leftover from an earlier run. The
criterion is that the rejected response — or, on the empty-return path, the
empty-return response — **creates, modifies or leaves behind no prohibited
durable artifact**, established by:

1. a **snapshot** of the durable artifact locations before the fixture runs;
2. after the run: **no new path, no modified path** (content hash and mtime),
   and **no partial or temporary file left behind**;
3. **and** write-set observation showing no write to a durable path at all —
   because a **partial write followed by cleanup** leaves no filesystem trace
   yet still put rejected data on disk. On the empty-return path no payload
   is involved, but an artifact written and then removed leaves no trace
   either. Only (3) catches either case, which is why F8 requires **both** the
   artifact comparison and the write-set evidence, on the rejection and
   empty-return paths alike.

### 4.3 [R] F8 and C9's audit may share a mechanism; sharing a *scope* is not established

> **Updated 2026-11-25.** The process set this clause reasons over has
> changed: the three-process split was rejected, so the scopes to be evidenced
> are those of the **two-process** design. The reasoning is unaffected —
> coverage is still per process and per write path, and must still be
> evidenced for each scope separately rather than inferred from one to the
> other. **Agreement v8 §14.14 requires no amendment**; it always stated the
> full mechanism question, and it is that full question which now applies.

C9's audit (iii) observes the **inspector** process. F8 concerns the
**acquisition and validation pipeline** and whatever performs persistence. One
mechanism may well serve both, but **coverage is per process and per write
path**, so it must be evidenced for each scope separately. **A passing C9
audit can coexist with an F8 blind spot** — and because F8 establishes a
downstream safety property rather than another validation result, that blind
spot would be invisible in the artifacts.

**[R] The ordering requirement this produces, which lands *before* the
mechanism choice.** The architecture must first **enumerate every process in
the acquisition path**: §7.6's isolation default already implies at least two,
and persistence may add a third. A mechanism cannot be assessed for adequate
coverage until the set of things it must cover is fixed. Choosing the
mechanism and discovering the process set afterwards would repeat exactly the
error that §8.6 exists to prevent — deciding fixture-injectability only after
a path had been selected.

---

## 5. PROPOSED G0a ITEMS

As accepted, with the qualifications applied.

**5.1 [Accepted]** Add the **tests / operates / decides** column to §12.

**5.2 [Accepted in principle]** Add gate **G5a** between implementation (G5)
and the existing test gates. All fixtures run **through the production path**
under §8.6's fixture-injectability criterion — no simplified substitute, per
§6.5. Acceptance evidence, per control:

| Control | Acceptance evidence |
|---|---|
| **C1** | The **actual outbound request** contains explicit granularity, start and end — inspected on the emitted request, not on the configuration handed to the request builder |
| **C2** | The **production calculation** yields exactly `1785984300` for `boundary = 1787193900`, `M = 14 days` (2026-08-06 02:45:00 UTC, a clean multiple of 900) |
| **C5** | Fixtures demonstrate correct spacing **acceptance and rejection** |
| **C6** | F1–F8 of §4, mapped to all seven requirements, with **F5a's declared oracle** (§4.1) and **F8's baseline-relative criterion plus write-set evidence** (§4.2) |

**5.3 [Accepted]** G7 becomes **probes i–v**, probe v retaining its
conditional status — required only where E2 is asserted under §8.5 case 3.

**5.4 [Accepted, reworded]** Record that **C9's acceptance procedure is
incorporated into G6**, and that this does not imply verification of runtime
controls named in later operational gates.

**5.5 [Accepted]** Five-field register form — *control / component / gate
mapping / acceptance evidence / limitations* — carrying §2's category column
including **AC**. Two-way rule: every component has a gate **or** an
explicitly justified exception, and every gate has a defined control
requirement **and** acceptance criterion.

**5.6 [Accepted]** Standing two-way sweep after **every** change to a
classification, a control, a gate or an approval criterion. Sweep
descriptions, requirements, gate definitions and approval criteria — not only
the paragraph where an inconsistency surfaced. Every defect found in the last
two rounds — including the contradiction corrected at **§1.2** of this
register — was found by sweeping rather than by reading.

---

**5.7 [New, from §4.3]** **Before** the §14.14 mechanism decision, G0a
**enumerates every process in the acquisition path**, then requires the chosen
mechanism's coverage to be evidenced **per process and per write path** — for
C9's audit scope and F8's scope **separately**, not inferred from one to the
other.

---

## 6. WHAT THIS DOES NOT CHANGE

- **G0 remains approved.** Nothing here reopens v8's §§5–10, the E2
  dispositions, the fixture requirements, C6's seven requirements, or
  §14.13's resumption principle.
- **No control becomes stronger by being mapped.** An external assumption
  assigned a gate is still an assumption; §3's EA and AC rows keep that
  visible.
- **The sequencing rule, as ruled:** no first X acquisition until C1, C2, C5
  and C6 have passed G5a.
- **The substantive G0a question is unchanged** — whether §7.6's isolation and
  §14.14's audit mechanism can be implemented and tested on the target Windows
  environment, not which provider to choose. §4's F8 now depends on the same
  mechanism decision.
- **Nothing is authorised.**

---

## 7. FREEZE — THE 2026-12-01 REVISION

**[R] Frozen 2026-12-01 15:40 local (America/Jamaica, UTC−05:00) /
2026-12-01 20:40 UTC, on the CEO's explicit freeze direction**, after a
review that found no blocking defect.

**What the review covered:** F8's trigger, which keeps *any rejection above*
and adds F6's empty-return outcome by name; §4.2's criterion subject; the
summary statements that name both paths; the boundaries recorded in *What
changed on 2026-12-01*; and the predecessor record.

**Frozen means the text is fixed, not that the open questions are closed.**
Still open, as recorded: what artifacts are permitted for an empty return;
whether an empty return is a rejection or a failure; the complete
prohibited-artifact set; whether component 3's *no write to a durable path at
all* conflicts with agreement v8 §10.5's permitted §7.8 record; whether
F1, F2, F3, F4, F5a, F5b or F5c's outcomes are rejections; and F8's path set
as a whole. Freezing approves no architecture closure and advances no gate.

**[O] This revision's own hash cannot appear inside it.** Its SHA-256, line
count and byte count are reported in the session record in which this freeze
was made, as drafting-environment measurements not independently verified by
the reviewer.

**This revision exists in the Claude project mirror only.** It was not in
`docs/` at the CEO's check of 2026-12-01, and it may not be cited as
present in the repository until its installation is separately authorised
and confirmed. Its predecessor, `AA63E58C…`, is in `docs/`.

**Next, in the agreed order:** architecture closure; then step 6.
