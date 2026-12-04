# PHASE 50 — ROUTE 4 — 4 DECEMBER ROUTE DECISION RECORD

## TEMPLATE — NO DECISION RECORDED

Template prepared 2026-12-01 local (America/Jamaica, UTC−05:00) /
2026-12-02 UTC. **Every decision field below is blank, and no option is
pre-selected.** The decision is the CEO's. Until §2 is completed and the
CEO directs it to be frozen, this document records nothing and authorises
nothing.

**How to complete it.**

- Mark exactly one option in §2.
- Fill the section for that option: §3 for proceed, §4 for close.
- Give the reasons in §5, in the CEO's own words.
- Delete the section that does not apply, or mark it *Not applicable*.

The template's own wording must not be read as reasons for either
outcome.

---

## 0. Basis

| Item | File in `docs/` | SHA-256 | In history at |
|---|---|---|---|
| Decision brief | `PHASE_50_ROUTE_4_DECEMBER_4_DECISION_BRIEF.md` | `51CA9D06…` | `5848322` |
| Agreement v8 | `PHASE_50_ROUTE_4_ACQUISITION_AGREEMENT_DRAFT_v8.md` | `74F6B716…` | already committed |

[V] Both are on `origin/main` at `5848322`, read back from the remote
on 2026-12-01 at 21:05:12 local. The brief is factual and makes no
recommendation. The decision is taken *"on what is known"*
(DEC:189–191, as quoted in the brief §1).

Citations such as `DEC`, `WSM` and `S5` use the brief's source key, which
lists each abbreviation with its file in `docs/` and its SHA-256.

## 1. The question

Agreement v8 §13:

> **4 December determines whether Route 4 proceeds. It does not certify that
> Route 4 works.**

The legitimate decision is:

- whether Route 4 is worth proceeding through the remaining gates;
- whether its potential research value justifies the tooling and validation
  work;
- or whether it should be closed as impractical.

## 2. Decision

Mark exactly one.

- [ ] **A. PROCEED** through the remaining gates, without conditions.
- [ ] **A′. PROCEED WITH CONDITIONS**, as stated in §3.2.
- [ ] **B. CLOSE** Route 4 as impractical.

| Field | Entry |
|---|---|
| Decided by | CEO |
| Date and time, local (America/Jamaica) | |
| Date and time, UTC | |
| HEAD at the time of decision | |

Agreement v8 §0.1(4): the 4 December deadline is local.

## 3. If A or A′: proceed

### 3.1 What proceeds

Under the CEO's sequencing ruling of 2026-12-01, the next work is
**architecture closure**, then **Step 6**. Neither is authorised by this
record beyond what is entered here.

- **Architecture closure must be authorised explicitly.** Marking A or A′
  in §2 does not authorise it.
- **Step 6 requires its own separate, explicit authorisation, given after
  architecture closure is completed and reviewed.** An entry here
  authorising architecture closure does not authorise Step 6. Step 6 cannot
  be authorised in advance by this record.

| Work item | Entry |
|---|---|
| Architecture closure (enumeration §6.1(a)–§6.7, three-case test) | authorised / not authorised: |
| Step 6 (F8 matrix) | **Not authorised by this record.** A separate authorisation follows the completed, reviewed architecture closure |

### 3.2 Conditions and stop rule (A′ only)

| Field | Entry |
|---|---|
| Condition(s) | |
| Scope of work permitted before the stop rule is assessed | |
| Stop rule: the outcome that would end Route 4 | |
| Who rules that the stop rule has triggered | |
| Review date, if any (local) | |

### 3.3 Decisions the record reserves to the CEO

These are named in the brief §7A. Each needs its own entry; **a blank entry
means not decided**, never decided by default.

| Reserved decision | Source | Entry: authorise / reject / defer |
|---|---|---|
| The elevated paging-I/O experiment for §14.14 (needs an elevated session and its own reviewed design) | WSM §9 | |
| Whether a §14.14 shortfall is acceptable as residual risk | WSM:671–675 | |
| The §7.8 record and C6 rejections ("Amendment likely") | S5:805 | |

### 3.4 What proceeding does not establish

As the brief §7A states, proceeding does not establish that any acquisition
path exists. That is agreement v8 14.1 and 14.7. P2 remains retained
*"even if it reduces the admissible provider set to zero"*.

## 4. If B: close

### 4.1 What closes

| Item | Entry |
|---|---|
| G0a work ends | |
| Agreement v8's status (it stays an unapproved draft and is not approved by closing the route) | |
| Disposition of the open G0a items: left as the record, not pursued | |
| N16 disposition: retained as deferred / separately authorised for implementation / closed without implementation | |

Closing Route 4 does not by itself authorise editing or deleting the N16
entry. Any implementation is a separate, authorised install.

### 4.2 What closing does not change

- The G0a documents and agreement v8 stay in the repository as the record.
- No D1 or D2 access follows under Route 4. Phase 49's result is unchanged.
- Closing does not establish that Route 4 is impossible (brief §6).
- **The other candidate-generation routes are not decided here.** Choosing
  among them remains a separate strategic decision (brief §7B).

## 5. Reasons, in the CEO's words

> *(to be completed)*

## 6. What this record does not do, whatever the decision

- It does not certify that Route 4 works.
- It does not authorise any of the following:
  - connector or provider assessment;
  - provider selection;
  - tooling;
  - acquisition;
  - D1-A, D1-B or D2 access;
  - hypothesis generation;
  - any edit to a frozen document;
  - any gate beyond what §3.1 enters.
- It does not approve agreement v8.

## 7. Freeze and installation

| Field | Entry |
|---|---|
| CEO's freeze direction, local and UTC | |
| SHA-256 of the frozen text | *reported outside the document, since a document cannot contain its own hash* |
| Installation | separate, by the guarded install pattern used on 2026-12-01 |

---

**Until §2 is completed and frozen on the CEO's direction, this template
records no decision and authorises nothing.**
