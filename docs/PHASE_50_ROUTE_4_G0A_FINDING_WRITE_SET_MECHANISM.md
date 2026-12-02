# PHASE 50 — ROUTE 4 — G0a FINDING: AGREEMENT v8 §14.14 WRITE-SET MECHANISM

## Candidate assessment. No mechanism demonstrated, no mechanism selected.

Recorded 2026-11-26 local (America/Jamaica, UTC−05:00) / 2026-11-27 UTC, per
agreement v8 §0.1's dating convention.

**Authorises nothing.** No tooling acquired or installed. **No
target-modifying operation or write experiment was performed.** Target
activity was limited to read-only inspection and interpreter-version
queries — interpreter version, access token, provider registration and
channel configuration. **No external acquisition or data provider was
assessed or contacted**, no acquisition, no D1/D2 access, no hypothesis
generation. No mechanism is selected or approved and no gate advances.

**Status language, applied throughout.** *Requirement defined* does not mean
*implemented*. *Implementation verified* does not mean *operationally tested*.
*Operational test passed* does not mean *the gate passed*. **Settling an open
item is not passing a gate.** No wording here may be read as F8 satisfied, C9
satisfied, G0a closed, or acquisition authorised.

**Cross-reference convention.** Every reference to another document names it —
`agreement v8 §7.6`, `register v3 §4.2`. A bare `§N` is a section of **this**
document. Inside a block quotation a bare `§N` is the quoted document's own
cross-reference and is left verbatim.

---

## 1. WHAT THIS FINDING IS

Agreement v8 §14.14 requires G0a to settle **two** decisions, and records that
only the first is stated:

> 1. **What the audit must observe** — the five-part scope in §7.6. *Stated.*
> 2. **Which mechanism can reliably observe that complete scope on the target
>    platform** — *not stated, and not to be assumed.*

This document addresses (2). It does **not** settle it.

**[R] What it delivers:** an interpretation of the one scope item that was
ambiguous, the privilege position on the target, the five established results
of §3, a candidate assessment, one candidate left expressly unresolved rather
than closed, and the residual
stated as a residual.

**[R] Which parts of the scope the candidate assessment reaches is stated
explicitly at §4.1, so that no part is silently dropped.** The assessment is
concentrated on the two parts where mechanisms differ; the parts it does not
reach are listed as not reached, not as satisfied.

**[R] What it does not deliver:** a mechanism. The agreement v8 §14.14
decision remains open, and agreement v8 §14.14's second ruling governs what
follows from that.

---

## 2. THE INTERPRETATION — WHICH LEVEL AGREEMENT v8 §7.6 REQUIRES

The scope item at issue is the last entry in agreement v8 §7.6's operations
list: **memory-mapped writes**. A write to a mapped view is a memory store,
not a file API call, so the item admits more than one reading.

**[A] Three distinguishable levels of observation:**

| Level | What is observed |
|---|---|
| **1** | A writable mapping or section is created against a file |
| **2** | The resulting paging I/O writes the modified pages to the file |
| **3** | Each individual CPU store modifying the mapped view |

**[R] Level 2 is the governing interpretation.** Ruled by the CEO
2026-11-26 local. The textual basis is agreement v8 §7.6's own wording:

> **Operations observed:** file creation, open-for-write, write, rename or
> move, truncate, delete, directory creation, and memory-mapped writes.
> **Not open-for-write alone.**

The list contains **both** `open-for-write` and `write`, and the closing
clause exists to insist that the second is not discharged by the first.
Observing a mapping's creation is the memory-mapped analogue of
open-for-write alone, so **Level 1 does not satisfy the item**. Level 3 is not
a filesystem operation at all, and the item sits in a list of filesystem
operations, so **Level 3 is not required by the wording**.

**[R] This is an interpretation of the existing clause, not an amendment.**
Agreement v8 §7.6 is unchanged and requires no change from this finding.

**[A] The interpretation is against interest.** It is the harder of the two
available readings: it rules out the only ordinary-privilege candidate. It is
recorded that way deliberately, because adopting Level 1 for achievability
would be the scope-trimming agreement v8 §14.14 forbids.

---

## 3. ESTABLISHED RESULTS

All from read-only queries on the target, 2026-11-26 local. Commands and
outputs were reported by the CEO; this document records what they returned.

### 3.1 [V] Source identity

Agreement v8 as read for this assessment is the committed file:
`SHA-256 74F6B71613AEC820E19EDA7A27B026753CF27493954BB2570115C9D475D00DCA`,
62,479 bytes, 1,128 lines, matched on both sides before any clause was quoted.

### 3.2 [V] The launcher's registered interpreter

The launcher's registered default interpreter is **Python 3.14.6** at
`C:\Python314\python.exe`. `py` reports a single registered version:

```
 -V:3.14 *        C:\Python314\python.exe
```

The `python.exe` under `WindowsApps` on PATH is a separate Store alias.

**[R] No acquisition path exists, so the interpreter that a future acquisition
process will use is not yet established.** What is established is the
launcher's current default on this machine. Corrected from an earlier draft,
which said the acquisition path's interpreter was "determined, not
inferred" — it is not, and §5's careful treatment of the same gap is the
standard this section now meets.

### 3.3 [V] Privilege position on the target account

`whoami /groups` returned:

| Group | State |
|---|---|
| `NT AUTHORITY\Local account and member of Administrators group` | **Group used for deny only** |
| `BUILTIN\Administrators` | **Group used for deny only** |
| `BUILTIN\Users` | Mandatory group, Enabled |
| `NT AUTHORITY\Authenticated Users` | Mandatory group, Enabled |

**[V] `Performance Log Users` does not appear in the reported effective
token.** The account therefore cannot rely on that group membership for ETW
session control in this execution context. Directory membership was not
independently checked, and no claim is made about it.

**[V] `BUILTIN\Administrators` is present but deny-only** — the UAC-filtered
token, the same condition recorded in the T1 finding of 2026-11-25.

**[A] Consequence.** Microsoft states that *"Only users with administrative
privileges, users in the Performance Log Users group, and services running as
LocalSystem, LocalService, NetworkService can control event tracing
sessions,"* and that *"Only users with administrative privileges and services
running as LocalSystem can control an NT Kernel Logger session."* **For the
reported effective token, the non-elevated routes identified in that
documentation are not established.** An elevated process is the only route
**demonstrated by the current evidence**.

**[R] That is not a claim that no other route exists.** Directory membership
was not checked (above), and whether a non-elevated account can control a
system logger other than the legacy NT Kernel Logger remains open at §8. The
`StartTraceW` conditions also govern tracing sessions, not event-log channel
enablement, which §7 keeps separate.

**[A] This is not the cost that the T3 candidate was rejected for.** T3
required a new local account, a password in the workflow, and machine-wide ACL
modification. Elevation here is a UAC **consent** prompt on an account that is
already an administrator: no password, no new account, no ACL change. Whether
an elevated *observation* process is acceptable where an elevated *isolation*
mechanism was rejected is a separate ruling, and the bounded-scope reasoning
does not transfer automatically in either direction.

### 3.4 [V] `Microsoft-Windows-Kernel-File` event inventory on build 26300

**Command of record**, run by the CEO on the target, 2026-11-26 local:

```
wevtutil gp Microsoft-Windows-Kernel-File /ge /gm:true
```

**Output of record:** the complete provider registration, returned to this
session in full and quoted below from that output. GUID
`{EDD08927-9CC4-4E65-B970-C2560FB5C289}`:

**25 tasks:** `NameCreate NameDelete Create Cleanup Close Read Write
SetInformation SetDelete Rename DirEnum Flush QueryInformation FSCTL
OperationEnd DirNotify DeletePath RenamePath SetLinkPath SetLink
CreateNewFile SetSecurity QuerySecurity SetEA QueryEA`

**9 keywords:** `FILENAME FILEIO OP_END CREATE READ WRITE DELETE_PATH
RENAME_SETLINK_PATH CREATE_NEW_FILE`

**1 channel** (`Microsoft-Windows-Kernel-File/Analytic`), **1 level**
(`win:Informational`), **1 opcode** (`win:Info`).

**[O] The comparison against a build-18990 manifest is recorded as not
independently reproducible, and is reclassified from `[V]`.** The comparison
made during the assessment was that this set matches a published build-18990
manifest with one evolution — `SetLink` where 18990 carried a duplicate
`Rename` at value 29. **The location of that manifest was not recorded at the
time, and could not be re-identified at review**: the provider pages checked
on 2026-11-26 local / 2026-11-27 UTC carry the GUID but no task
values, so they cannot serve as the baseline. A comparison whose baseline
cannot be located is not verified evidence, whatever it reported.

**[R] Nothing in this finding depends on that comparison.** The load-bearing
results are the inventory itself (above, from the target) and §3.5's negative
over it. The comparison is retained only as a record of what was done, and
must either be re-established against a named manifest source and revision or
be dropped before it is cited anywhere.

### 3.5 [V] No mapping-, section- or paging-named task in the inventory

**Command of record**, run by the CEO on the target, 2026-11-26 local:

```
wevtutil gp Microsoft-Windows-Kernel-File /ge /gm:true |
  Select-String -Pattern "Map|Section|Paging|Mm"
```

**Three separate observations, preserved as three**, not merged into one:

| # | Invocation | Result |
|---|---|---|
| 1 | First run of the filtered command | Empty return |
| 2 | Second run of the filtered command | Empty return |
| 3 | Third run of the filtered command | Empty return |

Each is a **separately executed** observation of the same condition. They are
recorded separately to preserve the execution history, **not to imply
independent evidence**: all three use the same command against the same
provider registration on the same target state. Repetition establishes that
the result was **reproducible across invocations**; it does not supply three
independent sources.

**[R] This is a negative result, not a command failure.** The same base
command, unfiltered, returned the complete registration recorded at §3.4, and
a name-filtered run of it returned the task names. A failing command would
have returned nothing in every case. The
distinction is between *"we could not see"* and *"we looked and it is not
there"*; this is the second.

**[R] What it settles and what it does not.** It settles that no **named**
mapping event exists in this provider on this build. It does **not** settle
whether a paging writeback surfaces under the existing `Write` task: a
manifest has no vocabulary for "paging", so registration metadata cannot
answer that either way.

---

## 4. THE CANDIDATE ASSESSMENT

### 4.1 [R] Coverage against the complete five-part scope

Agreement v8 §7.6's write-set audit scope has five parts. They are listed in
full here so that the concentration of §4.2 to §4.4 on two of them is visible
rather than silent.

| Part of agreement v8 §7.6's scope | What this assessment reaches |
|---|---|
| **1. Operations observed** — eight operations, *"Not open-for-write alone"* | **Reached at two items.** The memory-mapped-writes item throughout; the plain `write` item for the audit-hook candidate only (§4.3). The remaining six items were not separately assessed for any candidate |
| **2. Execution paths exercised** — seven, stated as a minimum | **Not reached.** A path set is a test-design question independent of mechanism. F8's own path set remains an open G0a item and must not be inherited from C9's (register v3 §4.3) |
| **3. Child processes** — the audit follows them, or the architecture prohibits the inspector spawning them | **Partly reached.** Observation side: `_winapi.CreateProcess` is the Windows-relevant audit event, subject to §5's documented limits. Prohibition side: recorded as an **unverified hypothesis** at §8, not an automatic pass |
| **4. Comparison** — canonicalised paths, exact-set against the allowlist | **Not reached.** Independent of the mechanism question |
| **5. Allowlist declared independently, never inferred** | **Not reached as a mechanism question.** Invoked at §7 only as the standard against which that channel's unresolved loss-detection risk is judged. No closure is asserted there, on that standard or any other |

**[R] Nothing in parts 2, 4 or 5 is established by this document**, and no
part is narrowed by it. Agreement v8 §14.14 decides a mechanism; it does not
license trimming the scope that mechanism must cover.

### 4.2 Candidates at the memory-mapped item and at attribution

| Candidate | Level 1 | Level 2 | Level 3 | Attribution to inspector | Privilege on target |
|---|---|---|---|---|---|
| **Python audit hooks** | Yes — `mmap.__new__` carries `access` | **No** | No | In-process, inherent | Ordinary user |
| **Manifest `Kernel-File` ETW** | **No** (§3.5) | Untested — paging under `Write` | No | Not assessed | **Elevation required** (§3.3) |
| **Classic `FileIo` ETW** | Not established | **Untested** — `IoFlags` exists, paging inclusion undocumented | No | `TTID` present; paging attribution unresolved | **Elevation required for the NT Kernel Logger route** assessed here; a non-elevated account's control of a *different* system logger is untested (§8) |
| **Filesystem minifilter** | Yes — `SyncType`/`PageProtection` | **Yes, documented** | No | **Unresolved; attribution for delayed paging I/O not established** (§6) | Admin **plus a signed kernel driver** |
| **`/Analytic` channel** | — | — | — | — | **Non-elevated enablement unresolved** (§7). Disabled on the target; the descriptor does not establish who may enable it under System isolation |

**[R] Observation and enforcement are not the same column.** Audit hooks can
veto an audited operation (§5); ETW is observation only, with no interception
point; a minifilter can block, but blocking is not what agreement v8 §7.6 asks of
the audit. The write-set audit is **detection, one-way** — agreement v8 §7.6's
own ruling on C9(iii) — so enforcement capability is not a substitute for
coverage in any row above.

### 4.3 [V] A second part-1 shortfall, audit hooks only

**The CPython audit events table contains no event for writing to an
already-open file object or descriptor.** The table states that it *"contains
all events raised by `sys.audit()` or `PySys_Audit()` calls throughout the
CPython runtime and the standard library"*; it was read end to end for this
finding, and **no event name contains "write"** — there is no `io.FileIO.write`,
no `os.write`, no `file.write`. `open` carries `path, mode, flags`, so a hook
sees the **intent** to write at open time and the act never.

**[R] That is independently disqualifying under agreement v8 §7.6.** The
operations list contains `open-for-write` *and* `write`, closing with *"Not
open-for-write alone."* Audit hooks therefore fail part 1 at the plain `write`
item as well as at the memory-mapped item — two separate shortfalls, not one.

**[V] Scope of that negative.** The table enumerates CPython's own events and
states it *"may not represent events raised by other implementations."* The
negative is therefore about **CPython's published event table**, not about
third-party code that raises its own events, and **not** a test of the target
interpreter's behaviour — no audit hook was installed and no event was
observed on the target.

**[O] The documentation source is pinned as far as it can be, and the pin is
imperfect.** Recorded so the gap is visible rather than assumed away:

| Item | Position |
|---|---|
| URL read | `https://docs.python.org/3.14/library/audit_events.html` |
| Version the page declares | **"Python 3.14.10 documentation"** — in its `<title>` and breadcrumb |
| Interpreter on the target (§3.2) | **Python 3.14.6** |
| Is the URL an immutable snapshot? | **No.** It is a maintained branch. Its canonical link points at `/3/`, and the sibling page `c-api/sys.html` carried *"Last updated on Nov 26, 2026 (23:29 UTC)"* when read — a rebuild on the day of reading. The audit-events page's own footer timestamp was read through a summary rather than verbatim and is not relied on here |
| What that means | **The table read describes a later patch release than the target runs**, and the URL alone does not fix the content that was read |

**[R] The consequence for §4.3, stated exactly.** The negative holds **for the
3.14.10 audit-events table as read on 2026-11-26 local / 2026-11-27 UTC**.
Python publishes documentation per minor version, so no 3.14.6-specific page
exists to read instead. **A reproducible pin would require the archived
documentation bundle for 3.14.6, or the CPython source at tag `v3.14.6`** —
neither was retrieved, and retrieving one is not authorised by this
assessment. Until that is done, §4.3's shortfall is **evidenced against a
published table of a neighbouring patch release**, not against the target's
own interpreter.

**[R] No argument is offered that the mismatch probably does not matter.** An
earlier draft reasoned that a write event would have had to be **removed**
between 3.14.6 and 3.14.10, on the premise that audit events are added across
versions rather than withdrawn within a patch series. **That premise was never
established**, and an `[A]` tag identifies reasoning without making its
premise reliable. The argument is withdrawn. The bounded conclusion stands on
its own: the 3.14.10 published table contains no write event, the target runs
3.14.6, the target's own audit-event behaviour has not been tested, and the
negative is therefore established **against the published 3.14.10 table and
not conclusively against the target interpreter**.

### 4.4 [V] The two ETW providers are distinct

**They were conflated in an earlier draft of this assessment.** Classic
`FileIo` is `class FileIo : MSNT_SystemTrace`, GUID
`{90cbdc39-4a3e-11d1-84f4-0000f80464e3}`, enabled by
`EVENT_TRACE_FLAG_DISK_FILE_IO` in a kernel logging session. Manifest
`Kernel-File` is `{EDD08927-9CC4-4E65-B970-C2560FB5C289}`. The manifest's
silence says nothing about the classic classes. Correcting that conflation is
why §3.5's negative is scoped to one provider only.

**[V] `FileIo_ReadWrite` members**, per Microsoft: `Offset IrpPtr TTID
FileObject FileKey IoSize IoFlags`, where `IoFlags` is *"IO request packet
flags specified for this operation."* **Neither Microsoft page names
`IRP_PAGING_IO` or states that paging I/O is included**, and neither lists the
flag values. The field that would carry it exists; whether it does is
documented neither way.

---

## 5. THE AUDIT-HOOK POSITION, STATED PRECISELY

**[R] Python audit hooks do not reach Level 2, and do not observe the plain
`write` operation either (§4.3)** — two independent grounds. They therefore
cannot be the F8 or C9 write-set mechanism. They remain of interest for the
operations the table does cover, and for the child-process part of the scope.

**[V] What they cover**, according to the **CPython 3.14.10 audit-events
table identified at §4.3** — not independently verified against the target's
3.14.6 interpreter:
`open` (`path, mode, flags`), `os.rename`, `os.remove`, `os.mkdir`,
`os.truncate`, `os.link`, `os.symlink`, `shutil.copyfile`, `shutil.move`,
`mmap.__new__` (`fileno, length, access, offset`), and for process creation
`subprocess.Popen`, `os.system`, `os.exec`, `os.spawn`, `os.posix_spawn`,
`os.fork`, plus the internal `_winapi.CreateProcess`.

**[V] On this target the Windows-relevant internal process event is
`_winapi.CreateProcess`.** The `_posixsubprocess.fork_exec` event added in
Python 3.14 is POSIX-only and does not apply.

**[V] Enforcement, not merely observation.** Python's documentation states a
hook may *"raise an exception to abort the operation, or terminate the process
entirely."* So a hook can veto an audited operation.

**[V] Documented limits, quoted.** *"malicious code can trivially disable or
bypass hooks added using this function"*; *"At a minimum, any
security-sensitive hooks **must** be added using the C API
`PySys_AddAuditHook()` before initialising the runtime, and any modules
allowing arbitrary memory modification (such as ctypes) should be completely
removed or closely monitored."* The scope is stated as actions *"whether by
Python or **libraries written in Python**."*

**[R] What that does and does not establish about native code.** The published
event table **does not establish comprehensive coverage of operations
performed directly by native libraries**; their behaviour and their
dependencies would require separate examination. It does **not** follow that
native extensions cannot raise audit events — a native extension can call the
audit API. The finding here is a **coverage gap to be examined**, not a claim
that every native library bypasses auditing. Corrected from an earlier draft,
which said native libraries were *"outside by the documentation's own
terms."*

**[V] What the C API page states.** `PySys_AddAuditHook` *"Return[s] zero on
success and non-zero on failure,"* is *"safe to call before
`Py_Initialize()`,"* and its hooks *"are called for all interpreters created
by the runtime."* The confirmability caveat appears in one paragraph, quoted
whole rather than in part:

> If the interpreter is initialized, this function raises an auditing event
> `sys.addaudithook` with no arguments. If any existing hooks raise an
> exception derived from Exception, the new hook will not be added and the
> exception is cleared. As a result, callers cannot assume that their hook has
> been added unless they control all existing hooks.

**[A] The pre-initialisation reading is an inference over that chain, not a
condition stated on the caveat itself.** The conditional opens the first
sentence, not the third: the auditing event is raised only if the interpreter
is initialized; the new hook is dropped only when an existing hook raises on
that event; so before initialisation there is no event, no existing hook to
raise, and no silent rejection. The conclusion follows, but by reasoning
across three sentences rather than from one that says so.

**[A] Correction to an earlier position.** This section previously recorded
the caveat as *stated* under that condition and classed the result `[V]`. The
page does not state it that way. The conclusion is unchanged; its
classification is, and it is now `[A]`.

**[A] A feasibility cost that follows.** Pre-initialisation installation
requires a native host embedding CPython and calling the C API before
`Py_Initialize`. `py -m engine.…` is not such a host. The documented
security-grade installation path therefore implies **new C code and a
launcher**, which is outside the current plan.

**[O] The dependency set is not auditable yet.** No acquisition path exists,
so there is no dependency set to examine for compiled extensions that write,
spawn or map outside the hooks' reach. This is a design question after the
mechanism decision, not a target inspection.

---

## 6. THE MINIFILTER — LEVEL 2 DOCUMENTED, ATTRIBUTION NOT

**[V] Level 2 is documented.** Microsoft's filter-driver guidance states: *"A
file system filter driver that monitors file changes will miss changes to such
files if it doesn't handle this condition. In general, a filter that needs to
deal with memory-mapped I/O has to filter paging I/O."* Section
synchronisation additionally exposes `SyncType` (set to
`SyncTypeCreateSection` when a section is created), `PageProtection` and
`OutputInformation` — so a minifilter reaches Level 1 as well.

**[V] Attribution is not documented for this case.** The governing page,
`FltGetRequestorProcessId`, uses **two formulations of process attribution**:

- Return value: *"returns the process ID for the process associated with the
  thread that **originally requested** the I/O operation. If the operation is
  not associated with any thread, FltGetRequestorProcessId returns zero."*
- Remarks: *"returns the process ID for the process that the requesting
  thread is **currently attached to**. This process may or may not be the same
  process that created the thread."*

**[V] The page does not explain how either formulation applies to delayed
paging I/O, or to operations performed by system worker threads.** It is
silent on paging I/O, on system threads and on the System process. No claim is
made here that the two formulations contradict each other; the unresolved
issue is that neither is explained for the case this mechanism would depend
on.

**[A] Why that case is the one that matters.** A modification to a mapped view
is not itself a file write; the write reaches the file when the modified pages
are flushed, which is why the filter-driver guidance tells filters to handle
paging I/O at all. **The thread and process context in which that flush
arrives is not documented on either page**, and this finding makes no claim
about how often it is a system thread rather than the modifying thread — that
frequency is **not established by any source read here**. The attribution
problem is that the context is undocumented, not that it is known to be
wrong.

**[R] The minifilter is therefore the strongest documented Level 2 candidate
and is not a solution.** Agreement v8 §7.6 requires writes to be attributed
to the inspector. Observing a paging write and attributing it are separate
requirements, and the second is unestablished.

**[A] Cost, recorded so the candidate is not read as available.**
Administrator rights plus a signed kernel driver, plus driver engineering and
verification. The Windows API supporting paging-I/O filtering does not make a
mechanism exist.

---

## 7. THE `/Analytic` CHANNEL — ENABLEMENT UNRESOLVED

**[V] `Microsoft-Windows-Kernel-File/Analytic` channel configuration**, from
`wevtutil gl`:

```
enabled: false        isolation: System
retention: true       autoBackup: false
maxSize: 1052672      fileMax: 1
channelAccess: O:BAG:SYD:(A;;0xf0007;;;SY)(A;;0x7;;;BA)(A;;0x3;;;BO)
               (A;;0x5;;;SO)(A;;0x1;;;IU)(A;;0x3;;;SU)(A;;0x1;;;S-1-5-3)
               (A;;0x2;;;S-1-5-33)(A;;0x1;;;S-1-5-32-573)
```

**[V] The reported descriptor is the documented default for System
isolation, unmodified.** Microsoft's channel-schema page publishes the default
access descriptor for each isolation value. The System default it publishes is
character-for-character the descriptor reported by the target above, ACE for
ACE and in the same order. **This channel has no customised access
descriptor**: the effective policy is the platform default for System
isolation, not a channel-specific modification. Corrected from an earlier
draft, which said the channel carries *"no channel-specific access policy at
all"* — there **is** a System-isolation access policy; what the evidence
establishes is that it has not been customised.

**[V] Microsoft's own annotations of that default**, from the same page:
`(A;;0x7;;;BA)` is *"built-in admins (read, write, clear)"*, `(A;;0x1;;;IU)`
is *"INTERACTIVE LOGON (read)"*, `(A;;0x1;;;S-1-5-32-573)` is *"event log
readers (read)"*. An earlier draft decoded these as `[A]`, ours; the decoding
was right and is now quotable rather than inferred.

**[V] But under System isolation those rights do not govern the channel.** The
same page states: *"If the isolation attribute is set to Application or
System, the access descriptor controls read access to the file (the write
permissions are ignored)."* Only *"If the isolation attribute is set to
Custom"* does the descriptor control *"write access to the channel."* **This
channel reports `isolation: System`**, so the `BA` / `IU` rights govern read
access to the backing file, and the write bits in the descriptor are ignored.

**[V] Microsoft's channel-schema page is silent on the permission required to
change a channel's enabled state.** It defines the `enabled` attribute and its
effects and says nothing about who may change it.

**[R] The `StartTraceW` requirements quoted at §3.3 do not answer this
either.** Those conditions govern control of an **ETW tracing session**,
including the NT Kernel Logger. **Enabling a manifest event-log channel is a
different operation**, and the privileges for one are not evidence about the
other. Treating them as interchangeable would be the provider-conflation
defect of §4.4 in another place.

**[V] What the output establishes**, kept separate from what is concluded:

| # | Established from the output |
|---|---|
| 1 | The channel is **disabled** — `enabled: false` |
| 2 | Isolation is **System**, and the access descriptor is the unmodified platform default for that isolation value |
| 3 | Under System isolation the descriptor governs **read access to the backing file**; its write permissions are ignored, so it says nothing about channel writes or enablement |
| 4 | **Retention is enabled**, with a maximum size of approximately 1 MB (`maxSize: 1052672`) and a single file (`fileMax: 1`) |
| 5 | **No per-process filter is specified in the reported channel configuration.** Whether the provider emits all relevant file-activity events across processes is a separate event-coverage question, not established by this output |

**[R] The conclusion, stated at the strength the evidence supports.** The
channel is disabled. **The reported access descriptor does not establish who
may enable it under System isolation.** The non-elevated enablement question
**remains unresolved**. The channel is therefore **not demonstrated to be an
available non-elevated route**, and this finding **does not establish that the
route is unavailable**.

**[R] Why the distinction is kept.** A disabled channel plus an unresolved
permission question is not a rejection. Reading it as one would turn an open
question into a negative finding on the strength of the channel's current
state — the same evidence-class error that §3.4's manifest correction removed,
and the error §11 exists to prevent.

**[A] The absence of a channel-level filter is an operational constraint, not
a proof.** Because the configuration specifies no per-process filter,
per-process selection would have to be done after collection, by the
consumer. That is a cost and a design requirement on any candidate built from
it. It is **not** independent evidence that complete observation is
impossible, and is not relied on as such. **Nor is it evidence that coverage
is complete**: what the provider actually emits, for which processes, is the
separate event-coverage question of item 5 and is untested here.

**[O] Completeness and loss detection are unresolved, not settled.**
Retention is enabled, and the backing file has a configured maximum size of
approximately 1 MB with a single file. **What the documentation establishes is
that existing events are not overwritten and that file growth stops at the
maximum size.** The handling of subsequent events, and whether event loss can
be detected reliably, **remain unverified**. This finding therefore asserts
neither that the channel stops accepting events when full nor that a full log
and a quiet log are indistinguishable from outside. It records an **unresolved
completeness and loss-detection risk**, which would have to be resolved before
the channel could carry evidence either way. Corrected twice: an earlier draft
stated the indistinguishability as established fact, and a later one stated
the stops-accepting behaviour as established.

**[R] Why that risk matters while it is unresolved.** If silence could mean
*"no prohibited write occurred"* or *"the log filled seconds in"* with no way
to tell which, the audit would certify itself in the manner agreement v8 §7.6
and register v3 §4.2 forbid. That is a reason the channel **cannot yet carry
evidence**, not a reason to call the route closed. **No ground of closure is
asserted in this section**: not the disabled state, not the descriptor, not
the machine-wide scope, and not the loss-detection question.

---

## 8. WHAT REMAINS UNTESTED

**[O] Does a paging writeback surface under `Kernel-File`'s existing `Write`
task, and does its payload distinguish paging from ordinary I/O?**

**[O] Does classic `FileIo_ReadWrite` fire for paging I/O with
`IRP_PAGING_IO` in `IoFlags` on this build?**

**[O] Can such a write be attributed to the originating process?**

**[O] Can a non-elevated account control a system logger that is not the
legacy NT Kernel Logger?** Agreement-external: Microsoft's system-logger
conditions are not privileges, but session control remains restricted per
§3.3.

**[O] What permission is required to enable a System-isolation manifest
event-log channel?** Microsoft's channel-schema page is silent on it, and the
channel's access descriptor does not answer it under System isolation (§7).
The `StartTraceW` conditions at §3.3 govern ETW tracing sessions, which is a
different operation. Until this is answered the `/Analytic` candidate is
neither available nor excluded.

**[O] Does the architecture in fact prohibit the inspector spawning child
processes?** Agreement v8 §7.6 offers this as a disjunct — follow children, or
prohibit spawning, *"which is simpler and statically checkable."* **Statically
checkable is not statically checked.** No acquisition path exists, so there is
no inspector source or dependency set to check, and a compiled dependency that
spawns a helper would defeat the prohibition without appearing in Python
source. The prohibition is recorded here as a **hypothesis to verify**, and
the verification is a static check against real code, not a design assertion.

**[R] None of these is answerable from documentation.** Microsoft does not
publish the `IoFlags` values, and registration metadata cannot express paging
behaviour. They require a target-machine experiment.

---

## 9. THE EXPERIMENT, PRESERVED AND UNAUTHORISED

**[O] A bounded paging-I/O test is preserved as a possible future
experiment.** It was considered and **not authorised** on 2026-11-26 local,
for three reasons recorded here:

1. A **positive** result would not close F8 — attribution would remain
   unresolved, as would the minifilter attribution problem.
2. A **negative** result must not become permission to narrow the
   requirement; it would leave the whole of Level 2 as residual.
3. It crosses the read-only boundary the assessment phase respected and would
   require an elevated session and its own reviewed design.

**[R] If it is ever run, its design is reviewed before execution**, it writes
only to a scratch file outside the repository, and it touches no project
data, no `engine/output/`, and no D1/D2.

---

## 10. THE AGREEMENT v8 §14.14 RESIDUAL

**[R] No mechanism has demonstrated Level 2 coverage with reliable
attribution on this target.**

**[R] The residual is the full Level 2 memory-mapped-write coverage** — the
last item in part 1 of agreement v8 §7.6's five-part scope, not a part of it —
carried under agreement v8 §7.6 per agreement v8 §14.14's second ruling:

> **If no available mechanism covers the full scope, the shortfall is recorded
> as residual risk under §7.6 and is never closed by narrowing the scope to
> what the mechanism happens to cover.**

**[R] The scope is unchanged.** Agreement v8 §7.6's five parts stand in full,
and part 1's eight operations stand in full, including the memory-mapped-writes
item read at Level 2.

**[R] A second residual, recorded separately.** Audit hooks' blindness to the
plain `write` operation (§4.3) is a part-1 shortfall in its own right. **A
mechanism that demonstrates Level 2 coverage must also demonstrate coverage of
the ordinary `write` operation; Level 2 coverage alone does not establish
that.** A mechanism could observe paging writeback without having demonstrated
coverage of every ordinary write. The two shortfalls **may** be discharged by
the same mechanism, but **neither is treated as discharged by the other**, and
each stays separately testable until a selected mechanism's documented and
tested coverage establishes both. Recorded so that audit hooks cannot later be
read as covering part 1 apart from mappings. Corrected from an earlier draft,
which assumed Level 2 coverage would carry plain writes with it.

**[R] Recording a residual is not accepting it.** Whether this residual is
acceptable to carry into exploratory second-series acquisition is a separate
decision, reserved to the CEO, and not taken by this document.

---

## 11. WHAT THIS FINDING DOES NOT ESTABLISH

**[R] It is not a finding that Windows cannot provide the required
observation.** It is a finding that **the available evidence does not
demonstrate a mechanism providing it reliably on this target.** Absence of
evidence is not evidence of impossibility, and the distinction is load-bearing
for 4 December.

- It does **not** select, approve or recommend a mechanism.
- It does **not** advance G0a. Agreement v8 §14.14 remains open.
- It does **not** establish F8 or C9 acceptance evidence. Register v3 §4.2's
  two components — baseline-relative artifact comparison **and** write-set
  observation — both still stand, and F8's execution-path set remains an open
  G0a item that must not be inherited from C9's audit scope (register v3
  §4.3).
- It does **not** authorise an architectural prohibition on writable
  mappings. Agreement v8 §7.6 offers that disjunction for **child processes
  only**; extending it to mappings would require a separate ruling and
  potentially the standing two-way sweep of register v3 §5.6.
- It does **not** reduce the core-dump residual of agreement v8 §14.12, the
  IPC-spill question, or the C6 fixture suite requirements.
- It does **not** exclude the `/Analytic` channel. That candidate is recorded
  at §7 as **unresolved** — disabled on the target, with the enablement
  permission not established — and an unresolved permission question is not a
  negative finding. Nothing here may be cited as ruling the channel out, at
  any privilege level.

---

## 12. PROVENANCE

**[V] Every external claim in this document was read at its source during the
assessment**, not recalled. Where a source does not address a point, that is
recorded as silence rather than filled.

### 12.0 [A] Corrections made while drafting

Recorded so the reasoning is auditable.

**During the assessment:**

1. An earlier draft asserted that ETW could not observe mapped-file writeback.
   That was an **unverified negative** and was withdrawn. The position is now
   that paging inclusion is undocumented in both directions.
2. An earlier draft treated the manifest `Kernel-File` provider and the
   classic `FileIo` classes as interchangeable. They are distinct providers
   with distinct GUIDs and enabling mechanisms; §3.5's negative is scoped to
   the first only.

**At the first review, on the CEO's findings of 2026-11-26 local /
2026-11-27 UTC:**

3. §3.2 claimed the acquisition path's interpreter was *"determined, not
   inferred."* No acquisition path exists; only the launcher's current default
   is established. Corrected in place.
4. The opening banner's *"no provider assessed or contacted"* read as
   contradicting the ETW provider assessment in this same document. Narrowed
   to external acquisition and data providers, which is what the restriction
   was for.
5. §3.3 claimed the account *"is not a member"* of `Performance Log Users`.
   The output establishes absence from the **reported effective token**;
   directory membership was never checked. Corrected to the weaker claim,
   which is sufficient for the privilege assessment.
6. §7 asserted that a full log and a quiet log are *"indistinguishable from
   outside."* Loss detection was never researched. The claim is withdrawn and
   the configuration is now recorded as an unresolved completeness and
   loss-detection risk; closure now rests only on the established items.
7. The §4.2 privilege cell for classic `FileIo` read as contradicting §8's
   open question about non-elevated control of a non-legacy system logger.
   Scoped to the NT Kernel Logger route, with the open question cross-cited.

**Found while re-verifying for the first review, not on the CEO's list:**

8. §5 recorded the `PySys_AddAuditHook` confirmability caveat as *stated*
   under the condition *"If the interpreter is initialized"* and classed it
   `[V]`. Re-reading the page, that conditional opens the **first** sentence
   of the paragraph, not the sentence carrying the caveat. The pre-initialisation
   conclusion survives as an inference across three sentences, but it is
   an inference. Reclassified `[A]`, with the paragraph now quoted whole so a
   reader can check the chain rather than take the reading on trust. This
   position originated in a correction accepted on 2026-11-26; the correction
   was right in substance and wrong in its evidence class.

**At the second review, on the CEO's findings of 2026-11-26 local /
2026-11-27 UTC:**

9. §6 called the `FltGetRequestorProcessId` page *"internally
   inconsistent."* Two differing formulations are not by themselves a proved
   contradiction. Reworded to what is defensible: the page gives two
   formulations and explains neither for delayed paging I/O or for operations
   performed by system worker threads.
10. §6 stated that a mapped modification is flushed *"often by a system worker
   thread."* **No source read here establishes that frequency.** Withdrawn; the
   argument now rests only on the documented silence about the writeback's
   process context, which is sufficient for it.
11. §5 said native libraries are *"outside by the documentation's own
   terms."* The cited wording does not establish that; a native extension can
   call the audit API. Narrowed to a coverage gap requiring separate
   examination.
12. §7 read as closing the channel generally. Narrowed to the
   **non-elevated** route, with machine-wide scope demoted to an operational
   constraint that is not a ground of closure. **Superseded by correction 15**,
   which removes the closure altogether: the narrowing was still a closure,
   and the evidence does not support one.
13. §3.5's heading claimed no mapping, section or paging **event exists**;
   the evidence establishes that no such **named task appears in the
   inventory**. Heading corrected to the narrower claim; the `Write`-task
   qualification below it is unchanged. §3.2's inline code spanned a line
   break and a line beginning `*`, which breaks the code span and reads as a
   list bullet; the launcher output is now a fenced block.

**Found while re-verifying for the second review, not on the CEO's list:**

14. §3.4 carried *"[V] This set matches the published build-18990 manifest
    exactly."* Satisfying the CEO's requirement to name that manifest's
    location showed the location **was never recorded**, and it could not be
    re-identified at review. A `[V]` claim resting on a source that cannot be
    located is not verified evidence. Reclassified `[O]`, with the gap stated
    and the note that nothing in the finding depends on it. This is the same
    defect class as a wrong cross-reference in a committed record: the claim
    may well be true, and it is not evidence until its baseline is named.

**At the third review, on the CEO's findings of 2026-11-26 local /
2026-11-27 UTC:**

15. §7 concluded that *"the non-elevated Analytic-channel route is closed,"*
    inferring from the access descriptor that an ordinary interactive user
    cannot enable the channel. **That inference does not hold under System
    isolation.** Microsoft's channel-schema page states that for Application
    or System isolation the descriptor controls read access to the backing
    file and its write permissions are ignored; only Custom isolation gives
    the descriptor control over writes to the channel. This channel reports
    `isolation: System`. The conclusion is replaced with the unresolved
    position: disabled, enablement permission not established, route neither
    demonstrated nor excluded. The §4.2 row now reads *"non-elevated
    enablement unresolved,"* the section heading follows, and §8 carries the
    open question.
16. §7 leaned on the `StartTraceW` conditions quoted at §3.3. Those govern
    **ETW tracing-session** control; enabling a manifest event-log channel is
    a different operation. Recorded as a distinction rather than left to be
    read as support.
17. §12.2's heading claimed exact pages over abbreviated paths containing an
    ellipsis. Paths completed. The build-18990 row stays marked unreproducible
    pending a named manifest and revision.

**Found while re-verifying for the third review, not on the CEO's list:**

18. §7's decoding of `BA` `0x7` and `IU` `0x1` was carried as `[A]`, ours.
    Microsoft's channel-schema page publishes the default System-isolation
    descriptor **with per-ACE annotations** — *"built-in admins (read, write,
    clear)"*, *"INTERACTIVE LOGON (read)"* — so the decoding is quotable, and
    is now `[V]`. The published default is also **character-for-character the
    descriptor the target reported**, which establishes something the earlier
    draft missed: this channel carries **no channel-specific access policy**,
    only the platform default. That makes the descriptor weaker evidence
    about this channel than the earlier draft treated it as, not stronger.

**At the fourth review, on the CEO's findings of 2026-11-26 local /
2026-11-27 UTC:**

19. §7 said this channel *"carries no channel-specific access policy at
    all."* Too broad: System isolation **has** an access policy. What the
    evidence establishes is that the descriptor is **not customised** —
    identical to the published System default. Narrowed accordingly.
20. §7 stated that retention with a ~1 MB single file *"means the channel
    stops accepting events when full."* The cited material establishes that
    existing events are not overwritten and that file growth stops at the
    maximum size; it does **not** establish the handling of subsequent events
    or whether loss can be detected. Narrowed to what the documentation
    supports, with both left unverified. **This is the second correction to
    the same sentence** — the first removed an indistinguishability claim, and
    a weaker overstatement survived it.
21. **The correction log dated the review findings `2026-11-27 local`.** It
    was **2026-11-26 local / 2026-11-27 UTC** throughout: all four reviews
    fell on the same local day this document records as its dateline. The
    entries and §12.2's check date are corrected to agreement v8 §0.1's form,
    local first and then UTC. **This is the second time in this work that
    §0.1's hazard has caught a slip of mine**, the first being a day-count to
    4 December taken from the UTC date; a record that mis-dates its own
    corrections cannot be audited against the decisions it reports.

**At the fifth review, on the CEO's findings of 2026-11-26 local /
2026-11-27 UTC:**

22. §4.2's minifilter cell still read *"documentation inconsistent"* after §6
    had been corrected to say the two formulations establish no
    contradiction. **A table that contradicts its own section is the defect
    this project keeps finding**, and it survived because correction 9 changed
    the prose and not the cell. Now reads *"attribution for delayed paging I/O
    not established."*
23. §3.3 concluded that elevation satisfies the documented conditions *"and
    nothing else."* The token establishes the absence of one group from the
    effective token, not the exhaustion of every route — directory membership
    was unchecked and §8's non-legacy system-logger question is open. Narrowed
    to: the documented non-elevated routes are not established for the
    reported token, and elevation is the only route demonstrated by current
    evidence.
24. The banner read *"nothing executed on the target"* immediately before
    describing the read-only queries that were executed. The self-contradiction
    is removed: no target-modifying operation or write experiment was
    performed, and target activity was limited to read-only inspection and
    interpreter-version queries.

**[V] Item 4 of that review — the file's ending, checked.** The material the
CEO saw after the closing authorisation statement was chat commentary, not
file content. Verified: the closing authorisation statement is the last
content in the file, nothing follows it, and a scan for that commentary's text
finds none of it here. §12.4's claim stands. **No line number is quoted for
that position**: writing this note moved it, which is why §12.3 keeps counts
out of the document's own claims about itself.

**At the sixth review, on the CEO's findings of 2026-11-26 local /
2026-11-27 UTC:**

25. §3.5 called the three empty returns *"three independent empty returns."*
    They are three **separately executed** observations of the same condition
    using the same command against the same registration and target state.
    Repetition establishes reproducibility across invocations, not independent
    evidence. Reworded, with the reason for recording all three kept.
26. §7's established item 5 read that the channel *"carries file activity for
    every process."* The configuration establishes only that **no per-process
    filter is specified in it**; what the provider emits, for which processes,
    is a separate event-coverage question. Corrected, and the dependent
    paragraph below the table corrected with it — **it now also records that
    the absence of a filter is not evidence that coverage is complete**, which
    is the same error in the opposite direction.
27. §4.3 and §5 identified their source only as the Python 3.14
    documentation. **Pinning it exposed a mismatch**: the 3.14 branch pages
    declare themselves *"Python 3.14.10 documentation"*, while the target runs
    **3.14.6** (§3.2), and the branch is rebuilt rather than frozen — the
    `c-api/sys` page carried *"Last updated on Nov 26, 2026 (23:29 UTC)"* on
    the day of reading. §4.3 now carries a pin table stating the URL, the
    declared version, the target version, and that a reproducible pin needs
    the 3.14.6 documentation bundle or CPython at tag `v3.14.6`, neither
    retrieved. The negative is stated against the table as read, and the
    target's own interpreter behaviour is recorded as untested.

**At the seventh review, on the CEO's findings of 2026-11-26 local /
2026-11-27 UTC:**

28. §4.3 argued that the 3.14.6 / 3.14.10 mismatch probably does not matter,
    because a write event would have had to be **removed** within a patch
    series. **The premise — that audit-event inventories do not lose entries
    between patch releases — was never established.** An `[A]` tag identifies
    reasoning; it does not make the reasoning's premise reliable. The argument
    is withdrawn rather than re-tagged. The bounded conclusion needs no such
    support.
29. §10 stated that the plain-`write` shortfall *"does not enlarge the
    mechanism residual — a mechanism that reached Level 2 would cover plain
    writes as well."* **Level 2 coverage does not by itself establish coverage
    of ordinary writes**: a mechanism could observe paging writeback without
    having demonstrated coverage of every ordinary write. Corrected so the two
    shortfalls stay separately testable, and **neither is treated as
    discharged by the other**. This was a new assumption introduced while
    preserving a distinction — the failure mode of fixing one claim by leaning
    on another.
30. §5 identified its source as *"the CPython audit events table at Python
    3.14,"* less precisely than §4.3's pin. Now cites the **3.14.10**
    audit-events table identified at §4.3, with the statement that it is not
    independently verified against the target's 3.14.6 interpreter.

**[V] How the §4.3 negative was established, given correction 1 above.** An
enumerated, self-declared-complete table permits a negative that an
undocumented behaviour does not. The CPython audit events table was read **end
to end** — both its main and internal-events tables — and the absence of any
write event is a negative over that enumeration, not an inference from
silence. That is the difference between §4.3 and the assertion withdrawn in
correction 1, where Microsoft publishes no enumeration to be absent from.

### 12.1 Project documents

Agreement v8 §0, §0.1, §7.6, §12, §14.12, §14.14; register v3 §4.2, §4.3,
§5.6; the T1 finding of 2026-11-25; the isolation-search decision of
2026-11-25 as corrected 2026-11-26.

### 12.2 External pages, by the claim each supports

Complete canonical paths. Where an earlier draft wrote abbreviated paths with
an ellipsis under a heading claiming exact pages, the paths are now whole.

| Claim | Page |
|---|---|
| The audit-event negative of §4.3 — no write event, table read end to end, main and internal tables; the completeness sentence; *"may not represent events raised by other implementations"*; `open`, `mmap.__new__`, `os.rename`, `os.remove`, `os.truncate`, `shutil.copyfile`, `shutil.move`; `_winapi.CreateProcess`, `_posixsubprocess.fork_exec` | `https://docs.python.org/3.14/library/audit_events.html`, which declares itself **"Python 3.14.10 documentation"**. **A maintained branch, not an immutable snapshot** — see §4.3's pin table and the mismatch against the target's 3.14.6 |
| *"raise an exception to abort the operation, or terminate the process entirely"*; *"malicious code can trivially disable or bypass"*; the `PySys_AddAuditHook()` / ctypes sentence; *"libraries written in Python"* | `https://docs.python.org/3.14/library/sys.html` — `sys.addaudithook`. Declares itself **"Python 3.14.10 documentation"** |
| *"safe to call before `Py_Initialize()`"*; *"called for all interpreters created by the runtime"*; the confirmability paragraph quoted whole at §5 | `https://docs.python.org/3.14/c-api/sys.html` — `PySys_AddAuditHook`. Declares itself **"Python 3.14.10 documentation"**, footer *"Last updated on Nov 26, 2026 (23:29 UTC)"* — the rebuild timestamp that establishes the branch is not frozen |
| The audit-hook design and its stated threat model | `https://peps.python.org/pep-0578/` |
| The ETW **tracing-session** control quotations at §3.3 — which §7 records as *not* governing channel enablement | `https://learn.microsoft.com/en-us/windows/win32/api/evntrace/nf-evntrace-starttracew` |
| `FileIo_ReadWrite` members and the `IoFlags` description at §4.4 | `https://learn.microsoft.com/en-us/windows/win32/etw/fileio-readwrite` |
| The classic `FileIo` class and `MSNT_SystemTrace` identity at §4.4 | `https://learn.microsoft.com/en-us/windows/win32/etw/fileio` |
| **§7's isolation ruling** — *"If the isolation attribute is set to Application or System, the access descriptor controls read access to the file (the write permissions are ignored)"*; the Custom contrast; the published System-isolation default descriptor and its per-ACE annotations; silence on the permission to change `enabled` | `https://learn.microsoft.com/en-us/windows/win32/wes/eventmanifestschema-channeltype-complextype` |
| **§7's retention statement** — that existing events are not overwritten and that file growth stops at the configured maximum, with the handling of subsequent events and the detectability of loss **not** established there | `https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-even6/f628d868-3810-4efe-bf44-c6e6901bf30e` |
| **The minifilter attribution gap at §6** — the two formulations of process attribution | `https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/fltkernel/nf-fltkernel-fltgetrequestorprocessid` |
| **The minifilter paging-I/O requirement at §6** — *"a filter that needs to deal with memory-mapped I/O has to filter paging I/O"* | `https://learn.microsoft.com/en-us/windows-hardware/drivers/ifs/memory-mapped-files-in-a-file-system-filter-driver` |
| `SyncType`, `PageProtection`, `OutputInformation` for `IRP_MJ_ACQUIRE_FOR_SECTION_SYNCHRONIZATION` | `https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/fltkernel/ns-fltkernel-_flt_parameters` |
| The minifilter writeback-context gap at §6 | Established by the **silence** of the two minifilter pages above: neither names the agent performing the writeback, its timing, or the process context it arrives in. No page read here states a frequency |
| **The 25-task comparison baseline — NOT REPRODUCIBLE** | A build-18990 `Microsoft-Windows-Kernel-File` manifest whose **location was not recorded** and could not be re-identified. Checked 2026-11-26 local / 2026-11-27 UTC: `https://winevt-kb.readthedocs.io/en/latest/sources/eventlog-providers/Provider-Microsoft-Windows-Kernel-File.html` and its `_sources/.../Provider-Microsoft-Windows-Kernel-File.md.txt` carry the GUID but **no task values**, so neither is the baseline. **This row stays marked unreproducible until a named manifest and revision are found.** See §3.4: reclassified `[O]`, and nothing depends on it |

**[O] One source item is named without a per-claim page above**: the
AutoLogger documentation, consulted on session configuration and not relied on
for any claim stated here. It is listed so the reading is on the record, not
to support a claim.

### 12.3 [R] Status of this document's own measurements

Any SHA-256, byte count and line count reported for **this file** are
**drafting-environment measurements, reported**, not measurements independently
verified on the target. They are to be re-measured on the target as part of
installation, by the same procedure used for every previous install, and the
installed figures are the ones of record. The agreement v8 hash at §3.1 is
different in kind: it was matched on both sides before any clause was quoted.

### 12.4 [V] Document hygiene

This file was scanned before delivery for drafting commentary, and contains
none. It ends at the closing authorisation statement. No session narration,
tag-convention working or draft reasoning appears in it at any point.

---

**Nothing in this document authorises tooling, acquisition, provider
assessment, D1/D2 access, hypothesis generation, mechanism selection, or gate
advancement.**
