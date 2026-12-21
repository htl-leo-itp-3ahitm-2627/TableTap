# Pull request reviews

Every change reaches `main` through a pull request. Claude reviews it automatically
(`.github/workflows/claude-review.yml`) when it is opened and after every push. It can be merged once
CI and the Claude review are green. An approval by another team member is optional, but recommended
for larger changes.

If Claude finds something that has to be fixed, the check fails and the pull request is assigned to
its author. The author fixes the findings and pushes again, which starts a new review.

## What to check
- **CI is green:** lint, format check and build pass.
- **Purpose:** the change does what the linked issue asks for, and nothing unrelated.
- **Readable code:** everyone on the team understands it, and it follows the rules in `CLAUDE.md`.
- **No dead files:** no unused files, leftover code, temporary files or build output.
- **Safe:** no secrets in the diff, SQL only with prepared statements.
- **Tested:** the test plan in the description was carried out and fits the change.

## How to review
1. Read the linked issue, then the description, then the diff.
2. Comment directly on the affected line: what is wrong, why, and how to fix it.
3. Request changes if something has to be fixed before the merge, otherwise approve.
4. The author fixes the findings and asks for another review.

## For Claude and other agents
- Take the issue number from the branch name, e.g. `(#14)` means issue 14. If there is none, ask.
- Compare the diff with every point in the issue and run the CI steps from `.github/workflows/ci.yml`.
- Post the result as a review comment on the pull request (`gh pr review <number> --comment`):
  - Something is wrong: one line per finding with file, line and how to fix it, most serious
    first, at most 5. Only what matters, no nitpicks, praise or summaries.
  - Everything is correct: write only `Reviewed PR: everything is correct.`
- Never approve or merge a pull request, even if everything is correct. Adyan, Finn or Valentina
  merges it.
- Start every review, comment, issue and pull request description you write with
  `**Written by Claude**` (other agents use their own name), because GitHub shows the account
  owner as the author.
- When opening a pull request, fill in every section of `.github/pull_request_template.md`.
- If every point of the issue is done, make sure the description contains `Closes #<number>`,
  so that GitHub closes the issue on merge. If a point is missing, use `Refs #<number>` instead.
- After the merge, check that the issue is closed. If it is still open although every point is
  done, close it with `gh issue close <number>`. Never close it before the merge.
