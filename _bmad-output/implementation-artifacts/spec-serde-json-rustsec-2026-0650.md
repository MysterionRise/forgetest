---
title: 'December 2026 RustSec remediation: serde_json, url and quinn-udp, lockfile-only'
type: 'chore'
created: '2026-12-16'
status: 'done'
baseline_commit: 'a8822fed4d67ed9d4a19e280fa097dda9eacf616'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/implementation-artifacts/spec-rustls-webpki-rustsec-2026-0382.md'
  - '{project-root}/_bmad-output/project-context.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** `cargo audit` fails on the default branch and on every open pull
request. Five advisories that reached the RustSec database after the
2026-11-04 refresh affect three locked packages:

| Advisory | Locked package | Fixed in |
|---|---|---|
| RUSTSEC-2026-0650, RUSTSEC-2026-0649 | `serde_json` 1.0.154 | 1.0.157 |
| RUSTSEC-2026-0659 | `serde_json` 1.0.154 | 1.0.156 |
| RUSTSEC-2026-0592 | `url` 2.5.8 | 2.5.9 |
| RUSTSEC-2026-0538 | `quinn-udp` 0.5.15 | 0.5.16 |

Since 2026-12-16 a ruleset on `master` requires all seven CI jobs, so nothing
can merge until this lands. The branch is stacked on pull request #56
(`a8822fe`), because master alone still carries RUSTSEC-2026-0382.

Routing: ruling R4, not the urgent procedure. By inspection, only
RUSTSEC-2026-0650 is reachable from untrusted input in workspace code: agent
output is parsed into `serde_json::Value`. Its effect is a harness abort, and
`SECURITY.md` lists denial of service as a non-guarantee. The Don can overrule
this routing at approval.

**Approach:** all lockfile-only, with no manifest change.

1. `cargo update -p serde_json --precise 1.0.157`.
2. `cargo update -p quinn-udp --precise 0.5.16`.
3. `cargo update -p url --precise 2.5.9`. A plain `-p url` update does not
   move it, because 2.5.9 needs `form_urlencoded` 1.2.3.

Dry runs on 2026-12-16 showed this movement:

| Package | From | To | Note |
|---|---|---|---|
| `serde_json` | 1.0.154 | 1.0.157 | |
| `quinn-udp` | 0.5.15 | 0.5.16 | |
| `url` | 2.5.8 | 2.5.9 | |
| `form_urlencoded` | 1.2.2 | 1.2.3 | required by `url` 2.5.9 |

## Boundaries & Constraints

**Always:**
- Change only `Cargo.lock`, apart from this spec, its index record and its
  decision record.
- Keep Rust 1.92 and every manifest unchanged.
- Keep the authoritative-source identities in
  `_bmad-output/project-context.md` byte-identical.
- Run the full CI proof list locally before any push.

**Ask First:**
- Any update that needs a `Cargo.toml` change.
- Any package movement beyond the table above.
- Any semver-incompatible release.
- Any further vulnerability, or any new license or source that `cargo deny`
  rejects.
- Any change to audit or deny configuration, or to ignore lists.

**Never:**
- Silence an advisory with an ignore entry.
- Modify protected studies.
- Weaken CI.
- Merge this pull request as the agent. The Don merges it.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| The listed set resolves | Existing manifests | Only the four packages' entries change; `cargo audit` reports no vulnerability | N/A |
| Re-resolution re-points `windows-sys` or similar edges | Versions already locked | Keep the baseline edge unless an updated package's own manifest requires the new one | Prove consistency with `cargo metadata --locked` |
| Any other package moves | Unlisted movement | None accepted | Stop and ask |
| A further vulnerability appears before merge | New advisory | No ignore entry | Stop and ask |
| Allowed warnings | `tokio` RUSTSEC-2026-0386 (unsound); `chrono` RUSTSEC-2026-0543 and `pin-utils` RUSTSEC-2026-0441 (unmaintained); `pin-project-lite` 0.2.16 (yanked) | Unchanged and out of scope; recorded | N/A |

</frozen-after-approval>

## Code Map

- `Cargo.lock` -- the only product file that changes.
- `Cargo.toml:24` (`serde_json = "1"`) and `Cargo.toml:45` (`reqwest` 0.12,
  the only route to `url` and `quinn`) -- read-only.
- `crates/forgetest-agents/src/lib.rs:1335` -- parses each agent output line
  into `serde_json::Value`. Review showed this is not a reachable site for
  RUSTSEC-2026-0650; see the Spec Change Log.
- `crates/forgetest-runner/src/clippy.rs:49`, `compiler.rs:57` -- parse Cargo
  JSON diagnostics into `Value`. Cargo and rustc emit the keys; agent text
  appears only inside string values.
- No workspace source uses `RawValue`, a `bool`-keyed map or `Url::origin`.
  `quinn-udp` is locked but absent from the resolved graph:
  `cargo tree --locked -i quinn-udp --all-features --target all` prints
  nothing.
- `spec-rustls-webpki-rustsec-2026-0382.md` -- precedent for the proof list
  and the `windows-sys` edge rule.
- `.github/workflows/ci.yml` -- source of the proof list. Read-only.

## Tasks & Acceptance

**Execution:**
- [x] `Cargo.lock` -- run the three `cargo update --precise` commands from the
  Approach -- remediates the five advisories.
- [x] `Cargo.lock` -- compare the package list before and after, and restore
  any re-pointed edge under the matrix rule -- proves nothing outside the
  table moved.
- [x] Workspace -- run the full local CI proof list: fmt, clippy, rustdoc,
  release portability, Pages, `test-verify-bmad.sh`, `verify-bmad.sh`, the
  publish test, package dry run, `cargo audit`, `cargo deny`, `cargo test`,
  calibration, sample reports and both demos -- catches regressions before
  push. One command needed a clean checkout to pass; see the verification
  record.
- [x] This spec -- add a verification record: commands, exit status,
  toolchain, `cargo audit` before and after, the movement list and the final
  `Cargo.lock` SHA-256 -- makes the change reproducible.

**Acceptance Criteria:**
- Given the updated lockfile, when `cargo audit` runs, then it reports no
  vulnerability and only the allowed warnings in the matrix.
- Given the branch, when each proof-list command runs locally, then each
  exits 0.
- Given the pull request, when CI runs, then all seven required jobs pass.
- Given `git diff a8822fe`, when inspected, then it touches `Cargo.lock` and
  governance files only, and the protected-study tree identities are
  unchanged.

## Spec Change Log

- **2026-12-17, review finding: the routing rationale overstates exposure.**
  - Trigger: the verification-gap review layer, confirmed by the orchestrating
    session.
  - Finding: the path behind RUSTSEC-2026-0650 is compiled only with
    `serde_json`'s `raw_value` feature (`src/value/de.rs`,
    `#[cfg(feature = "raw_value")]`).
    `cargo tree --locked --workspace --all-features -e features -i serde_json --target all`
    shows only `default` and `std`. A probe with the advisory's payload parsed
    as a plain object on 1.0.154 and on 1.0.157.
  - `url` has two dependents in the lockfile, `reqwest` 0.12.28 and `wiremock`
    0.6.5. A source search on 2026-12-17 found no call to `Url::origin` or
    `quirks::origin` in either.
  - So none of the five advisories is reachable in the compiled workspace. The
    frozen Routing paragraph says one is.
  - Amended: the Code Map and the verification record. The frozen paragraph is
    left as the Don approved it, because only the Don can change it.
  - Effect on the change: none. R4 routing holds with more margin, not less.
  - KEEP: lockfile-only; no ignore entries.
- **2026-12-17, Don instruction: the agent merges this pull request.**
  - Trigger: the Don answered "yes, merge prs yourself via gh"
    (`docs/governance/decisions/2026-12-17-don-merge-instruction.md`).
  - It overrides the Never item "Merge this pull request as the agent. The Don
    merges it." The frozen text is left as approved.
  - Amended: the merge path in the verification record.

## Verification

**Commands** (reproducible from the baseline `a8822fe`):
- The three `cargo update --precise` commands -- expected: only the four
  listed packages move.
- `cargo audit` -- expected: no vulnerabilities.
- `cargo metadata --locked --format-version 1` -- expected: exit 0, lockfile
  bytes unchanged.
- `cargo deny check licenses sources` -- expected: both ok.
- `cargo test --workspace --all-targets --locked` -- expected: pass.
- `bash scripts/verify-bmad.sh` -- expected: pass.

### Verification record, 2026-12-16 to 2026-12-17

Times are UTC, which is also local time (Europe/London in winter):
- approval: 2026-12-16T23:52:14Z;
- `Cargo.lock` last written: 2026-12-16T23:54:26Z;
- proof list: 2026-12-16T23:55:04Z to 2026-12-17T00:16:32Z;
- review fixes to this record: 2026-12-17.

**Toolchain:**
- `rustc 1.92.0 (ded5c06cf 2025-12-08)` and `cargo 1.92.0 (344c4567c
  2025-10-21)` from `rust-toolchain.toml`, host `x86_64-apple-darwin`.
- The tools match the CI pins: `cargo-audit 0.22.2`, `cargo-deny 0.18.5`,
  `mdbook v0.4.52`.
- The BMAD verifier ran on Python 3.10.0. CI pins Python 3.14.8 for that job.
- The RustSec advisory database was at commit `34c4348eb368`, with 1654
  advisories.

**Lockfile:**
- The three `cargo update --precise` commands from the Approach each exited 0.
  Together they moved exactly the four packages in the Approach table.
- Re-resolution also re-pointed one edge: the `windows-sys` dependency of
  `quinn-udp` went from 0.52.0 to 0.61.2. Both versions were already locked.
- The manifest of `quinn-udp` 0.5.16 declares
  `windows-sys = ">=0.52, <=0.61"`, the same range as 0.5.15, so it does not
  require the new edge. Under the matrix rule the edge was restored to the
  baseline 0.52.0 by editing that one line. The committed lockfile is
  therefore Cargo output plus that edit. Cargo's unedited output hashed to
  `be135c124db3dd59d21c4c40e14cf979c9159f4ef5df5ceb0c6a35126d7e1dd9`.
- The edit is reproducible as a command, checked in a clean clone on
  2026-12-17. From the baseline lockfile, the three commands plus
  `cargo update -p form_urlencoded --precise 1.2.3` (which pins the fourth
  package for a later reproduction) give `be135c12…`. This command then gives
  the committed bytes exactly:
  `perl -0pi -e 's/(name = "quinn-udp"\nversion = "0\.5\.16"\n.*?"windows-sys )0\.61\.2(")/${1}0.52.0$2/s' Cargo.lock`
- A later `cargo update` or Dependabot run is likely to re-point the edge
  again. That is harmless, since both versions are in range.
- `git diff a8822fe -- Cargo.lock | grep -c windows-sys` prints 0.
- `cargo metadata --locked --format-version 1` exited 0 and left the lockfile
  bytes unchanged.
- The final `Cargo.lock` SHA-256 is
  `51670690ec90aae7746411f844a1b40d1078c4e7396a9dd93c42ef281ec6aaf2`. It was
  the same after the whole proof list had run.

**Package movement against the baseline `a8822fe`, 311 to 311 packages:**

| Package | Before | After |
|---|---|---|
| `serde_json` | 1.0.154 | 1.0.157 |
| `quinn-udp` | 0.5.15 | 0.5.16 |
| `url` | 2.5.8 | 2.5.9 |
| `form_urlencoded` | 1.2.2 | 1.2.3 |

No package was added or removed. The lockfile diff is eight changed lines: the
version and checksum of each of the four packages. No package's dependency
list changed.

**`cargo audit`:**
- Before, on the baseline `a8822fe` lockfile: exit 1, with five
  vulnerabilities and four allowed warnings. The vulnerabilities were
  RUSTSEC-2026-0650, RUSTSEC-2026-0649 and RUSTSEC-2026-0659 in `serde_json`
  1.0.154, RUSTSEC-2026-0592 in `url` 2.5.8 and RUSTSEC-2026-0538 in
  `quinn-udp` 0.5.15.
- After: exit 0 over 311 crates, with no vulnerability. The four allowed
  warnings are unchanged and are exactly those in the matrix:
  - `tokio` 1.49.0 RUSTSEC-2026-0386 (unsound);
  - `chrono` 0.4.43 RUSTSEC-2026-0543 (unmaintained);
  - `pin-utils` 0.1.0 RUSTSEC-2026-0441 (unmaintained);
  - `pin-project-lite` 0.2.16 (yanked).

**The five advisories** (RustSec pages read 2026-12-17):

| Advisory | Package | Class | Trigger | Reachable in this workspace |
|---|---|---|---|---|
| RUSTSEC-2026-0650 | `serde_json` | Denial of service | A crafted key makes `Value` parsing re-parse a nested string outside the depth limit | No: the path needs the `raw_value` feature, which is off |
| RUSTSEC-2026-0649 | `serde_json` | Validation bypass | Deserializing `RawValue` from a `Map` | No: no `RawValue` use, and the feature is off |
| RUSTSEC-2026-0659 | `serde_json` | Undefined behaviour | JSON text deserialized into a map with `bool` keys | No: no such map in workspace source |
| RUSTSEC-2026-0592 (GHSA-hrj5-67jp-wqp9) | `url` | Denial of service | `Url::origin()` on deeply nested `blob:` URLs | No: neither dependent of `url` (`reqwest` 0.12.28, `wiremock` 0.6.5) calls it, and no workspace source does |
| RUSTSEC-2026-0538 (GHSA-6pp4-4cxf-xf88) | `quinn-udp` | Denial of service | An oversized datagram on Apple and some BSD targets | No: not compiled |

**Upstream changes in the four bumps** (release notes read 2026-12-17):
- `serde_json` 1.0.155 preserves arbitrary precision from `Value` and buffers
  small writes in `Display for Value`. 1.0.156 fixes the `bool`-key error
  message. 1.0.157 fixes the two `RawValue` advisories. The notes name no
  change to the parsing of valid input.
- The buffered `Display for Value` is the one change workspace code reaches,
  at `event_message` (`crates/forgetest-agents/src/lib.rs:1389`). No existing
  test asserts that text. A review probe formatted a 416-byte message with
  non-ASCII and escaped characters; the output was byte-identical on 1.0.154
  and 1.0.157.
- `url` 2.5.9 also changes results: `Url::origin()` now returns an opaque
  origin for a nested `blob:` URL whose inner scheme is not `http`, `https`
  or `file`. No release note was found for `form_urlencoded` 1.2.3.
- `quinn-udp` 0.5.16 only fixes its advisory.

**Proof list:** every command below exited 0, except
`scripts/test-verify-bmad.sh` in the working checkout. See the note after the
table. The proof list is the one the task enumerates; the CI-only jobs are
listed further down.

| Command | Result |
|---|---|
| `cargo fmt --all -- --check` | pass |
| `cargo clippy --workspace --all-targets --locked -- -D warnings` | pass, no warnings |
| `RUSTDOCFLAGS="-D warnings" cargo doc --workspace --no-deps --locked` | pass |
| `bash scripts/check-release-portability.sh` | pass |
| `bash scripts/test-build-pages.sh` | Pages artifact contract verified |
| `bash scripts/build-pages.sh` | pass |
| `bash scripts/test-verify-bmad.sh` | exit 1 in the working checkout; exit 0 in a clean clone, fixture matrix passed |
| `BMAD_RENDERED_OUTPUT=target/pages bash scripts/verify-bmad.sh` | pass |
| `bash scripts/test-publish-crates.sh` | pass, against stubbed `cargo` and `curl` |
| `cargo package --workspace --allow-dirty --no-verify --locked` | pass |
| `cargo audit` | no vulnerabilities |
| `cargo deny check licenses sources` | `licenses ok, sources ok` |
| `cargo test --workspace --all-targets --locked` | 275 passed, 0 failed, 0 ignored |
| `forgetest validate --suite eval-suites/rust-agent-v1/suite.toml --calibrate` | 12 of 12 tasks calibrated |
| `bash scripts/verify-sample-reports.sh` | contract verified |
| `forgetest demo --runner local --format all` | pass |
| `forgetest demo --mode repository --runner local --format all` | pass |
| `cargo install --path crates/forgetest-cli --locked`, then `--version` and `validate` | pass |

Both demos and the install wrote to a temporary directory outside the
repository rather than `./proof`, so the working tree stayed clean. The test
run compiled `serde_json` 1.0.157, `url` 2.5.9 and `form_urlencoded` 1.2.3.

**`test-verify-bmad.sh` in the working checkout:**
- It failed at its first isolation check with "fixture project context is
  visible to default recursive discovery". That check runs
  `find "$ROOT" -type f -name project-context.md` and expects one file.
- Every agent worktree under `.claude/worktrees/` holds a copy of
  `_bmad-output/project-context.md`. There were three when the implementer
  ran the script and four by the end of review (`claude/draft-s3`, `-s3a`,
  `-s4` and `-s5`). The failure comes from the local checkout layout, not
  from this change, and it recurs locally on any branch while a worktree sits
  under the repository root.
- The worktrees belong to other work and were left alone. Instead, the script
  ran in a clean clone of this repository at `a8822fe`, outside the checkout,
  with the four changed files of this branch copied in (`Cargo.lock`,
  `_bmad-output/index.yaml`, this spec and the decision record). There it
  exited 0 with 211 passing cases and "fixture matrix passed: all". CI checks
  out a clean tree in the same way.
- After this record was added, the script and `verify-bmad.sh` were run again
  in the same clean clone with the final files; both passed.
- The orchestrating session repeated the clean-clone run independently on
  2026-12-17; both scripts passed. The pull request reports one more run on a
  fresh clone of the committed branch tip.

**Minimum Rust versions** of the new versions, all at or below the
workspace's 1.92:

| Crate | `rust-version` |
|---|---|
| `serde_json` 1.0.157 | 1.71 |
| `url` 2.5.9 | 1.63 |
| `form_urlencoded` 1.2.3 | 1.51 |
| `quinn-udp` 0.5.16 | 1.85 |

**Further checks:**
- `cargo tree --locked -i quinn-udp --all-features --target all` prints
  "nothing to print", so `quinn-udp` 0.5.16 is locked but is not compiled into
  any workspace target. Its update is confirmed by the lockfile and by
  `cargo audit` only.
- `cargo deny` scope: CI runs `cargo deny check licenses sources` only.
  Advisories are covered by `cargo audit`.
- Protected studies and source identities: `verify-bmad.sh` checks both the
  protected-study tree identities and the authoritative-source identities in
  `_bmad-output/project-context.md`. It passed.

**Not run locally; left to pull-request CI:**
- the ARM64 `cross` release build;
- the Docker proof job: the image build, the gated Docker tests and the Docker
  demos;
- the Linux and Windows test matrix. There was no local Linux cross-check this
  time. None of the three compiled packages has a dependency that differs
  between Linux, macOS and Windows.

**Standing gaps, queued as deferred work:**
- No test asserts `AgentEvent.message` for a non-string message longer than
  128 bytes, the path the `Display` rewrite touches.
- The four allowed warnings have no recorded owner or revisit date.
- Worktrees under the repository root break `test-verify-bmad.sh` locally.
- The v0.1.0 release binaries were built from an older lockfile. Whether a
  changelog note or a patch release is warranted is undecided.
- `deferred-work.md` is outside this spec's allowed files, so these entries
  are added in the governance pull request that follows PR #54.

**Scope:**
- Once committed, `git diff --name-only a8822fe` lists four paths:
  `Cargo.lock`, `_bmad-output/index.yaml`, this spec and the 2026-12-16
  decision record.
- No manifest, `rust-toolchain.toml`, `deny.toml`, `.github/` or `studies/`
  path changed. No ignore entry was added.

**Merge path:**
- The pull request targets `master`; CI runs only for that base.
- The branch is stacked on PR #56, so merging it also lands that pull
  request's three commits (`ce731fa`, `ae83c55`, `a8822fe`). A merge commit
  keeps them separately revertable, and GitHub then closes #56 as merged.
- PR #56 must not be merged on its own: its 2026-11-04 checks are still
  green, but its lockfile now fails `cargo audit`.
- The agent merges this pull request, on the Don's instruction of
  2026-12-17.

**Open at the time of writing:**
- The third acceptance criterion: the seven CI jobs on the pull request.
- CI runs plain `cargo audit`, which exits 0 on warnings. The warning IDs
  were compared with the matrix before the push and must be compared again
  before the merge.

## Suggested Review Order

**The lockfile change**

- The fix that matters most: three `serde_json` advisories closed by one patch bump.
  [`Cargo.lock:1846`](../../Cargo.lock#L1846)

- `url` needed `--precise`, because 2.5.9 pulls `form_urlencoded` 1.2.3.
  [`Cargo.lock:2342`](../../Cargo.lock#L2342)

- The one transitive move; nothing else in the lockfile changed.
  [`Cargo.lock:696`](../../Cargo.lock#L696)

- Locked but never compiled; its `windows-sys` edge was restored to baseline.
  [`Cargo.lock:1517`](../../Cargo.lock#L1517)

**What review corrected**

- The approved routing rationale overstated exposure; read this before the frozen text.
  [`spec-serde-json-rustsec-2026-0650.md:137`](spec-serde-json-rustsec-2026-0650.md#L137)

- Each advisory with its trigger and why it is not reachable here.
  [`spec-serde-json-rustsec-2026-0650.md:245`](spec-serde-json-rustsec-2026-0650.md#L245)

- How this lands: on top of PR #56, merged by the agent on the Don's instruction.
  [`spec-serde-json-rustsec-2026-0650.md:368`](spec-serde-json-rustsec-2026-0650.md#L368)

**Governance this merge ratifies**

- Agent merge rights and their conditions; the widest decision here.
  [`2026-12-16-don-decisions-multi-agent.md:37`](../../docs/governance/decisions/2026-12-16-don-decisions-multi-agent.md#L37)

- Which pull requests stay with the Don, and the limit of that convention.
  [`2026-12-16-don-decisions-multi-agent.md:70`](../../docs/governance/decisions/2026-12-16-don-decisions-multi-agent.md#L70)

- The S2 key: accepted as unconfirmed, replacing the 2026-11-04 follow-up.
  [`2026-12-16-don-decisions-multi-agent.md:117`](../../docs/governance/decisions/2026-12-16-don-decisions-multi-agent.md#L117)

- The approval itself, with a hash that Git can reproduce.
  [`2026-12-16-don-decisions-multi-agent.md:139`](../../docs/governance/decisions/2026-12-16-don-decisions-multi-agent.md#L139)

- The index record that cites it.
  [`index.yaml:245`](../index.yaml#L245)
