# PHASE 50 — ROUTE 4 — G0a — FIVE-DOCUMENT INSTALL RECORD

Recorded 2026-12-01 local (America/Jamaica, UTC−05:00) / 2026-12-02 UTC.

**Authorises nothing.** A record of state. No staging, commit, push or gate
advancement follows from it.

## 1. Sequence

| Step | Local time | Result |
|---|---|---|
| Plan drafted (`489FD713…`) | 2026-12-01 | sent for lock |
| Phase 0, read-only pre-state | 19:53:08 | every check as expected |
| Plan locked | after Phase 0 | CEO: "Lock as drafted" |
| Installer v1 parse check on 5.1 | before 20:00 | 0 errors; 18,017 bytes; `57D01164…` |
| Run direction | before 20:00 | CEO: "Run it" |
| Installer v1 run | 20:00:06 | **RESULT: PASS** |
| Commit block parse check on 5.1 | before 20:06 | 0 errors; 11,048 bytes; `5650A2E1…` |
| Local commit (CEO: "Commit locally") | 20:06:23 | **RESULT: PASS**, commit `3f1d2e2` |
| Push block parse check on 5.1 | before 20:11 | 0 errors; 6,763 bytes; `25218474…` |
| Push (CEO: "Push all three") | 20:11:31 | **RESULT: PASS**, `291d87c..3f1d2e2` |

## 2. [V] Pre-state (Phase 0, CEO's machine)

- HEAD `ce311fe5b5c4faf624bac239a6cd8c4ed9cb9b34`.
- `origin/main` `291d87c9c1e65ec1f137c9eebf215c70ff256738`. `ce311fe` and
  `9682758` are local and unpushed.
- Working tree: 0 staged and 0 modified. The only untracked files are the
  17 in `engine/output/`, identical to the 2026-11-26 baseline.
- The five committed G0a documents in `docs\`: `AA63E58C`, `BCB8D704`,
  `6078A349`, `C6E456E7`, `706465F5`.
- `APEX_DEFERRED_FIXES.md` holds N12–N15, so the deferred-fixes insert
  keeps the number N16.

## 3. [V] Installed (CEO's run of installer v1, 20:00:06 local)

The installer left the five files untracked in `docs\`. They were then
committed locally at `3f1d2e2` (§4).

| File | SHA-256 | Probe line |
|---|---|---:|
| `…FINDING_WRITE_SET_MECHANISM.md` | `4208DF2D…` | 3 |
| `…TWO_PROCESS_ENUMERATION.md` | `465F3754…` | 3 |
| `…STEP_5_F8_FORMAL_SCOPE.md` | `77B17EE9…` | 16 |
| `…CONTROL_TO_GATE_TRACEABILITY_v3_REVISED_2026-12-01.md` | `2074029C…` | 39 |
| `…STEP_5_ERRATUM_2026-12-01.md` | `74046B2F…` | 78 |

Post-state checks, all PASS:

- 0 staged and 0 modified;
- exactly these five untracked outside `engine/output/`;
- the `engine/output/` list unchanged;
- HEAD and `origin/main` unchanged;
- the committed G0a hashes unchanged;
- `docs\` holds 10 G0a files.

## 4. [V] Local commit (CEO's run of the commit block, 20:06:23 local)

- New HEAD `3f1d2e2`, parent `ce311fe`. `origin/main` is unchanged at
  `291d87c`.
- The commit contains exactly the five additions.
- For each file, the committed blob equals the file on disk, and the file's
  SHA-256 equals the manifest.
- After the commit: 0 staged, 0 modified, 0 untracked outside
  `engine/output/`, and 17 in `engine/output/`.
- Pushed afterwards (§5).

## 5. [V] Push (CEO's run of the push block, 20:11:31 local)

- `git push origin main`, a plain fast-forward of exactly three commits:
  `9682758`, `ce311fe` and
  `3f1d2e2858780db3d6ca5934126daeb3b4f5e239`. No force.
- Git reported `291d87c..3f1d2e2  main -> main` to
  `github.com/dagmarbrown965-wq/apex-ultra`.
- The local `origin/main` equals HEAD, `3f1d2e2`.
- **Read back from the remote** (`git ls-remote origin refs/heads/main`):
  `3f1d2e2`.
- The tree is unchanged: only the 17 untracked files in `engine/output/`.

## 6. What this does and does not establish

- **Installed, committed and pushed.** The five documents exist in `docs\`,
  in commit `3f1d2e2`, and on `origin/main`. They can be cited as
  filesystem-existing (N12) for 4 December.
- The single-file finding installer (`apex_finding_install_v1.ps1`) was
  **not run**. It is superseded by this install and kept as a record.
- **Still open, each a separate decision:**
  - the N16 insert;
  - architecture closure;
  - Step 6.

---

**Nothing in this record authorises gate advancement, architecture
closure or Step 6.**
