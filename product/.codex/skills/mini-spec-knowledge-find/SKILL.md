---
name: mini-spec-knowledge-find
description: Find MINI specs from `/Users/user/mini-pf-commons/product/policy` and answer from the exact consulted files. Use when the user asks to policy에서 찾아줘, MINI 사양 lookup, path 기준으로 확인, exact spec file 확인, mini-tab/browser/search/consent screen/channel verification spec 조회, or wants grounded answers from the policy archive instead of free-form recall.
---

# MINI Spec Knowledge Find

Look up MINI specs from `product/policy` and answer from the files you actually read.

## Paths

- Root: `/Users/user/mini-pf-commons/product/policy`
- Root guide: `/Users/user/mini-pf-commons/product/policy/README.md`
- Keyword index: `/Users/user/mini-pf-commons/product/policy/KEYWORD-INDEX.md`

## Default Behavior

- If the user gives an exact path, exact filename, or category, open that first.
- Otherwise start from `KEYWORD-INDEX.md`, map the query to a category, then read 1 to 3 relevant files.
- Prefer numbered core specs for stable product rules.
- Add release notes or generated backfill notes when the question is about rollout, maintenance, version history, experiments, feature flags, known issues, or a specific completed project.

## Lookup Heuristics

- `mini-tab`, `featured`, `history`, `sally`, `ranking`, `wallet` usually map to `mini-pf-api`
- `browser`, `favorite`, `multi-tab`, `navigation`, `minimize` usually map to `mini-app-browser`
- `search`, `wallet search`, `MINI Home search`, `universal search` usually map to `mini-universal-search`
- `consent screen`, `channel verification`, `comprehensive agreement`, `incremental agreement`, `close button`, `Cancel`, `ESC`, `Feature Flag` usually map to `channel_verification_screen`

## Response Rules

- Answer only from the files you consulted.
- Always include the consulted file paths.
- If core spec and release note differ, separate `current rule` from `rollout/history`.
- If the spec is unclear or multiple files could apply, say that explicitly and list the candidate paths.
- Do not invent details that are not in the docs.
