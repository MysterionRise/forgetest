# Don decisions: multi-agent operating model and December RustSec remediation, 2026-12-16

This decision record is approval evidence for the artifact index. It is not
part of the public mdBook. It contains no key material.

- Approver: `repository-don-001` (role `Don`, scope `*`).
- Recorded at: `2026-12-16T23:52:14Z`. Wording was tightened after review on
  2026-12-17, before the record was first committed.
- Channel: interactive Claude Code session. A planning interview, then plan
  approval, then bmad-build CHECKPOINT 1 for the remediation spec.
- Classification: `repository-visible`, proposed by the agent. Classification
  is human-reviewed; the Don reviews it by merging this record.
- Basis: `governance-lean-bmm-ruling` R1 and R4; dependency changes are tier 3.
- Independence exception: the Don both owns and approves these artifacts, and
  is the only registered human authority.

**Merging the pull request that carries this record ratifies all eight
operating-model decisions below, not only the lockfile fix.**

Superseded in part on 2026-12-17: the Don instructed the agent to merge pull
requests itself. See `2026-12-17-don-merge-instruction.md`, which replaces the
merge convention in decision 4.

## Operating-model decisions

Quoted text is the Don's selection or statement. Everything marked
"Interpretation" is the agent's, taken from the plan the Don approved in the
same session, shortly before the ruleset in decision 3 was created.

1. **Scope.** Selected "Through pilot-r2 Stage A (Recommended)".
   - Unchanged from the 2026-11-04 record: v0.2 on 2027-01-22; the S7 egress
     seal and lock v2 in February 2027. That record gives no date for
     report v3.
   - New dates, proposed by the agent in the approved plan: Stage A runs
     2027-01-13 to 2027-01-15, and the methods note is published by
     2027-01-22. FOSDEM is 2027-01-30 and 2027-01-31.
2. **Review and merge.**
   - Statement: "I did'nt have time, if you would take reivew and decision on
     you - im fine with it". Then selected "Merge on green CI".
   - Interpretation: the agent reviews and merges a pull request only when all
     of these hold:
     - the agent opened it under the approved plan, and it implements a spec
       that the index records as approved;
     - it targets `master`;
     - all seven required jobs have a fresh success on its current head. An
       old green run does not count.
   - Dependabot and outside pull requests go to the Don.
   - This replaces item 3 of the 2026-11-04 record ("You review and merge").
   - The approved plan also replaces the limit of two open pull requests in
     item 1 of that record: merges happen one at a time. None of the quoted
     statements mentions that limit.
   - It covers work under the approved plan, through pilot-r2 Stage A. The Don
     can withdraw it at any time.
   - Known weakness: author and reviewer are the same model family. The
     Freehand review in decision 5 is the only independent read, and it is
     advisory.
3. **Required CI.** Selected "Yes, require CI (Recommended)".
   - The ruleset `master-required-ci` (id 29752151) was created at
     2026-12-16T23:32:32Z, before this record was written. It applies to
     `master`, with branches up to date and no bypass actors.
   - Required jobs: `Quality and supply chain`, `Test (ubuntu-latest)`,
     `Test (macos-latest)`, `Test (windows-latest)`,
     `ARM64 Linux release build`, `Deterministic local proof` and
     `Hardened Docker proof`.
   - Limits:
     - it does not stop a merge on stale green checks;
     - it is no control against the agent, which holds the Don's admin token.
   - The agent does not change or remove the ruleset. If a required job is red
     for an outside reason, only the Don changes the ruleset.
4. **Approvals.** Selected "GitHub approve click (Recommended)".
   - GitHub does not let an account approve its own pull request, and `gh`
     acts as the Don's account. The approved plan therefore says: "Spec
     approval stays with the Don. It is given by the Don clicking **Merge** on
     governance PRs [...]. The agent never merges that class." Replacing
     the approve click with a merge is the agent's proposal, approved with
     the plan.
   - Interpretation: the Don merges every pull request that does any of
     these:
     - adds or changes an index approval or a decision record;
     - changes a spec's frozen intent;
     - touches `studies/`, an authoritative source or
       `_bmad-output/project-context.md`;
     - makes a public claim.
   - Two acts are involved. The Don's answer in session authorises
     implementation, as in earlier records. The Don's merge ratifies it.
   - Limit: this is a convention. On GitHub a merge by the agent looks the
     same as a merge by the Don.
5. **Agents.** Selected "Claude subagents in worktrees" and "Freehand as
   worker or reviewer". On credentials: "I have freehand logged in with API
   key, so should be good".
   - Interpretation: workers are Claude subagents in git worktrees. Only the
     orchestrating session edits the index, deferred work, the changelog, the
     roadmap and decision records.
   - Freehand 0.1.5 reviews every pull request, as advice. The plan also
     allows one optional worker trial, capped at USD 5.
   - Freehand terms, proposed by the agent in the approved plan:
     - it runs in a container with a read-only root and a read-only copy of
       the pull request;
     - the Don's Freehand credential file is mounted read-only;
     - network egress is not restricted;
     - USD 2 per review and USD 25 in total, on the Don's own API key and
       outside the USD 100 study budget.
   - The per-review cap is set per session. The first review ran without it
     (USD 0.38), because Freehand ignores the cap in its global settings.
     Three reviews had cost USD 1.90 by 2026-12-17.
   - At either cap, or if Freehand fails, the agent stops and tells the Don
     before merging anything unreviewed.
6. **Freehand in the product.** Selected "Park it, keep lean briefs
   (Recommended)".
   - A Freehand adapter, a harness-comparison study and the Freehand paper's
     statistics become deferred-work entries. No implementation is approved.
7. **FOSDEM 2027.** Selected "Accepted". On what the talk needs: "I rely on
   your judgement".
   - Interpretation: the talk stands on S1 and S2. It adds Stage A token and
     cost results and a recorded demo, and makes no comparison or ranking
     claim.
8. **S2 key.**
   - Question: the 2026-11-04 record says the key was to be revoked, a check
     that day still returned HTTP 200, and the urgent security procedure
     applies if it is still live; what is its status? The options offered were
     "Revoked and confirmed", "Not sure" and "Still active".
   - Statement: "Proceed, not a risk, approved".
   - The statement picks none of the three options and does not say whether
     the key was revoked.
   - Interpretation: the Don does not treat the key as a risk and directs work
     to proceed. The agent therefore opens no incident record and does not
     pursue the follow-up in the 2026-11-04 record.
   - Open point for the Don: merging this record confirms that the 2026-11-04
     follow-up clause and its promised addendum are closed. If that is not
     intended, say so before merging.
   - No status check has been made since 2026-11-04T21:44:53Z. Deleting the
     key in the OpenRouter dashboard would close the matter either way.

Registration: the orchestrating agent records these decisions as an amendment
to `forgetest-roadmap-2026-10`, with the deferred-work entries, by 2026-12-23.
- It waits for PR #54, because the roadmap's latest version is on that branch.
- If PR #54 is not merged by then, the amendment goes in its own pull request.

## Remediation spec approval

- On 2026-12-16 `cargo audit` reported five vulnerabilities on the lockfile of
  PR #56, all newer than its last CI run. The agent drafted
  `spec-serde-json-rustsec-2026-0650` under R4.
- A first checkpoint dialog returned "[A] Approve" without a confirmed human
  answer. The agent did not count it and did not start implementation.
- The agent then asked the checkpoint question again in chat: "Do you approve
  the spec at
  `_bmad-output/implementation-artifacts/spec-serde-json-rustsec-2026-0650.md`?
  It is a `Cargo.lock`-only update on branch `claude/rustsec-2026-12`
  (`serde_json` 1.0.157, `quinn-udp` 0.5.16, `url` 2.5.9, `form_urlencoded`
  1.2.3), routed as a normal R4 flat plan rather than an urgent security
  incident. On your yes I update the lockfile, run the full proof list and
  open the pull request for you to merge."
- The Don answered "yes". That answer is CHECKPOINT 1 and authorised
  implementation. `Cargo.lock` was first changed after it, at
  2026-12-16T23:54:26Z.
- Routing: the Don approved R4 routing, not the urgent security procedure.
  - Review then showed that the spec's reasoning overstated exposure. None of
    the five advisories is reachable in the compiled workspace; the spec's
    change log gives the evidence for each.
  - The routing stands. The frozen paragraph is left as approved.

## Approved artifact

| Artifact ID | Path | SHA-256 at approval |
|---|---|---|
| `spec-serde-json-rustsec-2026-0650` | `_bmad-output/implementation-artifacts/spec-serde-json-rustsec-2026-0650.md` | `67c0842f3a623cb9b49c4f1189b7e74cb76d1897f09d8476497a139914b83dea` |

- The hash covers the draft spec as approved. The commit that adds this
  record also adds the spec in exactly that state, so
  `git show <that commit>:<path> | shasum -a 256` reproduces it.
- Later workflow edits to the same file (task checkboxes, `status`,
  `baseline_commit`, the change log, the verification record and the review
  order) are not part of the approved content.
- The frozen block alone, from its opening tag to its closing tag, hashes to
  `fba2f809e73b342af14b353b6a2d9c966c29533bd2beb4fb009dc7c4b0cc3566`. That
  value can be recomputed from any later version of the file.
