# Don decision: the agent merges pull requests, 2026-12-17

This decision record is outside the public mdBook. It contains no key
material. It supersedes part of decision 4 in
`2026-12-16-don-decisions-multi-agent.md`.

- Approver: `repository-don-001` (role `Don`, scope `*`).
- Recorded at: `2026-12-17T00:57:58Z`.
- Channel: interactive Claude Code session.
- Classification: `repository-visible`, proposed by the agent.

## Don statement

The agent's message said that PR #57 was green and ready for the Don to merge.
It asked the Don to read the decision record first, and noted "that merging
confirms the S2 key follow-up is closed". It ended: "Do you approve the four
draft specs in PR #58 as written, with the twelve defaults listed in its
description? Reply yes, or name the ones you want changed."

The Don answered: "yes, merge prs yourself via gh".

## Interpretation

These points are the agent's reading of that answer.

1. **Specs.** The four draft specs in PR #58 are approved as written, with the
   twelve defaults. The decision record that PR carries holds their hashes.
2. **Merging.** The agent performs merges itself, including pull requests that
   carry a spec approval or a decision record.
   - This supersedes decision 4 of the 2026-12-16 record where it says the Don
     merges that class and that the merge is the approval of record.
3. **Approval stays with the Don.** It is given in session, quoted in a
   decision record and indexed before the agent merges.
   - For a class not yet put to the Don, such as a study protocol or a public
     claim, the agent asks in session first.
4. **Unchanged from 2026-12-16:**
   - a fresh success of all seven required jobs before any merge;
   - Dependabot and outside pull requests are not merged by the agent without
     an approved spec;
   - keys and paid runs stay with the Don;
   - the agent does not change the ruleset.
5. **PR #57.** The Don was told that merging it confirms the S2 key follow-up
   is closed, and then gave this instruction. The agent takes the instruction
   as that confirmation.
6. **Spec override.** The instruction overrides one Never item in
   `spec-serde-json-rustsec-2026-0650`: "Merge this pull request as the agent.
   The Don merges it." The frozen text is left as approved, and the spec's
   change log records the override.

## Limit

With this decision, GitHub holds no approval of record that is separate from
the agent's own actions. The evidence of the Don's approval is the session and
the decision records that quote it.
