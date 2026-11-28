---
troy-doc: "rules"
lang: "en"
version: "1.0"
updated: "2026-11-28"
status: "Seeded by troy-init from troy-mode."
mirror: "rules.zh-CN.md"
---

# setup rules

## 1. Rule types

- **Hard** blocks the merge.
- **Soft** allows the PR when its description gives a reason.
- **Review** is checked by a role.
- **Process** is followed by troy-mode itself.

## 2. Rules

| ID | Rule | Type | Enforced by | Scope | Since |
| --- | --- | --- | --- | --- | --- |
| R01 | Each PR has exactly one commit, and its subject line equals the PR title. Review fixes amend that commit, or the PR is squash-merged. | Hard | CI | troy-mode | 2026-11-28 |
| R02 | Each PR holds one stage's output only: documents, source, or tests. | Hard | CI | troy-mode | 2026-11-28 |
| R03 | A source PR changes at most 500 lines (added plus deleted, not counting lock files or generated files) in at most 5 files. Test PRs have no limit. A PR that only splits a file may pass the limit and says so. | Soft | CI | troy-mode | 2026-11-28 |
| R04 | A function body has at most 50 lines, not counting comments, doc comments, or blank lines. A complex external interface calls single-purpose internal functions. | Hard | Lint | troy-mode | 2026-11-28 |
| R05 | Doc comments follow Google style. Code comments are in English only. | Hard | Lint | troy-mode | 2026-11-28 |
| R06 | A source file has at most 500 lines in total, comments included. Larger files are split. | Soft | Lint | troy-mode | 2026-11-28 |
| R07 | Modules depend on each other only in the directions the architecture allows, only through external interfaces, and never in a cycle. | Hard | Dependency checker | troy-mode | 2026-11-28 |
| R08 | The Developer never edits test files. | Hard | Hook and CI | troy-mode | 2026-11-28 |
| R09 | Every new test in a test PR fails against the mock. | Hard | CI | troy-mode | 2026-11-28 |
| R10 | Every test is tagged with its case ID or bug ID: the test's own name starts with it, for example `test_f04_t07_writes_header`. Tests of features not yet accepted and of bugs not yet fixed count as expected failures. Every other test must pass. | Hard | Test runner config and CI | troy-mode | 2026-11-28 |
| R11 | In an implementation PR, the changed code has at least 90% line coverage and 80% branch coverage. 95% is a target, not a gate. An excluded line needs a written reason and the Test Manager's approval. | Hard | CI | troy-mode | 2026-11-28 |
| R12 | English documents are the source of truth. A PR that changes an English document also updates its Chinese mirror. The mirror's header names the English version it matches. | Hard | CI | troy-mode | 2026-11-28 |
| R13 | A status label says how far a feature really goes, for example "passes tests on main" versus "usable on Troy's devices". | Review | Product Manager | troy-mode | 2026-11-28 |
| R14 | Only interfaces with a performance target get performance tests. They run on a fixed machine, with a margin, against the previous baseline. | Review | Test Manager | troy-mode | 2026-11-28 |
| R15 | Every fixed bug keeps its reproduction test. | Review | Test Manager | troy-mode | 2026-11-28 |
| R16 | A new third-party dependency needs the Architect's approval. | Review | Architect. CI flags every change to dependency files. | troy-mode | 2026-11-28 |
| R17 | At 3 review rounds without agreement, the Architect, or the Product Manager when the loop is the Architect's own review, rules and records the reason in the PR. Troy can overturn the ruling. | Process | troy-mode | troy-mode | 2026-11-28 |
| R18 | Troy approves PR 1 and PR 2 of the first features, in chat or by merging them. After an approval in chat, Claude merges them. Claude merges every other PR once its checks and reviews pass. Troy decides when Claude merges everything. With spot checks on, Claude also merges PR 1 and PR 2 of later features, except a risky one. | Process | troy-mode | troy-mode | 2026-11-28 |
| R19 | Commits use the email in Troy's global CLAUDE.md. Commit messages, PR titles and descriptions, PR comments and reviews, issues, and release notes carry no Claude attribution and do not mention Claude or Anthropic at all, unless `.troy-mode/config.toml` sets the attribution mode to `trailers`. Text for GitHub is checked before it is posted, because GitHub keeps the history of every edit. | Hard | Hook and CI. Only the hook checks comments, reviews, issues, and release notes, before they are posted. | troy-mode | 2026-11-28 |
| R20 | A merged document or PR description holds no template markers or template guidance. | Hard | CI | troy-mode | 2026-11-28 |
| R21 | Every change reaches `main` through a PR from its own branch. Never commit on `main`, push `main`, or open a PR from `main`. | Hard | Hook, and a branch rule on `main` that troy-init adds where GitHub allows it (a public repository, or a paid plan): changes only through PRs, no force pushes, no deletion | troy-mode | 2026-11-28 |
| R22 | The description of every interface design, test plan, requirements, and architecture PR opens with a summary for Troy, in Chinese and then English: what changes for Troy, each point Troy decides with a recommendation, and the risks. Each language has at most 2,000 characters (`[summary] max_chars` in `.troy-mode/config.toml`) and holds no internal IDs. | Hard | CI | troy-mode | 2026-11-28 |
| R23 | In a command that troy-mode runs, Python never reads its program from standard input: no `python -`, no `python -i`, and no `python` without a script, `-c`, or `-m`, whatever feeds standard input (a heredoc, a pipe, `/dev/null`, or nothing). Such a run can hang at Python's interactive prompt. Write the script to a file in the scratchpad and run that file with the project's Python. | Hard | Hook (refuses the command before it starts) | troy-mode | 2026-11-28 |
| R24 | A PR merges only when its branch holds the latest `origin/main` and its checks passed on that head commit. When `main` has moved since the push, troy-mode rebases, pushes, and waits for the checks again, so two PRs that pass alone never break `main` together. | Process | troy-mode | troy-mode | 2026-11-28 |

## 3. Change log

| Version | Date | Change |
| --- | --- | --- |
| 1.0 | 2026-11-28 | Seeded with R01 to R24 from troy-mode. |
