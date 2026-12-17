---
title: 'Agent CLI re-pin with a keyless re-capture'
type: 'chore'
created: '2026-12-17'
status: 'draft'
review_loop_iteration: 0
context:
  - '{project-root}/docker/agents/README.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** The agent image recipes pin Codex CLI 0.163.0 and Claude Code
2.1.302 (2026-10-18). S3 and pilot-r2 would be built and frozen on
two-month-old CLIs (Don decision 2026-11-04, item 6).

**Approach:**
- Re-pin both recipes to each vendor's latest release when the implementer
  resolves it (2026-12-17: Codex CLI 0.178.0, Claude Code 2.1.351).
- Prove the new images with the gated image test and a no-cost keyless
  re-capture, compared with S2.
- Commit redacted "after" streams beside the S2 fixtures, with their own
  provenance note.
- Record the freeze rule: the pins freeze when the pilot-r2 smoke trial
  passes, through 2027-01-31.

## Boundaries & Constraints

**Always:**
- Verify each download against a vendor-published SHA-256 before install;
  record its URL and date beside the pin.
- Capture with no API key set, on Docker networks with no route out.
- Keep tracked S2 files byte-identical: `results/spike-2026-10/` and
  `fixtures/openrouter/`.

**Ask First:**
- A vendor publishes no SHA-256. Do not self-compute one or fall back to an
  older release.
- A recipe or test needs more than new pin values and comments.
- A must-hold row fails, or the S2 scripts cannot run or redact the new CLIs
  unmodified.
- Any edit to `.github/workflows/ci.yml` or another authoritative source.

**Never:**
- Change profiles, flags, Docker arguments or usage parsing (S3, S4), the
  base image digest, or `studies/`.
- Make a paid call, or run `run-spike.sh fixtures` (it overwrites the S2
  fixtures).
- Edit `CHANGELOG.md` or `deferred-work.md`. Return entry text to the
  orchestrator, with one deferred entry per flagged difference.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|---|---|---|---|
| Resolve Codex | `github.com/openai/codex/releases/latest` (no pre-release) | Version; the `codex-package-x86_64-unknown-linux-musl.tar.gz` line of `codex-package_SHA256SUMS` | Missing: Ask First |
| Resolve Claude Code | `downloads.claude.ai/claude-code-releases/latest` (not `stable`) | Version; `platforms."linux-x64".checksum` in `VERSION/manifest.json` | Missing: Ask First |
| Capture, must hold | `run-spike.sh capture git sandbox`, new images, no key | `codex-spike` and `claude-api-key-helper` each send the path, credential header names and `medium` effort of `FINDINGS.md` Rows 2, 3, 5; no web tool offered; `git-no-git-skip-check` is `sent` | Miss: Ask First, commit nothing |
| Capture, recorded | Every other variant and probe | Before/after table; differences flagged for S3 | N/A |

</frozen-after-approval>

## Code Map

- `results/spike-2026-10/run-spike.sh` -- `:54-55` `SPIKE_*_IMAGE` take the
  built `@sha256` references; `:356-587` keyless scenarios on an `--internal`
  network. Output: gitignored `raw/`, with `plan_id=spec-live-spike`
  hard-coded.
- `results/spike-2026-10/spike_tools.py:692-735` -- `redact SRC DST`
  (`SPIKE_ALLOW_NO_KEY_CHECK=1`, empty stdin), `check-fixture`.
- `results/spike-2026-10/FINDINGS.md` -- "before": Rows 2, 3, 5, 6, 7 and
  "Other findings".
- `crates/forgetest-agents/tests/fixtures/openrouter/README.md` -- provenance
  format. Its error-result stream is the only keyless S2 stream
  (`capture/claude-spike.stdout`).

## Tasks & Acceptance

**Execution:**
- [ ] `docker/agents/codex.Dockerfile:11-22`,
  `docker/agents/claude.Dockerfile:11-19` -- set the pin `ARG`s, URLs and
  date; `CODEX_SHA256` is `bin/codex` in the verified package -- new pins.
- [ ] `crates/forgetest-agents/tests/agent_images.rs:25-32` -- update the five
  constants only (version lines, hashes, `/opt/codex-VERSION`) -- test the
  new pins.
- [ ] `docker/agents/README.md:54-85,110-120` -- update the table, checksum
  sources and dates; add the freeze rule, citing the 2026-11-04 Don decision
  -- pins and status.
- [ ] `crates/forgetest-agents/tests/fixtures/keyless-repin/` -- "after" data:
  - redacted `claude-spike` and `codex-spike` stdout as
    `claude-error-result.jsonl` and `codex-error.jsonl` (omit and note a
    stream without JSON events);
  - `README.md` in the S2 README's format, plus: image digests and script
    hashes; classification proposed as `repository-visible`, for human
    review; this spec as the plan; the before/after table.

**Acceptance Criteria:**
- Given the change, when the old versions and hashes are searched for in
  `docker/` and `agent_images.rs`, then nothing matches.
- Given the new README, when read, then every must-hold row shows its S2 and
  new values, and the image digests match the build output.

## Spec Change Log

## Verification

**Commands:**
- `bash scripts/build-agent-images.sh`, then the gated test command in
  `docker/agents/README.md` -- expected: three `@sha256` lines; pass.
- `env -u FORGETEST_SPIKE_KEY SPIKE_CODEX_IMAGE=<ref> SPIKE_CLAUDE_IMAGE=<ref> bash results/spike-2026-10/run-spike.sh capture git sandbox`
  -- expected: three `recorded` outcomes.
- `spike_tools.py check-fixture` on the new `.jsonl` files -- expected: `ok`.
- `git diff --stat <baseline>` -- expected: only the four files and the new
  directory.
- CI's `cargo` checks, `scripts/test-build-agent-images.sh` and
  `scripts/verify-bmad.sh` -- expected: pass.
