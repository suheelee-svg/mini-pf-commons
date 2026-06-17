---
name: mini-spec-knowledge-sync
description: Sync completed MINI project docs from `/Users/user/mini-pm-docs/팀공통/projects/done` into `/Users/user/mini-pf-commons/product/policy` and mirror the same policy archive into `/Users/user/mini-pm-docs/팀공통/projects/policy`, following `/Users/user/mini-pf-commons/CONTRIBUTING.md` metadata and bilingual documentation rules. Use when the user asks to 자산화, policy sync, done 문서 반영, release 문서 policy 자산화, existing backfill note refresh, team policy mirror, or commit/push/Slack announce the sync result.
---

# MINI Spec Knowledge Sync

Sync MINI release docs from `done/` into `product/policy/`, then mirror the same policy archive into the team projects folder.

## Paths

- Source: `/Users/user/mini-pm-docs/팀공통/projects/done`
- Primary Target: `/Users/user/mini-pf-commons/product/policy`
- Team Mirror Target: `/Users/user/mini-pm-docs/팀공통/projects/policy`
- Contributor Guide: `/Users/user/mini-pf-commons/CONTRIBUTING.md`
- Primary Repo: `/Users/user/mini-pf-commons`
- Team Mirror Repo: `/Users/user/mini-pm-docs`
- Slack: `C0AK2BBRAAD`

## Default Behavior

- Treat `done/` as the canonical source.
- Treat the Primary Target `policy/` as the derived archive for spec and policy lookup.
- After creating or refreshing Primary Target files, copy the full Primary Target directory to the Team Mirror Target so `/Users/user/mini-pm-docs/팀공통/projects/policy` stays identical.
- Default mode is `create missing only`.
- Refresh existing files only when the user explicitly asks to refresh, update, or regenerate generated backfill notes.
- Before writing policy files, read the Contributor Guide and follow its current document requirements.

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

- exact target path exists at Primary Target path `policy/<category>/<source-basename>.md`
- the file is a generated backfill note tied to the same `done` basename
- the file is not a numbered curated spec like `01-...`, `02-...`

Never overwrite numbered core specs or category `README.md` unless the user explicitly asks for those files.

## Output Template

Use this section order for generated backfill notes:

1. YAML frontmatter required by the Contributor Guide
2. `# {feature title}`
3. `## 0. Quick Reference`
4. `## 1. Scenario Scope`
5. `## 2. Spec Index`
6. `## 3. Detailed Specs`
7. `## 4. Related Notes`

Use this frontmatter for every created or refreshed markdown file:

```yaml
---
title: "{feature title}"
owner: Jean.sjkim
last_updated: YYYY-MM-DD
name: "{existing name or feature title}"
status: "release"
category: "{category}"
wikiurl: "{primary source URL when available}"
---
```

If an existing file already has extra frontmatter fields, keep them unless they are clearly stale. Always ensure `title`, `owner`, and `last_updated` exist and update `last_updated` to the execution date when content changes.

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
- Follow the Contributor Guide language policy: every policy markdown should include Korean and Japanese content in one file.
- When creating or refreshing a target note, keep the original Korean/English content and add a Japanese `## 日本語訳` or `## 日本語要約` section so multinational teams can review the policy content.
- Do not leave a created or refreshed markdown without `title`, `owner`, `last_updated`, and Japanese coverage.
- Preserve `Release Analysis` as `-` unless the source policy archive already contains a confirmed value or the user explicitly asks to sync release-effect analysis into policy.

## Team Mirror Sync

After the Primary Target is updated and validated:

1. Replace `/Users/user/mini-pm-docs/팀공통/projects/policy` with a fresh copy of `/Users/user/mini-pf-commons/product/policy`.
2. Verify the mirror using `diff -qr /Users/user/mini-pf-commons/product/policy /Users/user/mini-pm-docs/팀공통/projects/policy`.
3. If `diff -qr` reports differences, stop and resolve before committing.
4. Stage only `팀공통/projects/policy` in the Team Mirror Repo; do not stage unrelated files such as `.obsidian/workspace.json`.

## Root Docs

When the sync creates or refreshes generated backfill notes, update:

- `/Users/user/mini-pf-commons/product/policy/README.md`
- `/Users/user/mini-pf-commons/product/policy/KEYWORD-INDEX.md`
- then mirror those root docs to `/Users/user/mini-pm-docs/팀공통/projects/policy/README.md`
- and `/Users/user/mini-pm-docs/팀공통/projects/policy/KEYWORD-INDEX.md`

For `KEYWORD-INDEX.md`:

- add or refresh lookup rows for each created or refreshed backfill note when stable aliases are available
- keep numbered core specs and release-note backfills distinguishable in separate sections
- build aliases from the note's `Keywords`, title, related core spec, and obvious release terms

## Git and Slack

If the sync created or refreshed any generated backfill notes:

- In the Primary Repo, stage only intentional `product/policy` sync files and commit with:

```bash
[policy] sync done MINI projects (+N)
```

- In the Team Mirror Repo, stage only `팀공통/projects/policy` and commit with:

```bash
[policy] mirror MINI spec knowledge (+N)
```

- Push each current branch only after confirming it is not behind its upstream. If a push is rejected because the remote has new commits, fetch and report the ahead/behind state; do not auto-rebase or merge unless the user asks.
- after a successful push, post a plain-text notice to Slack channel `C0AK2BBRAAD`

## Reporting

Report:

- how many files were created
- how many files were refreshed
- any skipped files and why
- whether root docs changed
- whether the Team Mirror Target was updated
- Primary Repo commit hash and push result
- Team Mirror Repo commit hash and push result
- Slack result
