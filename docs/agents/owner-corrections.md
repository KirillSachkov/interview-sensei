# Owner corrections

Follow this when the owner points out an error in code, a decision, a review or the way an agent
worked. An explicit correction authorizes fixing the assigned work. A question or a tentative
preference is discussion and changes nothing by itself. Delivery still follows
`docs/agents/project-settings.md`.

## Steps

1. Fix the current work. Settle how far the requirement reaches: this case, one module or the whole
   repository. Keep to the reach the owner gave.
2. Search for an existing rule or check before adding one: root `AGENTS.md`, `CODING_STANDARDS.md`,
   `docs/agents/`, `docs/adr/`, `DOMAIN.md` and the checks behind `pnpm check`. When the requirement
   is already there, find why the work or its review missed it and repair that route or check.
3. When nothing covers it, make the smallest change that would have caught the error. A mistake a
   tool can detect gets a check or a test; a judgement call gets a line in the file that owns the
   subject. Skills installed by the Kit stay unchanged.
4. See a new or repaired check fail on the mistake and pass on the corrected work.
5. Add or change a permanent rule only on the owner's word: the correction states it as a rule, or
   the owner agrees to the proposed wording. Without that word, fix the case and propose the rule.
6. Run the task's own checks and review.

## Outcomes

Every correction ends in exactly one outcome, and the PR or the reply to the owner names it:

| Outcome | What the report names |
| --- | --- |
| Secured by a rule | the new rule or check, and the owner's word for a permanent rule |
| The rule existed, the gap is repaired | the rule, and why it was missed |
| One case fixed | the fix, and why no rule follows from it |
| Waiting for the owner | the question, and what the answer decides |
