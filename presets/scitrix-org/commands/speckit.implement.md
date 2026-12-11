## Scitrix spec approval gate

Before anything else, find the spec PR for the current branch with
`gh pr list --head "$(git branch --show-current)" --json number,reviewDecision --jq '.[0]'`.

- No PR: **STOP** and tell the user to push and open a draft PR for spec review first.
- `reviewDecision` is not `APPROVED`: **STOP** and tell the user the spec PR needs at least one approving review.
- If the user explicitly asks to skip this gate, warn that it breaks the shift-left review and continue only after they confirm.
