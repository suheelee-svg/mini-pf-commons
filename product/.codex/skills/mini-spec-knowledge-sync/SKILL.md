---
name: mini-spec-knowledge-sync
description: Sync completed MINI project docs from `/Users/user/mini-pm-docs/팀공통/projects/done` into `/Users/user/mini-pf-commons/product/policy` by creating missing backfill notes or, when explicitly requested, refreshing existing generated backfill notes with a spec-centric template. Use when the user asks to 자산화, policy sync, done 문서 반영, release 문서 policy 자산화, existing backfill note refresh, or commit/push/Slack announce the sync result.
---

# MINI Spec Knowledge Sync

Sync MINI release docs from `done/` into `product/policy/`.

## Paths

- Source: `/Users/user/mini-pm-docs/팀공통/projects/done`
- Target: `/Users/user/mini-pf-commons/product/policy`
- Repo: `/Users/user/mini-pf-commons/product`
- Slack: `C0AK2BBRAAD`

## Default Behavior

- Treat `done/` as the canonical source.
- Treat `policy/` as a derived archive for spec and policy lookup.
- Default mode is `create missing only`.
- Refresh existing files only when the user explicitly asks to refresh, update, or regenerate generated backfill notes.

## Candidate Rules

Only use `done/*.md` files that satisfy all of:

- `status: RELEASE`
- `category` exists
- `category` is one of:
  - `mini-app-browser`
  - `mini-pf-api`
  - `mini-universal-search`
  - `channel_verification_screen`

## Safe Refresh Rules

Refresh only when all of these are true:

- exact target path exists at `policy/<category>/<source-basename>.md`
- the file is a generated backfill note tied to the same `done` basename
- the file is not a numbered curated spec like `01-...`, `02-...`

Never overwrite numbered core specs or category `README.md` unless the user explicitly asks for those files.

## Output Template

Use this section order for generated backfill notes:

1. `# {feature title}`
2. `## 0. Quick Reference`
3. `## 1. Scenario Scope`
4. `## 2. Spec Index`
5. `## 3. Detailed Specs`
6. `## 4. Related Notes`

## Writing Rules

- Prefer concrete product rules over project-status chatter.
- Reconstruct the note around actual spec units, not just summary bullets.
- Use the `done` source plus the matching category `README.md` and any clearly related numbered core spec in the same folder.
- If the source has `## 사양` with nested `###` sections, treat those as the primary `Spec 001`, `Spec 002`, and so on.
- If the source is short, synthesize 2 to 4 spec items from sections like `개요`, `목적`, `문제점`, `솔루션`, `결과`, `릴리즈`, `Expected Impact`, and `Update Log`.
- Each detailed spec should make these visible when possible:
  - related page or surface
  - trigger or user action
  - default behavior
  - policy
  - exception or known issue
  - XLT or message detail
  - history or rollout note
- Keep important source bullets and tables under each detailed spec when they carry real product detail.
- When creating or refreshing a target note, keep the original Korean/English content and add a Japanese `## 日本語訳` or `## 日本語要約` section so multinational teams can review the policy content.

## Root Docs

When the sync creates or refreshes generated backfill notes, update:

- `/Users/user/mini-pf-commons/product/policy/README.md`
- `/Users/user/mini-pf-commons/product/policy/KEYWORD-INDEX.md`

For `KEYWORD-INDEX.md`:

- add or refresh lookup rows for each created or refreshed backfill note when stable aliases are available
- keep numbered core specs and release-note backfills distinguishable in separate sections
- build aliases from the note's `Keywords`, title, related core spec, and obvious release terms

## Git and Slack

If the sync created or refreshed any generated backfill notes:

- stage only the intentional `policy` sync files
- commit with:

```bash
[policy] sync done MINI projects (+N)
```

- push the current branch
- after a successful push, post a plain-text notice to Slack channel `C0AK2BBRAAD`

## Reporting

Report:

- how many files were created
- how many files were refreshed
- any skipped files and why
- whether root docs changed
- commit hash
- push result
- Slack result
