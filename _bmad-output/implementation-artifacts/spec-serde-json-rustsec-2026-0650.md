---
title: 'December 2026 RustSec remediation: serde_json, url and quinn-udp, lockfile-only'
type: 'chore'
created: '2026-12-16'
status: 'draft'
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
  into `serde_json::Value`; the reachable site for RUSTSEC-2026-0650.
- `crates/forgetest-runner/src/clippy.rs:49`, `compiler.rs:57` -- parse Cargo
  JSON diagnostics into `Value`.
- No workspace source uses `RawValue`, a `bool`-keyed map or `Url::origin`.
  `quinn-udp` is locked but absent from the resolved graph:
  `cargo tree --locked -i quinn-udp --all-features --target all` prints
  nothing.
- `spec-rustls-webpki-rustsec-2026-0382.md` -- precedent for the proof list
  and the `windows-sys` edge rule.
- `.github/workflows/ci.yml` -- source of the proof list. Read-only.

## Tasks & Acceptance

**Execution:**
- [ ] `Cargo.lock` -- run the three `cargo update --precise` commands from the
  Approach -- remediates the five advisories.
- [ ] `Cargo.lock` -- compare the package list before and after, and restore
  any re-pointed edge under the matrix rule -- proves nothing outside the
  table moved.
- [ ] Workspace -- run the full local CI proof list: fmt, clippy, rustdoc,
  release portability, Pages, `test-verify-bmad.sh`, `verify-bmad.sh`, the
  publish test, package dry run, `cargo audit`, `cargo deny`, `cargo test`,
  calibration, sample reports and both demos -- catches regressions before
  push.
- [ ] This spec -- add a verification record: commands, exit status,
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
