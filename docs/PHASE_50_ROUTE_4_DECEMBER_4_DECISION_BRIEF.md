# PHASE 50 — ROUTE 4 — 4 DECEMBER ROUTE-DECISION BRIEF

## What is known, what is open, and what each choice commits to

Prepared 2026-12-01 local (America/Jamaica, UTC−05:00) / 2026-12-02 UTC,
for the route decision due **4 December 2026 local** (agreement v8 §0.1(4)).

**Information for the CEO's decision. It makes no recommendation**, because
none was asked for. **Authorises nothing.** No gate is advanced and no
document is changed by it.

**Sources.** Agreement v8 at
`docs/PHASE_50_ROUTE_4_ACQUISITION_AGREEMENT_DRAFT_v8.md`, which is
SHA-256-identical to the copy used here (§8). Also the Phase 50 definition
session record, and eight G0a source documents.

**[V] The repository holds ten G0a files, not eight.** Installer v1's
post-state check (2026-12-01 20:00:06 local) found exactly ten files
starting `PHASE_50_ROUTE_4_G0A` in `docs/`. The commit and push runs that
followed changed none of them (five-document install record, §§3–5). The
eight used here are a selection from those ten:

- four, the write-set finding, the two-process enumeration, Step 5 and the
  register revision, entered `docs/` at commit `3f1d2e2`, which is on
  `origin/main` (five-document install record, §5);
- the other four, the isolation test, the T1 finding, the isolation
  decision and the process enumeration, were in `docs/` before that
  commit.

The two files not used as sources:

- register v3 itself (`…TRACEABILITY_v3.md`, `AA63E58C…`), which the
  register revision supersedes for F8 but which stays in `docs/` unchanged;
- the Step 5 erratum, which corrects only Step 5 §0.2's filename for
  register v3.

Citations are `document:line` in those texts, using the key below. Every
file is in `docs/`. The line numbers come from copies whose SHA-256 matches
the repository file, as the installer, the CEO's Phase 0 check and the
agreement v8 source check confirmed.

| Key | File in `docs/` | SHA-256 (first 8) |
|---|---|---|
| v8 | `PHASE_50_ROUTE_4_ACQUISITION_AGREEMENT_DRAFT_v8.md` | `74F6B716` |
| IT | `PHASE_50_ROUTE_4_G0A_WINDOWS_ISOLATION_TEST.md` | `706465F5` |
| T1 | `PHASE_50_ROUTE_4_G0A_FINDING_T1_RESTRICTED_TOKEN.md` | `6078A349` |
| DEC | `PHASE_50_ROUTE_4_G0A_DECISION_ISOLATION_SEARCH_CLOSED.md` | `BCB8D704` |
| PE | `PHASE_50_ROUTE_4_G0A_PROCESS_ENUMERATION.md` | `C6E456E7` |
| WSM | `PHASE_50_ROUTE_4_G0A_FINDING_WRITE_SET_MECHANISM.md` | `4208DF2D` |
| TPE | `PHASE_50_ROUTE_4_G0A_TWO_PROCESS_ENUMERATION.md` | `465F3754` |
| S5 | `PHASE_50_ROUTE_4_G0A_STEP_5_F8_FORMAL_SCOPE.md` | `77B17EE9` |
| REG | `PHASE_50_ROUTE_4_G0A_CONTROL_TO_GATE_TRACEABILITY_v3_REVISED_2026-12-01.md` | `2074029C` |

The Phase 50 definition session record is
`PHASE_50_DEFINITION_SESSION_1.md`. It is quoted, but no line numbers are
cited from it. A document's own wording that predates 2026-12-01, for
example "mirror-only", is superseded by the install.

---

## 1. The question

Agreement v8 §13:

> **4 December determines whether Route 4 proceeds. It does not certify that
> Route 4 works.**

The legitimate decision is:

- whether Route 4 is worth proceeding through the remaining gates;
- whether its potential research value justifies the tooling and validation
  work;
- or whether it should be closed as impractical.

§13 rules out reading the deadline as requiring a working provider,
completed tooling or acquired data. It also says the deadline is not a
reason to compress the gates.

The isolation decision adds (DEC:189–191):

> **Nine days remaining is not a reason to expand technical scope.** It is a
> reason to decide, on what is known, whether the gate sequence is worth
> running.

## 2. What Route 4 is

**Route 4 is acquiring a second aligned data series, X.** It is one of the
four candidate-generation routes recorded at the Phase 50 definition
session, which noted *"There is currently no open, authorised route to
finding a candidate."*

| Route | State recorded at the definition session |
|---|---|
| Phase 49 generation | Closed at `0af9555`; no candidate |
| Phase 50 D1-A discovery | Unauthorised |
| A fourth generation phase under different origin constraints | Available under G.4; needs a new agreement |
| **Second aligned data series (Route 4)** | Deferred then; since approved in principle (agreement v8:27) |

**What X can and cannot do.**

- X is **exploratory only**: it *"can generate a hypothesis; it cannot test
  one"* (§11).
- It may be acquired only in the exploratory region, `t < 1787193900`
  (§10.1).
- The deferred region is not acquired, because D2 is *"the only remaining
  clean historical test sample"* (§10.2). That deferral is one-way (§10.3).

**So Route 4's research value is its potential to produce a hypothesis**
that D2 could later test. It cannot itself produce evidence of an edge.

## 3. Where the gates stand

- **G0 is not complete.** Agreement v8 is headed *"NOT AGREED, NOT
  AUTHORISED"* (v8:3). §16 makes approval wait on G0a: *"Settle the G0a
  architecture requirements in full … Only then is there an agreement, and
  only then does G1 begin"* (v8:1118–1126).
- **G0a is in progress.** The work done so far:
  - isolation search, closed;
  - three-process design, rejected;
  - two-process design, adopted for review, not approved;
  - write-set mechanism, assessed, none demonstrated;
  - two-process enumeration;
  - Step 5 (F8 scope);
  - register v3 revision.
  - Next in the agreed order: architecture closure, then Step 6 (REG:419).
- **G1–G10 have not started** (§12). The sequence still ahead is G1 candidate
  path, G2 tooling design, G3 locked plan, G4 approval to implement,
  G5 implement, G6 control tests, G7 probes, G8 freshness, G9 first
  acquisition and G10 re-derivation.
- **The agreement describes the current position itself** (v8:20–25):
  - no candidate acquisition path identified;
  - no tooling;
  - no probe, fixture or gate passed;
  - the threat model is provisional;
  - *"Containment still has zero technical controls and rests on policy"*.
- **No document states an effort estimate** or a count of remaining steps.

## 4. What G0a has established on the target machine

These rest on runs or queries on the CEO's Windows machine. Anything else
G0a records is an assumption or a documentation reading.

1. **Separate processes running under the same Windows user cannot be
   given different file-write capabilities through ACLs while the same user
   SID remains present and enabled.** A restricted token
   *"leaves the user SID present and enabled, so every ACL-granted write still
   succeeds"* (T1:9–11). *"Any isolation mechanism that leaves the same user
   SID present and enabled cannot produce a write-capability difference
   through ACLs"* (T1:81–82). This rules out ACL-based separation under one
   user SID only, not every Windows enforcement mechanism (see *What was not
   established*, below).
2. **The three-process design was rejected on that ground.** *"OS-enforced
   write denial between processes of the same Windows user is not achievable
   with file ACLs"* (PE:42–43). The two-process design was adopted for
   review, and §7.6's two declared channels stand unamended (DEC:92–95).
3. **For the ETW session-control operations examined, elevation is the
   only route the current evidence demonstrates on this account.**
   `Performance Log Users` is absent from the effective token, so the
   non-elevated routes in Microsoft's documentation *"are not established"*,
   and *"An elevated process is the only route demonstrated by the current
   evidence"* (WSM:135–150). This does not show that every form of
   event-tracing control requires administrator rights.
4. **The Kernel-File provider on build 26300 has no task named for mapping,
   section or paging writes** (WSM:204–240).

**What was not established.**

- T3 (a separate local account) was **not run**. Its failure is a
  prediction (IT:10; DEC:20).
- *"No claim is made that every possible Windows isolation mechanism is
  impossible"* (DEC:25–26).

## 5. The G0a requirements, by status

| G0a requirement (agreement v8 §12, §16) | Status in the G0a documents |
|---|---|
| §7.6 process isolation, two channels | **Partly.** The two-process design is adopted for review. The transport, child processes and channel membership are open (TPE:397–482) |
| §7.6 four gate tests | **Open.** Mapped to G6; nothing tested |
| §7.6 write-set audit scope | **Partly.** Part 1 (Level 2) is ruled (WSM:71–72); parts 2, 4 and 5 are not reached (WSM:255–258); the F8 path set is open |
| **§14.14 audit mechanism and fidelity** | **Open; no mechanism demonstrated** (WSM:646–647) |
| §7.6 core-dump mitigation | **Open** (TPE:159–162; DEC:117) |
| §6.4 C6 universal coverage | **Partly.** Fixtures are defined; C6's implementation items are *"ORPHAN — critical"*, with no gate assigned (REG:187) |
| §14.13 resumption evidence standard | **Open.** *"a G0a decision"* (S5:591–594) |
| §7.8 record format | **Partly.** The format is locked; its writer and whether it covers C6 rejections are open (TPE:449; S5:714–719) |
| §10.5 sequencing | **Partly** |
| §8.6 fixture-injectability | **Not tested** |
| §8.7 / C9 incl. indirect routes | **Partly.** Stated for the consumer; not tested |

**F8's scope was clarified on 2026-12-01.** The register revision's F8 row
covers responses *"after any rejection above, and after the empty-return
outcome of F6, which is included by name and not classified as a
rejection"*. Neither may leave a prohibited durable artifact (REG:252).
This clarifies the coverage F8 requires. It does not establish that the
criterion is implementable or evaluable (§6). The same revision lists as
still open whether an empty return is a rejection or a failure, and what
artifacts are permitted for it (REG:402–407).

## 6. The hard items

These bear most directly on whether Route 4 can be completed. Each is
quoted, not paraphrased.

**§14.14, the write-set audit mechanism.**

- *"No mechanism has demonstrated Level 2 coverage with reliable attribution
  on this target"* (WSM:646–647).
- With the three-process design rejected, the mechanism *"carries the whole
  load again, and it remains the item most likely to return negative"*
  (DEC:113–116).
- The open questions *"require a target-machine experiment"* (WSM:619–621).
  That experiment was *"considered and not authorised"* on 2026-11-26
  (WSM:627–629) and *"would require an elevated session and its own reviewed
  design"* (WSM:636–637).

**The cost of the candidate mechanisms, as recorded.**

- Security-grade audit hooks imply *"new C code and a launcher, which is
  outside the current plan"* (WSM:421–425).
- A minifilter needs *"Administrator rights plus a signed kernel driver,
  plus driver engineering and verification"* (WSM:476–479).

**If no mechanism covers the scope.** The shortfall *"is recorded as
residual risk under §7.6 and is never closed by narrowing the scope"*
(v8:1067–1071). *"Recording a residual is not accepting it."* Acceptance is
*"reserved to the CEO"* (WSM:671–675).

**F8, the containment test.**

- F8's criterion is *"not evaluable by anything now in hand"* (S5:283–284).
- On one reading of its write-set component, F8 would be *"unsatisfiable on
  any path where the agreement v8 §7.8 record is written"* (S5:699–701).
  **This is an unresolved interpretation, not an established
  impossibility.** Step 5 leaves it *"Not resolved here"* (S5:698). The
  register revision records the possible conflict with §10.5's permitted
  §7.8 record as still open (REG:402–407).
- Extending the locked §7.8 record to C6 rejections is assessed
  *"Amendment likely, and it is the sharpest of these"* (S5:805).

**The architecture itself.** The adopted two-process design *"has never been
enumerated"* in full. *"This document's thinness is the finding"*
(TPE:20–24).

**The counterweight, also quoted.** *"It is not a finding that Windows
cannot provide the required observation … Absence of evidence is not
evidence of impossibility, and the distinction is load-bearing for
4 December"* (WSM:681–686).

## 7. The choices §13 names, and what each commits to

### A. Proceed through the remaining gates

**What it commits to.** The G0a work continues:

- architecture closure;
- Step 6;
- the §14.14 mechanism question, through a target-machine experiment if one
  is authorised, or through a residual that the CEO accepts or rejects;
- the open requirements in §5.

Then the agreement is approved, and only then does G1 begin.

**What it does not establish.** That any acquisition path exists:

- 14.1 says none is identified;
- 14.7 says *"Nothing here shows X can be acquired within the boundary"*;
- P2 is retained *"even if it reduces the admissible provider set to
  zero"* (v8:119–120).

**Decisions it brings forward, already reserved to the CEO in the record:**

- whether to authorise the elevated paging experiment (WSM §9);
- whether a §14.14 residual is acceptable (WSM:673–675);
- the likely §7.8 amendment (S5:805).

### B. Close Route 4 as impractical

**What it commits to.**

- No further G0a work.
- X is not acquired.
- The G0a documents stay in the repository as the record.
- No D1 or D2 access follows under Route 4, and Phase 49's result stands
  unchanged (v8:30). Closing Route 4 says nothing about access under any
  other route. That remains the separate strategic decision described
  below.

**What it does not establish.** That Route 4 is impossible (§6,
counterweight).

**What follows from the record.** The other candidate-generation routes are
in the state shown in §2. The definition session called choosing among them
*"a strategic decision"*, deliberately left for a fresh session.

### Variants within A

§13 frames the decision as proceed or close. A proceed decision can carry
conditions. One example is proceeding only as far as a named G0a outcome,
such as the §14.14 experiment, with a recorded stop rule if it returns
negative. **No document proposes a specific condition. Choosing one is the
CEO's.**

## 8. Facts about the record itself

- **Route 4 to date.** The first agreement draft is dated 2026-11-22. Since
  then there have been:
  - nine agreement drafts (v0–v8);
  - five safety-argument notes;
  - ten G0a files now in `docs/`, eight of them used as sources here.
- **All ten G0a files are in history and on the remote.** As of commit
  `3f1d2e2` on `origin/main`, pushed 2026-12-01 20:11 local, they can be
  cited as filesystem-existing (N12).
- **[V] Agreement v8 is in `docs/`, tracked, and SHA-256-identical to the
  copy used for this brief.** This comes from the CEO's read-only source check,
  2026-12-01 20:36:34 local, at HEAD `3f1d2e2` (= `origin/main`):
  - `docs/PHASE_50_ROUTE_4_ACQUISITION_AGREEMENT_DRAFT_v8.md`;
  - 62,479 bytes;
  - SHA-256
    `74F6B71613AEC820E19EDA7A27B026753CF27493954BB2570115C9D475D00DCA`;
  - `git ls-files` exit 0;
  - the only match among the 61 visible files scanned under `docs/`,
    including its subfolders.
- **Limits of that check.** Its inventory of Route 4 documents outside G0a
  lists only visible files directly in `docs/`, not subfolders or hidden
  files. Those were agreement v8, amendment A1 (withdrawn; DEC:92) and
  safety argument v5. The hash search was recursive but also skipped hidden
  files.

## 9. Not in this brief

- A recommendation.
- An effort or calendar estimate for the remaining gates. No document gives
  one, and this brief does not invent one.
- Any reading of the deferred region, D1-A, D1-B or D2.

---

**Nothing in this brief authorises a gate, an experiment, an acquisition, an
amendment, or a change to any document.**
