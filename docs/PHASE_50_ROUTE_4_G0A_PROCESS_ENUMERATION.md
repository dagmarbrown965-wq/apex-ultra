# PHASE 50 — ROUTE 4 — G0a PROCESS ENUMERATION OF THE ACQUISITION PATH

## G0a ARTIFACT — THREE-PROCESS CANDIDATE **REJECTED** 2026-11-25

> **Superseded in part.** The three-process architecture described below was
> **rejected** under the bounded-scope decision recorded in
> `PHASE_50_ROUTE_4_G0A_DECISION_ISOLATION_SEARCH_CLOSED.md`. T1 failed leg L1
> completely; T3 was **predicted** to fail at four Users-group-granted
> locations and **was not run**.
>
> **The two-process design at §9 is now ADOPTED FOR REVIEW — not approved.**
>
> §§2–8 are retained as the record of what was evaluated and why. They
> describe a rejected candidate and must not be read as a live design.

**Status language, applied throughout.** *Requirement defined* does not mean
*implemented*. *Implementation verified* does not mean *operationally tested*.
*Operational test passed* does not mean *the gate passed*. No wording in this
document may be read as F8 satisfied, G0a closed, or acquisition authorised.

Produced 2026-11-25 under the CEO's direction to enumerate three processes
first, with the two-process design retained as the baseline alternative.

**Authorises nothing.** No gate passes by choosing a design. G0a remains in
progress. No tooling, no provider assessment, no acquisition, no D1/D2
access, no hypothesis generation. Agreement v8 remains G0-approved and
unapproved as a whole.

**Why this document exists.** Register v3 §5.7 requires the acquisition
path's processes to be enumerated **before** the agreement v8 §14.14 Windows
write-set mechanism can be assessed, because coverage is per process and per
write path. Enumerating them turned out to do more than fix the mechanism's
scope — **the split itself changes how much the mechanism has to prove.**

### Two findings the CEO should see before the detail

1. **§4 — the three-process design would have broken agreement v8 §7.6's
   exhaustive two-channel declaration.** A third channel appears, carrying
   **validated market payload** between processes. Adopting this architecture
   **would therefore have required an amendment to a G0-approved agreement**,
   not merely a G0a design note.
2. **§6 — OS-enforced write denial between processes of the same Windows user
   is not achievable with file ACLs**, because they share a SID. This is the
   most likely route to the three-process design proving impractical, and it
   should be tested early rather than discovered at implementation.
   **The shared-SID limitation, together with T1's observed L1 failure and
   the predicted T3 permission problem, closed the isolation search under the
   bounded-scope decision. T3 was not run.** See the decision record.

---

## 1. WHAT THE SPLIT DECIDES

> **[R] Read the right-hand column as rejected.** The three-process column
> below records what that design **would** have delivered. It was rejected
> 2026-11-25, so **none of it took effect** — in particular the "narrowed"
> entry on the Windows-mechanism row never applied, and that burden now stands
> at full weight against the two-process column. The comparison is retained
> because it is the reasoning behind the decision, not a live option.

| | Two processes — **ADOPTED FOR REVIEW** | Three processes — **REJECTED** |
|---|---|---|
| P1 durable write capability | **Present** | **Absent by design** |
| F8 rejection assurance | **Both** register v3 §4.2 components — baseline-relative **artifact comparison** and **write-set observation**; the path set the latter must cover is an open G0a item | Verify a **permission and capability boundary** |
| Windows mechanism burden | **Must establish P1 did not write, on all paths — this is the burden that now applies** | Would have been narrowed; still required for indirect writes. **Never took effect** |
| Rejected payload reaching persistence | Prevented by P1 behaving correctly | Prevented by process and interface separation |
| Inter-process complexity | Lower | **Higher** |
| Principal residual risk | Audit fidelity and reject-path coverage | IPC boundary, permission configuration, OS-mediated indirect writes |

**[A] The burden the two-process design carries.** Agreement v8 §7.6
enumerates, **at minimum**, seven execution paths that **C9's write-set
audit** must exercise — pass, C5 failure, C6 failure, malformed-entry
rejection, empty return, transport error and an uncaught-exception path. Six
of the seven are reject paths. **That enumeration is C9's audit scope, and it
is a floor rather than a closed set.** Register v3 §4.3 holds that F8 may
share C9's **mechanism** without sharing its **scope**, so **F8's own
execution-path set is an open G0a item** and is not settled by the count
above.

**F8 has no structural isolation boundary; its acceptance evidence must
therefore establish both components dynamically** — register v3 §4.2's
baseline-relative artifact comparison *and* write-set observation, neither
component alone being F8's acceptance evidence. What the two-process design
carries, undiminished, is that requirement in full: the write-set observation
must establish an **absence** of writes over F8's independently defined path
set, with every fidelity question about the Windows mechanism attaching to
each path in it. Under three processes a structural boundary **would have**
carried much of that and left the audit the residue — that design was
rejected, so none of the reduction applies.

**[R] This is the same move agreement v8 §7.6 already makes once.** That
clause converts *"no code dereferences this object"* — which no gate can
check — into *"no module imports this"*, which one can. The three-way split
applies the same conversion to **writes**: from *"no code writes rejected
data"*, unverifiable across future edits, to *"this process cannot write
there"*, enforceable and checkable.

---

## 2. THREE-PROCESS ENUMERATION — **REJECTED CANDIDATE**, RETAINED AS RECORD

**[R] Rejected 2026-11-25.** This enumeration described the preferred
candidate while §6 and §7 were open. **§6 is now settled, negatively**, and
with it §7's item 5 — OS-enforced boundaries: T1 failed leg L1 completely, T3
was predicted to fail and not run, and the search was closed at a bounded
cost. **§7's items 1 to 4 remain open**; they now fall on the two-process
design, and the general mechanism burden they bear has reverted to full
weight (§10). **Item 3 was never narrowed by the rejected design in the first
place** (§7), so nothing about it changed. **Nothing in §§2–8 is a live
design.** The enumeration is retained because it is the reasoning the
decision rests on.

### P1 — acquisition and validation

| Property | Value |
|---|---|
| Transport access | **Yes** — the only process that has it |
| Holds raw provider payload | **Yes** — the only process that does |
| Runs | C5 (spacing), C6 (coverage, all seven §6.4 requirements) |
| Durable write capability | **None.** Not "does not write" — *cannot* |
| Emits on pass | the closed result **and** the validated payload |
| Emits on rejection | the closed result **only**, plus permitted non-sensitive diagnostics per §7.8's magnitude-only record |
| Never emits | raw or partial payload on any rejection or error path |

### P2 — persistence

| Property | Value |
|---|---|
| Transport access | **None** |
| Receives | a passing closed result and its validated payload, only |
| Can receive a rejected payload | **No** — not through any defined interface |
| Writes | the permitted dataset and summary (§10.5) |
| Durable write capability | **Yes** — the only process that has it |

### P3 — hypothesis-generation consumer

| Property | Value |
|---|---|
| Transport access | **None** |
| Receives | persisted, admitted exploratory data |
| Route to rejected payloads | **None** |
| Subject to | the existing generation-phase restrictions and approvals |
| C9 test (i)/(ii) applies to | **this process** — module graph and channel allowlist |

---

## 3. DATA FLOW, AND WHERE RAW DATA CAN EXIST

| Location | Raw payload | Validated payload | Closed result | Accepted dataset |
|---|---|---|---|---|
| Provider → P1 | **yes** | — | — | — |
| P1 memory | **yes** | yes | yes | — |
| P1 → P2, channel 2 | **no** | yes, on pass only | — | — |
| P1 → P2/record, channel 1 | no | no | yes | — |
| P2 memory | **no** | yes | yes | yes |
| Durable storage | **no** | — | magnitude-only record | yes |
| P3 | **no** | — | yes | yes |

**[R] The invariant this table encodes:** raw provider payload exists in
exactly one process and never crosses a boundary. What crosses on a pass is a
payload that has already satisfied C5 and C6.

---

## 4. FINDING — THE CHANNEL COUNT CHANGES, AND THE AGREEMENT SAYS TWO

Agreement v8 §7.6 declares the permitted channels **exhaustively**: channel 1,
the closed result, inspector → consumer; channel 2, the accepted dataset,
inspector writes and consumer reads. Gate test (ii) then requires that every
external channel reference map to one of those two.

The three-process design has **three**:

| # | Channel | Carries | Opens when |
|---|---|---|---|
| 1 | P1 → P2 result | closed result type | always |
| **2 (new)** | **P1 → P2 validated payload** | **validated market payload — after complete C5/C6 validation** | **pass only** |
| 3 | P2 → P3 accepted dataset | the persisted dataset and summary | after persistence |

**[R] Consequence.** Agreement v8 §7.6's declaration was written for a
two-process world and states a **global** count. It **would have had to be
restated per boundary** — P1→P2 and P2→P3 would have had different permitted
channels and different contents. The allowlist logic of test (ii) would have
survived intact and applied unchanged to P3; what would have changed is the
enumeration it checks against.

**[O] Process point, not a drafting point.** Agreement v8 is **G0-approved**.
Adopting the three-process architecture **would therefore have required an
amendment**, itself subject to the standing two-way sweep (register v3 §5.6)
across descriptions, requirements, gate definitions and approval criteria.
Such a change is not absorbed silently into a G0a design note.

---

## 5. FINDING — VALIDATE FULLY BEFORE ANY BYTE CROSSES CHANNEL 2

The CEO's open item 4 asks that P2 cannot receive a rejected payload
*including through partial messages, stale buffers or error paths*. There is
one architectural decision that settles most of it.

**[R] PROPOSED rule: buffer and validate to completion, then transfer. Never
stream-and-validate.** If P1 streams the payload to P2 while validating — the
obvious performance choice — then a rejection discovered mid-stream leaves P2
holding a **partial rejected payload**, and the whole structural argument
collapses into the two-process case with extra steps.

Channel 2 therefore opens **only after** C5 and C6 have returned a pass over
the complete payload. Before that point the channel carries nothing.

**[A] The cost is memory.** P1 must hold the entire response before
transferring. At the scale in question — a single exploratory window at
900 s granularity — this is a few megabytes and not a constraint. It would
become one for a much larger acquisition, and that is a reason to bound the
window, not to relax the rule.

**[O] Residual for G0a:** stale buffers and error paths on channel 2 itself —
a transfer interrupted after a pass, leaving P2 with a partial *validated*
payload. Not a containment breach, since the data passed, but it is a
data-integrity case P2's acceptance logic must handle rather than ignore.

---

## 6. FINDING — OS ENFORCEMENT IS THE LIKELY FEASIBILITY WALL

> **[R] This section belongs to the REJECTED three-process candidate** (§2).
> Its shared-SID prediction was borne out **experimentally by T1**, whose L1
> failure turned on exactly that mechanism. T3's permission problem was
> **predicted, not tested**. Those two together closed the isolation search
> under the bounded-scope decision. **T3 was not run.** Retained as record.
> Marked locally because §9 and other documents cross-reference this section
> directly, and a reader arriving that way would not otherwise see the banner
> at the head of the file.

The CEO's open item 5 requires boundaries enforced by the operating system
rather than asserted by application logic. This is where the design is most
likely to fail, and it should be tested first.

**[V] The problem.** If P1, P2 and P3 all run as the same Windows user, they
share a **SID**. File ACLs grant and deny by SID, so **no ACL can permit P2 to
write a directory while denying P1**, when both run as that user. "P1 cannot
write" is not achievable by permissions alone in the default single-account
arrangement.

**[O] The options, each with a real cost — G0a must pick one and evidence
it:**

| Option | Mechanism | Cost / risk |
|---|---|---|
| Separate local account for P1 | distinct SID, ordinary ACLs deny durable write | a second account, credential handling, scheduled-task or `runas` plumbing on a single-user machine |
| Restricted token | `CreateRestrictedToken` with deny-only SIDs or removed privileges | P1 must be launched through it; needs verification that the restriction actually covers the durable paths |
| AppContainer / low-integrity process | integrity levels deny writes to medium-integrity locations | strong, but affects everything P1 touches, including the transport and TLS stores |
| Job object with filesystem restrictions | kernel-enforced limits on the process | partial coverage; not a general filesystem deny |

**[A] Honest statement of where this leaves the architecture.** Until one of
these is demonstrated on the target machine, **"P1 cannot write durably" is a
design intention, not an enforced boundary** — and the three-process design's
advantage over the two-process baseline is unrealised. The advantage is
contingent on this, not delivered by the diagram.

**[R] Therefore this is the first thing G0a should test**, before the
agreement v8 §14.14 mechanism choice and before any tooling design. A
negative result here returns the project to the two-process baseline with its
heavier audit burden, and that is a decision better taken in week one than at
implementation.

---

## 7. G0a EVALUATION ITEMS — THE CEO'S FIVE, AS TESTABLE QUESTIONS

| # | Must establish | Evidence type |
|---|---|---|
| 1 | P1's **actual effective** permissions, including inherited permissions and alternate write paths | structural |
| 2 | Whether **IPC can spill to disk** — temporary files, named-pipe buffering, memory-mapped backing | structural + dynamic |
| 3 | Whether **logging, exception handling, crash dumps, memory-mapped files, paging or child processes** can create prohibited durable artifacts | dynamic |
| 4 | That **P2 cannot receive a rejected payload**, including partial messages, stale buffers and error paths | structural (§5's rule) + dynamic |
| 5 | That the boundaries are **enforced by the OS**, not asserted by application logic | structural (§6) |

**[R] Item 3 is not narrowed by the three-process design.** Crash dumps,
paging and child processes are OS-mediated writes that a permission boundary
on P1 may or may not cover — a crash dump is written by the OS or a reporting
service, not by P1. Register v3's core-dump residual (14.12) survives this
architecture unchanged.

---

## 8. ACCEPTANCE CRITERIA — STRUCTURAL AND DYNAMIC, KEPT SEPARATE

Per **P1** of the agreement: these are different controls with different
failure modes and must not be reported as one result.

**8.1 Structural permission checks — preventive, if OS-enforced.**
- P1's effective token and the ACLs on every durable location, asserted
  against an **independently declared** allowlist (register v3 §4.3).
- P3's module graph excludes the transport, the inspector and the
  raw-response type.
- Each boundary's permitted channels enumerated, and every external reference
  mapped to one — per boundary, per §4 above.
- **Pass means the capability is absent.** Not that it was unused.

**8.2 Dynamic write-set audit — detection, one-way.**
- Still required, and still one-way: an unexpected write disqualifies, a clean
  audit does not establish absence under an unexercised path.
- Exercised over agreement v8 §7.6's execution paths for C9's audit — **at
  minimum** pass, C5 failure, C6 failure, malformed-entry rejection, empty
  return, transport error and an uncaught-exception path. Seven is a **floor,
  not a closed set**, and F8's own path set is a separate open G0a item
  (register v3 §4.3).
- Covers the OS-mediated routes of item 3, which the structural check cannot
  reach.

**[R] Neither result may be summarised into the other.** A passing structural
check does not make the audit unnecessary; a clean audit does not establish a
capability boundary.

---

## 9. TWO-PROCESS DESIGN — ADOPTED FOR REVIEW

**[R] ADOPTED FOR REVIEW, 2026-11-25.** No longer a fallback in waiting: the
three-process candidate was rejected (§6, and the decision record), so this is
the design that goes forward. **Adopted for review is not approved**, and
adoption discharges none of its requirements.

Its burden is recorded so adoption is not read as equivalence with the
rejected candidate: **F8 has no structural isolation boundary, so its
acceptance evidence must establish both of register v3 §4.2's components
dynamically — baseline-relative artifact comparison and write-set
observation.** The write-set observation must establish an absence of writes
over F8's **independently defined** execution-path set, which remains an open
G0a item and must not be inherited from C9's audit scope (register v3 §4.3),
with the Windows mechanism's fidelity attached to each path in it. The design
is simpler; the assurance is weaker, and the weakness is concentrated exactly
where register v3 §4.3 said a blind spot would be invisible in the artifacts.

---

## 10. WHAT THIS DOES NOT CHANGE

- **No gate passes by choosing a design.** G0a remains in progress.
- **Three processes are REJECTED** under the bounded-scope decision — not
  proven impossible. One mechanism family was tested and rejected with a
  reason; one candidate was predicted to fail and not run; low integrity (T2)
  remains untested and outside the agreed bound.
- **The Windows write-set question is back at FULL WEIGHT.** The
  three-process design would have narrowed what agreement v8 §14.14's
  mechanism had to prove. With that design rejected, **the mechanism carries
  the whole load again** — **F8 has no structural isolation boundary**, so its
  acceptance evidence must establish both register v3 §4.2 components
  dynamically: baseline-relative artifact comparison **and** write-set
  observation. The write-set observation must cover F8's
  **independently defined** execution-path set, itself an open G0a item that
  must not be inherited from C9's audit scope (register v3 §4.3). This is a
  **requirement restated, not a test passed**, and agreement v8 §14.14
  remains open.
- **Agreement v8 requires no amendment from this decision.** The amendment
  anticipated at §4 was conditional on adopting the three-process
  architecture; that architecture was rejected, A1 is **WITHDRAWN**, and
  agreement v8 §7.6's global two-channel declaration stands as G0-approved.
  An amendment would be owed only by a **future change that departs from the
  architecture or the channel constraints declared in agreement v8 §7.6** —
  and such a change would require the appropriate agreement review and
  amendment, with the standing two-way sweep (register v3 §5.6) applied.
- Nothing here authorises tooling, acquisition, provider assessment, D1/D2
  access or hypothesis generation.
