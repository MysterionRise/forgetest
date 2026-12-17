---
title: 'rust-agent-pilot-r2 Stage A: first real-agent token and cost evidence'
type: 'chore'
created: '2026-12-16'
status: 'draft'
review_loop_iteration: 0
context:
  - '{project-root}/_bmad-output/planning-artifacts/forgetest-roadmap-2026-10.md'
  - '{project-root}/_bmad-output/planning-artifacts/governance-lean-bmm-ruling.md'
  - '{project-root}/docs/governance/decisions/2026-11-04-don-decisions-replan.md'
  - '{project-root}/docs/governance/decisions/2026-12-16-don-decisions-multi-agent.md'
  - '{project-root}/results/spike-2026-10/FINDINGS.md'
---

<frozen-after-approval reason="human-owned intent — do not modify unless human renegotiates">

## Intent

**Problem:** forgetest has no real-agent evidence. The evidence ledger reads
"None", and both pre-registered studies are frozen and cannot run as written.
A talk on 30–31 January 2027 needs token and cost results from real Claude
Code and Codex trials.

**Approach:**
- Register the successor study `rust-agent-pilot-r2` as a new protected
  protocol.
- Run its Stage A on 13–15 January 2027: real trials through OpenRouter under
  the digest-sealed benchmark profile, on the maintainer's arm64 Mac.
- Reconcile billed against stream-priced cost per arm.
- Publish a methods note by 22 January 2027. It makes token and cost
  statements only, because amd64 images under emulation distort timing and
  therefore pass rates.

## Boundaries & Constraints

**Always:**
- The recorded decisions bind this plan:
  `docs/governance/decisions/2026-11-04-don-decisions-replan.md` (items 5 to
  7) and `docs/governance/decisions/2026-12-16-don-decisions-multi-agent.md`.
- Order: `spec-agent-cli-repin`, S3 (`spec-benchmark-profile-v2`) and S4
  (`spec-measurement-followups`) are merged; the smoke passes; CLI and image
  pins are frozen; the maintainer merges the protocol pull request; only then
  do Stage A paid calls start.
- Ruling R3 governs each paid run (smoke, primary, calibration): this plan, a
  scoped key, the caps below, web tools off, no subscription credentials, and
  a run record with plan ID, commit, lock digest, cap, reported spend and
  provider-console spend.
- Keys. Each run has its own key. The maintainer creates it in the OpenRouter
  dashboard with a model allowlist, a provider allowlist of first-party
  Anthropic and OpenAI only (base `openai` price tag, where the dashboard can
  pin it), a USD limit and an expiry. The maintainer stores it in the macOS
  Keychain from their own terminal, launches the run, reads billed usage per
  key, then revokes the key. No agent stores a key or launches a paid run. A
  key never appears in chat, Git, logs, BMAD output, a plaintext file or a
  command's arguments.
- Host: the maintainer's Mac, one ephemeral container per trial. `SECURITY.md`
  asks for disposable, patched CI workers for published studies; the Stage A
  exception is recorded in the decision record approving this spec. No paid
  call happens before that record exists, and the note discloses the
  exception.
- Results, run scripts and run records live under `results/pilot-r2/`. Raw
  streams stay untracked.
- The protocol and the note disclose: the OpenRouter endpoint and serving
  providers; Codex `danger-full-access` and Claude `bypassPermissions` inside
  the hardened container, with the Codex mode never checked on native amd64;
  no egress seal, so an agent can read its key and reach the network from a
  shell; Claude's built-in `agents-md` plugin against Codex `--ignore-rules`;
  effort as sent, unverified upstream; emulation.
- Every scheduled trial is kept and reported. The maintainer reviews the
  redacted bundle before publication.

**Ask First:**
- Any cap, key limit, trial count, model, effort or task outside the frozen
  design, or total key limits above USD 10.
- A second smoke attempt, or a replacement run of an arm.
- Any Rust source edit, or any edit under `results/spike-2026-10/`.
- Any edit to an authoritative source beyond the one `ARCHITECTURE.md`
  sentence in the tasks.

**Never:**
- Never change `studies/rust-agent-pilot` or `studies/rust-agent-v1`.
- Nothing is added to the new protocol tree after its merge.
- No pass rate, latency, ranking, difference or ordering between
  configurations, in the note or the talk.
- No S2 spike key, subscription login or management key.
- Stage B is out of scope.

**Frozen design.** Suite `eval-suites/rust-agent-v1/pilot.toml` (3 tasks);
medium effort for every agent; parallelism 1; agent timeout 900 s; output cap
4 MiB; token cap 2,000,000; retries 0. Amounts are USD.

| Run | Key model allowlist | Tasks × agents × trials | Per-trial cap | Run cap | Key limit | Key expiry |
|---|---|---|---:|---:|---:|---|
| Smoke | all four study models | 1 × 2 × 1 (`config-precedence`) | 0.10 | 0.15 | 0.25 | 24 h |
| Primary | `anthropic/claude-haiku-5.5`, `openai/gpt-6-luna` | 3 × 2 × 3 = 18 | 0.25 | 2.00 | 2.00 | 72 h |
| Calibration | `anthropic/claude-sonnet-5.5`, `openai/gpt-6.1-sol` | 3 × 2 × 1 = 6 | 1.00 | 5.00 | 5.00 | 72 h |

- The smoke's run cap is the harness run breaker. Its USD 0.15 replaces the
  USD 0.05 in the 2026-11-04 record, item 7, which leaves no margin for a
  trial pair.
- An arm's run cap is its key limit, enforced by OpenRouter. The arms run
  without the harness run breaker: it cancels every unstarted trial once one
  trial's cost is unavailable, and emulation makes timeouts likely.

**Exit check, per arm.**
- Billed is the settled key usage less the settled baseline. Stream-priced is
  the sum over the trials priced from the pricing table.
- A trial whose cost is `unavailable` (every timeout, a Claude error result, a
  model mismatch, an unpriceable cache tier) stays in billed and adds nothing
  to stream-priced. It is never dropped or imputed.
- An arm passes when every trial is priced and the gap,
  |billed − stream-priced| ÷ billed, is at most 2 percent.
- Otherwise the note publishes the gap, the count of unavailable trials by
  agent and reason, and the per-generation billed cost of the Claude ones.
  Codex streams carry no generation IDs, so unavailable Codex trials cannot be
  isolated.

**Publication.** The note is `results/pilot-r2/METHODS-NOTE.md`, linked from
the evidence page by its GitHub URL. It shows per-configuration descriptive
tables, and trial statuses as accounting only. The public bundle is the
redacted JSON and its manifest. The protocol names Stage B as optional: the
same locks on a native amd64 host, under its own approved plan.

## I/O & Edge-Case Matrix

| Scenario | Input / State | Expected Output / Behavior | Error Handling |
|----------|--------------|---------------------------|----------------|
| Key gate | Keychain item for the run; `GET /api/v1/key` | Limit and expiry within the run's row above; usage read as baseline | Missing item, non-200, or a limit, expiry or gate maximum that is absent, non-finite or not positive: nothing runs |
| Positive control | One minimal call per allowlisted model | HTTP 200; first-party provider recorded | Other provider or non-200: blocker, nothing runs |
| Guardrail negative | `openai/gpt-5.6-luna` on `/messages` and `/responses`, with each key | Rejected with zero charge | Accepted: blocker; the maintainer revokes the key |
| Smoke | 1 non-study task × 2 primary agents × 1 trial | Each agent runs a command and leaves a patch; both trials are priced from the pricing table; no web tool; billed within 2 percent of stream-priced. The task outcome is not a criterion | Fail: no pin freeze, no protocol pull request |
| Arm run | Registered lock, pricing and caps | 18 or 6 trial records; raw and public bundles | Lock, suite or policy digest mismatch: nothing runs |
| Cost unavailable | Timeout, Claude error result, model mismatch or unpriceable cache tier | Trial kept and counted by agent and reason; the arm continues | Never zero, dropped or imputed |
| Key limit reached | Billed usage reaches an arm's key limit | Later trials fail at the endpoint and are kept as records | No top-up |
| Interrupted arm | Harness or host failure | Partial evidence kept and reported | Replacement run is Ask First: new directory, same key |
| Leak scan | Run directory and public bundle | No key, key prefix or host home path | Any hit: nothing is committed; the key is revoked |

</frozen-after-approval>

## Code Map

Line anchors are at commit `21c76b06bd3eb8f190c30ab06ec90f56959b0f22`; the
sibling specs will move the Rust ones.

- `results/spike-2026-10/spike_tools.py` -- invoke in place, do not copy:
  `key-usage`, `usage-value`, `usage-delta`, `response-id`, `generation`,
  `web-tools` (549), `contains-secret` (739). Do not gate on `key-preflight`
  (247) or `budget-check` (293): a `nan` maximum or key field passes (253),
  and only `validate_number` in `run-spike.sh` (937) guards that today.
- `results/spike-2026-10/run-spike.sh` -- shell patterns to carry over with
  the same behaviour: xtrace refusal and key unset (20-27), `api` with the key
  in a tmpfs header file (264-286), `scenario_live_slugs` (617),
  `scenario_guardrail` (759), settlement polling (817), `write_run_record`
  (848), `scan_run` (879).
- `spec-benchmark-profile-v2` -- both agents read `OPENROUTER_API_KEY`;
  `agents lock` needs `--effort NAME=VALUE` per agent; lock schema v1 stays;
  its Codex `danger-full-access` vector has not run live, so the smoke is the
  first proof.
- `spec-measurement-followups` -- the rules that make a cost `unavailable`;
  Claude events keep their `gen-` request IDs.
- `crates/forgetest-cli/src/commands/repository_run.rs` -- the benchmark
  profile needs a lock and Docker (250-259); output goes to fresh `raw/` and
  `public/` (228-231); the lock is checked against the suite and policy
  digests (318), which include caps and pricing, so `agents lock`
  (`main.rs` 240-310) and `run` take the same flags; agent names are unique
  (432-454), so a lock holds one `codex` and one `claude` and each arm needs
  its own.
- `crates/forgetest-core/src/repository_engine.rs` 866-909 -- the run breaker
  trips on the first finished trial without a known cost.
- `crates/forgetest-core/src/agent.rs` 133-140 -- token caps count cache
  reads, so the predecessor's 200,000 cap cannot be reused.
- `scripts/bmad_verify_studies.py` -- a root README containing
  "pre-registered" protects its tree (24, 38-56); every file on disk is
  hashed (145-156); registered roots must equal discovered roots (113-143).
- `_bmad-output/project-context.md` -- takes the third `roots` record and the
  new `ARCHITECTURE.md` digest. Each `source_identities` digest must match its
  file, and the pinned `review` block stays exactly as it is
  (`scripts/bmad_verify_context.py` 53-102).
- `ARCHITECTURE.md` 91 -- "wraps the same profile", untrue once S3 lands.
- `studies/rust-agent-pilot/README.md` -- frozen predecessor; its protocol
  shape is the model; read-only.
- `eval-suites/rust-agent-v1/pilot.toml` -- the three study tasks, reused
  as they are. Task paths cannot leave the suite root
  (`crates/forgetest-core/src/suite.rs` 400).
- `docs/src/evidence.md` -- ledger row "Real-agent performance claim".

## Tasks & Acceptance

**Execution:**
- [ ] `eval-suites/rust-agent-v1/smoke.toml` -- add a one-task suite
  (`config-precedence`) -- the smoke must not observe a study task before
  registration.
- [ ] `results/pilot-r2/pilot_tools.py` -- only what `spike_tools.py` lacks: a
  key gate that fails closed by itself; the exit check; per-generation billed
  cost for Claude `gen-` IDs; a trace audit (web tools, key-variable reads,
  network clients).
- [ ] `results/pilot-r2/run-stage-a.sh` -- `smoke | primary | calibration`:
  refuse a dirty tree or xtrace; read the run's key from the Keychain; key
  gate; positive control; guardrail negative; settled baseline;
  `forgetest run --format json` with the registered flags, the key reaching
  that process alone as `OPENROUTER_API_KEY`; settlement polling; generation
  lookups; leak scan; run record. Only the smoke passes
  `--max-run-cost-usd`. `close RUN`: record the HTTP 401 that follows
  revocation, then drop the Keychain item.
- [ ] `results/pilot-r2/test-pilot-tools.sh` -- offline tests for every I/O
  row and the exit check, with `nan`, `inf`, zero and negative gate inputs, a
  stub `security` and hand-made JSON -- no Docker, network or key.
- [ ] `results/pilot-r2/.gitignore`, `results/pilot-r2/README.md` -- ignore
  `raw/`; say how to run and what counts as evidence.
- [ ] `results/pilot-r2/smoke/` -- the maintainer runs the smoke; commit
  `smoke.lock.toml` and `RUN-RECORD.md`.
- [ ] `studies/rust-agent-pilot-r2/` -- create `README.md` (status
  "Pre-registered", question, frozen design, policy, disclosures, commands,
  exit check and rerun rules, publication gate, Stage B note),
  `primary.lock.toml`, `calibration.lock.toml` and `pricing.toml`; add the
  matching `roots` record to `_bmad-output/project-context.md` -- one pull
  request, merged by the maintainer.
- [ ] `ARCHITECTURE.md` -- in that pull request, as its own commit: correct
  the sentence at line 91 to say that benchmark mode uses its own benchmark
  profile, and refresh that file's digest in
  `_bmad-output/project-context.md`.
- [ ] `results/pilot-r2/primary/`, `results/pilot-r2/calibration/` -- the
  maintainer runs each arm; commit the reviewed `public/` JSON bundle, its
  manifest and `RUN-RECORD.md`.
- [ ] `results/pilot-r2/RECONCILIATION.md` -- the exit check per arm, with its
  attribution and the trace-audit counts.
- [ ] `results/pilot-r2/METHODS-NOTE.md`, `docs/src/evidence.md` -- the note;
  reword the ledger row and link the note.

**Acceptance Criteria:**
- Given the protocol pull request, when `bash scripts/verify-bmad.sh` runs,
  then it passes with three protected roots; both predecessor identities and
  the `review` block are as they were; and `ARCHITECTURE.md` is the only
  `source_identities` digest that differs.
- Given a key field or gate maximum that is `nan`, infinite, zero or negative,
  when the key gate runs, then it exits non-zero before any call.
- Given the smoke lock, when the arm locks are generated, then every agent
  image digest, CLI version and executable hash equals the smoke's.
- Given the merged protocol, when Stage A ends, then the protocol tree
  identity still verifies and no Stage A call predates the merge commit.
- Given each arm's settled billed usage, when the exit check runs, then the
  arm passes, or the note publishes the gap and the unavailable-trial counts.
- Given the three keys, when Stage A closes, then each run record holds the
  maintainer's billed-usage reading and an HTTP 401 from `GET /api/v1/key`
  after revocation.
- Given the methods note, when it is reviewed, then it states dates, CLI and
  image identities, sample sizes and every disclosure, and it contains no
  rate, latency, ranking or comparison statement.

## Spec Change Log

## Design Notes

**Spend.** The key limits are the hard stop: USD 7.25 in total. Per-trial caps
are checked only after an agent exits. Expected spend is roughly USD 2 to 4,
from the spike's token counts at list prices.

**Keychain, not a file.** The key is typed at a hidden prompt
(`security add-generic-password -s forgetest-pilot-r2 -a RUN -w`), so it never
sits in shell history, an argument list or a plaintext file, and no plaintext
copy reaches backups. Stage A is tied to the Mac anyway. Any process running
as the maintainer can still read the item, which is why the maintainer
launches the runs.

**Gap attribution.** Candidates: unavailable cost, cache TTL tiers,
long-prompt tiers, provider price tags, and price drift since the lock.

**`ARCHITECTURE.md` in the protocol pull request.** The verifier allows it: one
`source_identities` digest moves and the pinned `review` block stays, as in
commit `5c3f51c4d2bf109e943aec6dc7f779a063d2b587` for the CI workflow. Both
`project-context.md` edits then get one maintainer review. It is a separate
commit, so it can be dropped without disturbing the registration.

**Verifier pitfall.** The study guard matches protected roots as substrings.
In any indexed artifact, a sentence that names the new study's path beside a
verb such as "edit" fails `verify-bmad.sh` unless it is a prohibition. Finder
metadata inside the protocol tree also breaks its identity.

## Verification

**Commands:**
- `bash results/pilot-r2/test-pilot-tools.sh` -- expected: every offline
  check passes.
- `bash results/spike-2026-10/test-spike-tools.sh` -- expected: still passes.
- `forgetest validate --suite eval-suites/rust-agent-v1/pilot.toml --calibrate`
  -- expected: pass on the protocol commit; same for `smoke.toml`.
- `forgetest agents doctor --benchmark-lock LOCK` -- expected: pass for each
  of the three locks before its run.
- `bash scripts/verify-bmad.sh` -- expected: pass.
- `bash scripts/build-pages.sh && bash scripts/test-build-pages.sh` --
  expected: pass after the evidence-page edit.

**Manual checks (if no CLI):**
- The maintainer's redaction review of each public bundle, and the
  maintainer's dashboard reading of billed usage per key, are recorded in the
  run records.
