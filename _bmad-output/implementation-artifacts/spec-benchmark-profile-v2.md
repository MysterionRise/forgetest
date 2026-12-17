---
title: 'Benchmark profile v2: Claude Code and Codex through OpenRouter in the agent container'
type: 'feature'
created: '2026-12-16'
status: 'draft'
review_loop_iteration: 0
context:
  - '{project-root}/results/spike-2026-10/FINDINGS.md'
  - '{project-root}/docs/governance/decisions/2026-10-26-don-d5-codex-sandbox-and-key.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** With the pinned CLIs, both built-in profiles fail before any API
call: Claude Code needs `--verbose` for stream-JSON output, and Codex refuses a
workspace without `.git`. Neither can reach OpenRouter, the only approved paid
endpoint, so pilot-r2 Stage A cannot run.

**Approach:**
- Add a benchmark-only profile per agent that applies the S2 findings:
  OpenRouter endpoint and auth, web tools off, an explicit effort, bounded
  Codex retries, and Codex `danger-full-access` inside the hardened container
  (Don decision 2026-10-26).
- Split the profile environment into fixed, digested values and forwarded
  secret names.
- Record the lock's `cli_version` from stdout only.
- Make the benchmark preflight reject a cost cap for any agent whose model has
  no pricing entry.
- Leave the development (host) profiles unchanged.
- The new profile digest invalidates every existing benchmark lock. Locks must
  be re-created.

## Boundaries & Constraints

**Always:**
- Only `agents lock`, `agents doctor --benchmark-lock` and
  `run --profile benchmark` use the benchmark profile. `danger-full-access`
  never reaches a host run.
- The key is forwarded by name only (`OPENROUTER_API_KEY`). Its value never
  appears in arguments, digests, logs or Git.
- The configuration digest covers arguments, fixed environment values,
  forwarded names and the image.
- Lock schema version 1 and its fields, the container's hardening flags, its
  network mode and `HOME=/tmp/home` do not change.
- `agents lock` and `agents doctor` stay credential-free.
- New `forgetest-agents` tests go in `tests/profiles_v2.rs`. Existing test
  files change only where this change breaks them or leaves them stale.
- Nothing makes a paid call.

**Ask First:**
- Any edit to `SECURITY.md`, `ARCHITECTURE.md`, `Cargo.toml` or
  `.github/workflows/ci.yml`. None is planned; each forces a human-owned
  `project-context.md` identity refresh.
- A CLI at the current pins rejects or ignores a Design Notes flag, or Codex
  does not exit by itself when the endpoint is unreachable.
- Any change to container flags, mounts, `HOME` or `CODEX_HOME`, or to
  instruction-file or plugin loading.
- A new lock, policy or report field; another credential variable or auth path.

**Never:**
- Lock schema v2, report schema changes or the S7 egress seal.
- Usage or cost parsing (`observe_usage`, `claude_result_usage`,
  `codex_turn_usage`, `generic_usage`, `priced_usage`): that is S4.
- CLI pins or image recipes: that is S3a (`spec-agent-cli-repin`).
- Edits to `CHANGELOG.md` or `deferred-work.md`. Their entry text goes back
  to the orchestrator.
- `--max-budget-usd`, `OPENAI_BASE_URL`, relaxed seccomp or capabilities, new
  dependencies, or anything under `studies/`.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Claude profile | `claude`, an OpenRouter slug, an effort | `--bare`, `--verbose`, stream-JSON; `WebSearch` and `WebFetch` disallowed; effort passed; an `apiKeyHelper` reads `OPENROUTER_API_KEY`; fixed `ANTHROPIC_BASE_URL=https://openrouter.ai/api` | N/A |
| Codex profile | `codex`, an OpenRouter slug, an effort | `--skip-git-repo-check`; `--sandbox danger-full-access`; provider override to `https://openrouter.ai/api/v1` (Responses API, key from `OPENROUTER_API_KEY`, 2 request and 2 stream retries); effort passed; web search disabled | N/A |
| Environment | Either benchmark profile in its container | Only `OPENROUTER_API_KEY` is forwarded, as `--env NAME`; fixed values are `--env NAME=VALUE` | N/A |
| No effort | `agents lock` without `--effort` for an agent, or a lock without `effort` | Rejected, naming the agent | Non-zero exit; no lock written, no trial started |
| Unpriced cost cap | `agents lock` or `run --profile benchmark` with a per-trial or run cost cap, and an agent (Claude included) whose model has no pricing entry | Rejected, naming the agent and model | Non-zero exit before any container starts |
| Old lock | A lock created before this change | `run` and `agents doctor --benchmark-lock` reject it as profile drift and say to re-create it | Non-zero exit before any trial |
| Key missing | `run --profile benchmark` with `OPENROUTER_API_KEY` unset or empty | Stops before the first trial, naming the variable | Non-zero exit; no value printed |
| Preflight stderr | Version on stdout; Docker or CLI warnings on stderr | `cli_version` is stdout only, so it is the same under arm64 emulation and on amd64 | No version on stdout fails the preflight |
| Development profile | `run --profile development`, `agents doctor --agents` | Arguments, credential names, cap checks and identity unchanged | N/A |

</frozen-after-approval>

## Code Map

Line numbers are at commit `21c76b0`. S3a and S4 merge first, so locate by
symbol.

- `crates/forgetest-agents/src/lib.rs`
  - 77-85 `verify_profile`; 286-362 `CommandProfile` and the development
    profiles; 365-395 `builtin_profile` (effort validation to reuse); 398-418
    `profile_configuration_digest` (tag `forgetest-agent-profile-v1`).
  - 256-283 `ensure_caps_enforceable`: accepts a Claude cost cap on vendor
    cost alone. `tests/adapters.rs:896-946` pins that for development and
    must keep passing.
  - 596-641 `docker_arguments` (`--env NAME` at 628-631); 878-896
    `ProcessAgent` environment.
  - 679-733 `doctor_container`: 726-732 joins every event, including the
    stderr `Warning` event appended at 987-1000.
  - 1394-1540 usage parsing: S4 changes it; do not touch.
- `crates/forgetest-cli/src/commands/agents.rs`: 52, 137-144 and 171 build
  profiles for locks; 154 calls the cap preflight; 39 (`doctor`) stays on the
  development profile.
- `crates/forgetest-cli/src/commands/repository_run.rs`: 138-172
  `preflight_cap_enforceability` (also called at 297); 318-337 lock
  preflights; 408-424 `preflight_locked_agents`; 465-496 the benchmark branch
  of `build_agents` (497-526 is development, unchanged).
- `crates/forgetest-cli/src/main.rs:251-253`: `--effort` help text.
- Tests that break: `crates/forgetest-cli/tests/cli_tests.rs` 362-383,
  1588-1606 and 1685-1735 (no effort, no key, development digest);
  `CommandProfile` literals at `tests/adapters.rs:231` and
  `tests/agent_images.rs:87`.
- `crates/forgetest-agents/tests/agent_images.rs:35-48`: the gate to copy.

## Tasks & Acceptance

**Execution:**
- [ ] `crates/forgetest-agents/src/lib.rs` -- the product change:
  - add a fixed-environment field to `CommandProfile`, set by `ProcessAgent`
    and passed as `--env NAME=VALUE` in `docker_arguments`;
  - add `benchmark_profile(name, model, effort)`, which returns the Design
    Notes vectors and fails without an effort;
  - tag the digest `forgetest-agent-profile-v2` and include the new field;
  - add a re-create hint to the `verify_profile` error, keeping "profile
    differs";
  - build the preflight report from stdout events only.
- [ ] `crates/forgetest-cli/src/commands/agents.rs`, `repository_run.rs` and
  `crates/forgetest-cli/src/main.rs` -- the command wiring:
  - use `benchmark_profile` for locks and benchmark runs, and require an
    effort per locked agent;
  - in the benchmark profile, reject a cost cap for any agent whose model has
    no pricing entry, whatever its stream reports;
  - check the forwarded variables before the first benchmark trial.
- [ ] `crates/forgetest-agents/tests/profiles_v2.rs` -- new tests:
  - unit tests for the matrix rows that need neither Docker nor the CLI:
    exact golden vectors; a digest that changes with an argument, a fixed
    value, a forwarded name or the image; no Docker argument holding a
    sentinel key value;
  - a keyless test gated on `FORGETEST_AGENT_IMAGE_TEST=1`: each benchmark
    profile through `DockerProcessAgent` with `network: "none"`, a dummy key
    and a workspace without `.git`.
- [ ] `crates/forgetest-cli/tests/cli_tests.rs` and
  `crates/forgetest-agents/tests/{adapters,agent_images}.rs` -- minimal
  repairs; add CLI tests for the "No effort", "Unpriced cost cap" and "Key
  missing" rows; make `assert_preflight` compare the whole version.
- [ ] `docker/agents/README.md`, `README.md` and `docs/src/advanced.md` --
  document OpenRouter slugs, `OPENROUTER_API_KEY`, the required effort, the
  pricing entry a cost cap needs, re-created locks and stdout-only
  `cli_version`. In `docker/agents/README.md`, also disclose that:
  - the container is Codex's only sandbox, and `danger-full-access` is
    unverified on native amd64;
  - either agent can read the key and reach the network until the S7 seal;
  - Claude's `agents-md` plugin stays loaded while Codex ignores rules;
  - Codex cannot create its helper aliases under `/tmp`.
- [ ] `CHANGELOG.md` and
  `_bmad-output/implementation-artifacts/deferred-work.md` -- return entry
  text to the orchestrator, without editing either file:
  - the Unreleased changelog entry;
  - the four deferred entries resolved here (web tools, `cli_version`,
    `CODEX_HOME`, S2 findings) and two new ones: `ARCHITECTURE.md` "Agent
    Execution" still says benchmark mode wraps "the same profile"; the
    development profiles still fail with the pinned CLIs.

**Acceptance Criteria:**
- Given built images and no API key in the environment, when `agents lock`
  runs with an effort per agent and `agents doctor --benchmark-lock` then
  runs, then both succeed and each `cli_version` is one line.
- Given images built from the current pins and a dummy key, when the gated
  test runs, then neither CLI reports a usage error, a `--verbose` error or a
  trusted-directory refusal; Claude's `system` init event lists neither
  `WebSearch` nor `WebFetch`; and Codex exits by itself within 120 seconds.
- Given a cost cap and a pricing table that lacks the Claude agent's model,
  when `agents lock` or `run --profile benchmark` starts, then it fails before
  any container starts; with the entry present, it proceeds.

## Design Notes

Golden vectors. They keep the argument order that ran live in S2.
`{workspace}` is rendered as today, and the prompt arrives on stdin.

```text
claude --print --bare --output-format stream-json --no-session-persistence
  --permission-mode bypassPermissions --model SLUG --verbose --effort EFFORT
  --disallowedTools WebSearch,WebFetch
  --settings {"apiKeyHelper":"printenv OPENROUTER_API_KEY"}
fixed: ANTHROPIC_BASE_URL=https://openrouter.ai/api
forwarded: OPENROUTER_API_KEY

codex exec --json --ephemeral --sandbox danger-full-access
  --ignore-user-config --ignore-rules --model SLUG
  -c model_provider=openrouter
  -c model_providers.openrouter={name="OpenRouter",base_url="https://openrouter.ai/api/v1",env_key="OPENROUTER_API_KEY",wire_api="responses",request_max_retries=2,stream_max_retries=2}
  -c model_reasoning_effort="EFFORT" -c web_search="disabled"
  --skip-git-repo-check -C {workspace} -
fixed: none
forwarded: OPENROUTER_API_KEY
```

- **Order.** S3a and S4 merge first, and S3 rebases onto both. S4 also edits
  `lib.rs` and `docs/src/advanced.md`; a re-pin also edits
  `docker/agents/README.md` and `tests/agent_images.rs`. The gated test checks
  every flag against the pins current when S3 is implemented.
- **Not run live.** `danger-full-access` and the retry bounds have never run
  against a model, and the gated test proves startup only. S5 owns the paid
  smoke trial. All S2 evidence comes from arm64 emulation, so Codex
  `danger-full-access` stays unverified on native amd64; S5 discloses that.
- **Cost caps.** Through OpenRouter, Claude Code cannot price the model, so
  its vendor cost cannot satisfy a cap. Without the new check, such a run
  stops at its first paid trial.
- **Development mode** runs the CLI on the host, where the Don's container
  rationale does not apply, so it keeps `workspace-write` and the vendor key
  names.
- **Codex home** stays at `$HOME/.codex` under `/tmp/home`, where the S2 turn
  completed. A home outside `/tmp` needs a new mount, which is Ask First.
- **Instruction files.** No verified switch disables Claude's `agents-md`
  plugin, and no workspace under `eval-suites/` has `AGENTS.md` or
  `CLAUDE.md`. The asymmetry is disclosed, not removed.
- **`ARCHITECTURE.md`** says benchmark mode wraps "the same profile". S3 does
  not edit it; a maintainer-merged pull request corrects the sentence later.
- **Left to other plans.** S2 adjustments 7, 9 and 14 are key and routing
  settings for S5 and S7. The roadmap's "session tag" is defined in no source
  and is not built here.

## Verification

**Commands:**
- `cargo fmt --all -- --check`,
  `cargo clippy --workspace --all-targets --locked -- -D warnings` and
  `cargo test --workspace --all-targets --locked` -- expected: pass with no
  key and no Docker.
- `OPENROUTER_API_KEY=keyless-dummy FORGETEST_AGENT_IMAGE_TEST=1 FORGETEST_CODEX_IMAGE=<ref> FORGETEST_CLAUDE_IMAGE=<ref> cargo test -p forgetest-agents --test profiles_v2 --test agent_images`
  -- expected: pass. A container without a network cannot send a request.
- `bash scripts/verify-bmad.sh` -- expected: pass.
