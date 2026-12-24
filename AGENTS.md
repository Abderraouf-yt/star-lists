# star-lists — AGENTS.md

## What this repo is
Human + machine index of the GitHub star lists of `Abderraouf-yt`.
13 numbered lists, 266 repos, one repo = one list.

- `README.md` — human index (table + per-list repo list)
- `stars.json` — machine-readable (lists → repos with description, stars, language, topics)
- `llms.txt` — short pointer for LLMs

## Source of truth
The GitHub star lists themselves (https://github.com/stars/Abderraouf-yt/lists) are the source of truth.
This repo is a generated snapshot; do not hand-edit README/stars.json — regenerate.

## Regenerate
1. GraphQL `viewer.lists` (+ items, slug, description) with the classic token.
2. Rebuild this repo's files with the same structure; keep names numbered `NN · Title`.

## Taxonomy contract
- One repo belongs to exactly one list.
- List names: `NN · Title`; description = “what goes in + when to use it”.
- `00 · Build Candidates` = product shortlist. `12 · DZ-INTEL — Build Stack` = dz-domain-intelligence stack.
- Never exceed 32 lists (GitHub hard cap).

## DOX
Child docs: none. Parent: none (standalone index).
