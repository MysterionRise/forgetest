---
title: 'Measurement follow-ups: OpenRouter usage and cost pinned by golden streams'
type: 'bugfix'
created: '2026-12-16'
status: 'draft'
review_loop_iteration: 0
context:
  - '{project-root}/crates/forgetest-agents/tests/fixtures/openrouter/README.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** Through OpenRouter, stream-derived cost is wrong for both pilot-r2
arms, and no test pins the usage mapping to a recorded stream:

- Claude Code cannot price OpenRouter slugs, but its `total_cost_usd` is
  recorded as `vendor` cost: about 37 times the billed amount on the canary.
- A Claude API-error `result` is recorded as zero tokens with a known cost of
  USD 0.00.
- Codex `cache_write_input_tokens` are priced as uncached input: 11 and 20
  percent under billing on the two Codex fixtures.
- The pricing table prices the requested model even when the stream names a
  different answering model.

These errors would swamp the per-arm comparison of billed and stream-priced
cost that pilot-r2 Stage A makes.

**Approach:**

- Correct Claude and Codex usage normalization inside `forgetest-agents`.
- Use Claude's vendor cost only when the stream shows that Claude Code could
  price the model; otherwise price the tokens from the pricing table.
- Record cost as `unavailable`, with a visible reason, whenever a stream
  cannot be priced exactly.
- Pin every rule with offline tests over the four committed golden streams.

**Acceptance and limits:** S4 is accepted when the three priceable fixtures
reproduce their billed amounts exactly. It does not show agreement on live
runs. No stream shows the usage of a timed-out trial, a long-prompt price
tier, a provider price variant or a regional surcharge. Those reach the
2 percent check only through S5's billed reading.

## Boundaries & Constraints

**Always:**
- Unknown is never recorded as zero, and a cost that cannot be exact is
  `unavailable`.
- Each new Claude fail-closed rule names its reason in one harness `warning`
  event and in the budget-unverifiable error text.
- A stream without the new signals (`modelUsage`, error markers,
  `cache_write_input_tokens`) normalizes exactly as it does today.
- Every existing test passes unmodified.
- No serialized shape changes: no new field or enum value; report schema 2,
  lock schema 1 and `PricingTable` stay as they are, so existing reports,
  locks and policy digests verify unchanged.
- Pricing matches exact model IDs only.
- Production code changes stay in usage normalization and its call site in
  `crates/forgetest-agents/src/lib.rs`.
- New tests live only in `crates/forgetest-agents/tests/usage_openrouter.rs`.
  They read the committed fixtures unmodified and never depend on byte layout.

**Ask First:**
- Adding a serialized field or enum value, or changing report schema v2's
  shape in any other way (older v2 readers cannot load unknown values).
- Editing `SECURITY.md`, `ARCHITECTURE.md`, `Cargo.toml` or
  `.github/workflows/ci.yml`.
- Changing an assertion in an existing test, including `tests/adapters.rs`.
- Editing or re-capturing a fixture (a re-capture is a new paid run under
  ruling R3).
- Quoting spike amounts or findings in `docs/src`, `README.md` or changelog
  text; the spike is fact-finding, not evidence.
- Adding a dependency, a public API, or an `include` or `exclude` in a crate
  manifest.
- A fixture or CLI fact that contradicts the Design Notes.

**Never:**
- Make a network call from a test, or fetch or ship prices.
- Estimate: no lower-bound cost, no summing of assistant events, no pricing of
  a cache tier or model that the table cannot express.
- Report schema v3, lock schema changes, or any command-profile,
  Docker-argument or CLI-flag work (`CommandProfile`, `builtin_profile`,
  `profile_configuration_digest`, `doctor*`; sibling spec S3).
- Change the generic or text parsers, the cap preflight, `forgetest-core`, or
  anything under `studies/` or `results/spike-2026-10/`.
- Edit `CHANGELOG.md` or
  `_bmad-output/implementation-artifacts/deferred-work.md`. The orchestrator
  owns both and applies the text the implementer returns.

## I/O & Edge-Case Matrix

Test pricing table: `anthropic/claude-haiku-5.5` and `openai/gpt-6-luna`, each
at input 0.10, cache read 0.01, cache write 0.125 and output 0.50 USD per
million tokens. Token lists read uncached input / cache read / cache write /
output. The three costs are the billed amounts, matched within 1e-12.

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Claude through OpenRouter | `claude-haiku-5.5-canary.jsonl`, model priced | Tokens 8 / 5,007 / 901 / 393, from the final `result` only. Vendor 0.0133984 is discarded because `modelUsage` reports `costBasis: "unknown"`. Cost USD 0.000359995, `pricing-table` | N/A |
| Claude, model not priced | Same stream, no entry for the model | Same tokens; cost `unavailable`, never 0.0133984 | Benchmark profile with a cost cap: `agent_error` "budget unverifiable" with the reason |
| Claude error result | `claude-haiku-5.5-error-result.jsonl` (`is_error: true`, `api_error_status: 400`) | No tokens recorded; `unavailable`; never `vendor` USD 0.00 | Same |
| Claude vendor cost trusted | `result` with `total_cost_usd` and no `modelUsage` entry reporting `costBasis: "unknown"` | Unchanged: `vendor` | N/A |
| Answering model differs | Canary with its `modelUsage` key renamed to another model | Tokens from `usage` kept; pricing table not applied; `unavailable`; the warning names both models | Same |
| Cost not exactly priceable | Canary with `ephemeral_1h_input_tokens` above 0, or with `modelUsage` token counts that differ from `usage` | Tokens from `usage` kept; `unavailable`, with the reason | Same |
| Codex cache writes | `codex-gpt-6-luna-canary.jsonl` | 21 / 69,173 / 13,639 / 1,281, where 21 = 82,833 − 69,173 − 13,639; reasoning 889 is informational. Cost USD 0.003039205, `pricing-table` | N/A |
| Codex short turn | `codex-gpt-6-luna-provider-ok.jsonl` | 3 / 0 / 10,165 / 5. Cost USD 0.001273425 | N/A |
| Codex malformed | Cache read plus cache write exceeds `input_tokens` | No usage; `unavailable` | Never a negative or wrapped count |
| Codex without cache writes | `turn.completed` lacking `cache_write_input_tokens` | Unchanged | N/A |

</frozen-after-approval>

## Code Map

- `crates/forgetest-agents/src/lib.rs` (the only production file changed):
  - `ObservedUsage` (1394-1399) and `observe_usage` (1403-1417): last `result`
    or last `turn.completed`.
  - `claude_result_usage` (1419-1446): reads `usage` and `total_cost_usd`
    unconditionally. It ignores `is_error`, `api_error_status` and
    `modelUsage`.
  - `codex_turn_usage` (1448-1470): subtracts only `cached_input_tokens` and
    never sets `cache_write_tokens`.
  - `priced_usage` (1515-1540): vendor first, then the requested model's entry.
  - `ProcessAgent::execute` (1009-1058): cap checks and the "budget
    unverifiable" message. `emit` (1173) is the event pattern.
  - `parse_events` (1319-1361) keeps `raw`, so `request_id` survives.
    `generic_usage` (1474-1512) and the preflight `ensure_caps_enforceable`
    (256-283) stay as they are.
- Read-only, in `crates/forgetest-core/src/`:
  - `agent.rs:105-173` and `pricing.rs:18-37,113-129`: usage and price types;
    one `cache_write_usd_per_mtok` per model.
  - `repository_report.rs:134-145,292-340,612-627`: a `pricing-table` cost
    needs an entry for `trial.agent.model`; pricing sits inline in the policy
    digest; `cost_unavailable_trials`.
  - `repository_engine.rs:216-240,376-430,824-909`: unstarted trials carry no
    cost source; no retry after unknown usage; the weakest cost source wins;
    the run breaker trips on any unknown cost.
- `crates/forgetest-agents/tests/adapters.rs:685-729`: the `run_stream` and
  `run_script` pattern to copy, not import.
- `results/spike-2026-10/FINDINGS.md`: Row 1 prices, Row 8 billed amounts,
  "Recommended S4 adjustments".
- `docs/src/advanced.md:133-168,223-258`: the sections to update.

## Tasks & Acceptance

**Execution:**
- [ ] `crates/forgetest-agents/src/lib.rs` -- Claude: apply the order of checks
  in Design Notes and carry each reason to a `warning` event and the
  budget-unverifiable text. Codex: subtract cache writes from input with
  checked arithmetic, record them as `cache_write_tokens`, and extend the
  malformed check -- makes both arms' stream-priced cost exact.
- [ ] `crates/forgetest-agents/tests/usage_openrouter.rs` (new, `#![cfg(unix)]`)
  -- one test per matrix row through the public `ProcessAgent` path, with a
  script that prints the fixture. Build the profile with
  `CommandProfile::generic`, never a struct literal. Derive the variant rows
  by editing the parsed canary `result` in the test -- pins the mapping
  without touching `tests/adapters.rs`.
- [ ] `docs/src/advanced.md` -- update "Usage and Cost Sources", "Cap
  Enforceability" and "Upgrading Existing Policies": the new rules, that the
  mapping is pinned by recorded-stream tests, and what streams cannot show
  (the limits in the Intent, plus cache-lifetime tiers) -- keeps the public
  description honest.
- [ ] `CHANGELOG.md`, `_bmad-output/implementation-artifacts/deferred-work.md`
  -- do not edit. Return the Unreleased entry text, and any deferred-work
  entries in that file's format, in the final report -- the orchestrator
  applies them.

**Acceptance Criteria:**
- Given every pre-existing test file unmodified, when the workspace tests run,
  then all pass.
- Given a v2 report, lock or policy made before this change, when it is loaded
  or validated, then digests and aggregates verify unchanged.
- Given any fail-closed matrix row, when its outcome is built, then
  `usage.cost_source` is `unavailable`, so existing v2 report fields count the
  trial (Design Notes) with no schema change.
- Given the Claude canary, when its outcome is built, then the events keep the
  `gen-` `request_id` of every assistant event (three distinct IDs), so S5 can
  reconcile per generation.
- Given no network, when `usage_openrouter.rs` runs, then it passes.
- Given the full CI command set, when run locally, then every step passes.

## Spec Change Log

## Design Notes

- **Claude order of checks.**
  1. No `result`: no usage, as today.
  2. `is_error` true or `api_error_status` non-null: no usage. Every
     `is_error` result is treated alike, with or without token counts.
  3. Tokens come from `result.usage`, as today.
  4. `total_cost_usd` counts unless a `modelUsage` entry reports
     `costBasis: "unknown"`.
  5. Otherwise the table applies only if every `modelUsage` key equals the
     requested model, that entry's four token counts equal `usage`, and
     `usage.cache_creation.ephemeral_1h_input_tokens` is 0 or absent (the
     table has one cache-write price, and the 1-hour tier costs more). A
     stream without `modelUsage` skips the first two conditions.
- **Why this vendor-cost rule.** It follows stream evidence and keeps stage
  0's vendor-first order where the vendor can price the model. Table first
  for every priced model would also change direct-vendor runs and an existing
  assertion, so it is Ask First.
- **Why `result` only.** In the canary, assistant events repeat `usage` per
  content block (cache writes sum to 1,128 against 901). Counted once per
  message ID, their output tokens are still partial (38 against 393).
- **Consequences under caps.** A Claude API error used to count as a known
  USD 0.00. It now has unknown cost: no retry, `agent_error` in the benchmark
  profile, and with `--max-run-cost-usd` the breaker cancels the rest of the
  run. The other fail-closed rules behave the same way.
- **Not pinned by any fixture.**
  - Codex usage being cumulative across turns: the fixtures have one turn, and
    the last `turn.completed` still wins.
  - `costBasis` values other than `unknown`.
  - An error `result` from OpenRouter itself: the fixture's 400 came from a
    local endpoint.
  - Codex streams carry no model or generation ID, so Codex has no
    answering-model check.
- **Unpriced trials stay countable (for S5).** Every fail-closed rule ends in
  `usage.cost_source = "unavailable"`, as a timeout does today. A v2 report
  already exposes that:
  - per trial, in `trials[].usage.cost_source`, beside `status`,
    `termination_reason` and `agent_attempts`;
  - per arm, in `aggregate.per_agent[<agent key>].cost_unavailable_trials`.

  A trial that never started an agent (`agent_attempts` 0, for example
  `cancelled`) carries no `cost_source` and is not counted; it spent nothing.
  The reason is in the trial's `warning` event in the private report. S5
  pre-registers how these trials enter the 2 percent check and publishes the
  count.
- **Order and seams with S3.**
  - S4 merges first. Both specs edit `docs/src/advanced.md`; S3 rebases onto
    S4.
  - S3 closes the preflight gap: `ensure_caps_enforceable` still accepts a
    Claude cost cap without a pricing entry, and through OpenRouter that run
    stops at its first trial.
  - S3 owns its test repairs at `crates/forgetest-cli/tests/cli_tests.rs`
    (about 362-383, 1588-1606, 1685-1735) and
    `crates/forgetest-agents/tests/adapters.rs:231`. S4's rules reach none of
    them: no existing test stream carries `cache_write_input_tokens`,
    `modelUsage` or an error marker, and S4 changes neither `CommandProfile`,
    the preflight nor the lock.
  - If S3 changes an API that `usage_openrouter.rs` calls, S3 repairs that
    call when it rebases.
- **Deferred work taken in.** Pinning the usage mapping to live fixtures, and
  comparing the answering model with the requested model (Claude only).
- **Deferred work left out.**
  - Pricing provenance and tiered prices: changes the strict table embedded
    in v2 reports.
  - Pricing identity in the lock: lock schema.
  - Exit status for breaker-truncated runs: CLI behavior, not usage mapping.
  - Legacy costs marked unverified; enum forward compatibility; persisted
    tokens-reported; cancelled trials in metrics: report v3.
  - S3 profile fixes; S5 key allowlists and the guardrail negative.
  - Fixtures in the crates.io package: a publication decision for S6. An
    `exclude` must drop the fixtures and `usage_openrouter.rs` together.
  - Sensitive scan over all decision records: governance tooling.
  - Reconciliation calls to OpenRouter: S5; no network here.

## Verification

**Commands:**
- `cargo test -p forgetest-agents --test usage_openrouter --locked` -- expected: every matrix row passes.
- `cargo fmt --all -- --check && cargo clippy --workspace --all-targets --locked -- -D warnings && cargo test --workspace --all-targets --locked` -- expected: all pass.
- `cargo doc --workspace --no-deps --locked && bash scripts/test-build-pages.sh` -- expected: pass.
- `git diff --exit-code BASELINE -- CHANGELOG.md _bmad-output/implementation-artifacts/deferred-work.md crates/forgetest-agents/tests/adapters.rs crates/forgetest-agents/tests/fixtures crates/forgetest-core crates/forgetest-cli crates/forgetest-report results studies`, where BASELINE is this spec's `baseline_commit` -- expected: no difference.
- `bash scripts/verify-sample-reports.sh && bash scripts/test-verify-bmad.sh && bash scripts/verify-bmad.sh` -- expected: pass, once this spec is indexed.
