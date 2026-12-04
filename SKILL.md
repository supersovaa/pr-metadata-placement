---
name: pr-metadata-placement
description: Use when writing or reviewing repository documentation, PR descriptions, or PR comments, including updates about CI.
---

# PR Metadata Placement

For each statement being written or reviewed, choose its record by what it describes: a durable project fact or obligation, coordination for one PR, or the status and results of a CI run.

## 呼び出し経路

| 大分類 | 詳細分類 |
| --- | --- |
| 文書の作成・改訂 | リポジトリ文書に判断や検証義務を記録する |
| 運用・保守 | PR の本文やコメントを更新する |
| レビュー | PR をレビューする |
| レビュー | リポジトリ文書をレビューする |

## Core rule

Choose the authoritative record by what the information describes:

- **Repository canon:** accepted requirements and design, implementation and test plans, durable task-to-task dependencies, required verification and reproducible work evidence, standing workflow rules (including CI acceptance criteria), and project work tracked by an established handoff process.
- **CI runs and checks:** execution status, individual job conclusions, diagnostic logs, and rerun outcomes for the checked commit.
- **PR body:** references to other PRs, prerequisite merges, intended integration order, current review or merge waits, active blockers, and the current coordination status of that PR, with links to CI checks when relevant.
- **PR comments:** dated progress, status transitions, review discussion, and coordination history. Maintain the current status summary in the PR body.

Record a cross-PR prerequisite in the body of the PR that depends on it. Link the prerequisite PR and describe the condition for proceeding.

## Apply during writing and review

1. Determine whether each statement describes a durable project fact or obligation, the outcome of a particular CI execution, or coordination for a specific PR.
2. Put project decisions, required checks, reproducible verification facts, and outstanding work in their canonical records; use the owning CI checks for run-specific pass/fail and the affected PR for coordination.
3. When repository prose includes a CI run or check outcome or uses that outcome to justify a completion claim, retain the underlying implementation facts, verification requirements, and observed reproducible evidence. Keep commit identifiers and evidence or artifact links when they support those facts; refer to the CI run for the job outcome and to the affected PR for integration status.
4. When PR-specific coordination appears in a repository document, transfer that coordination to the relevant PR while preserving independently relevant project facts in the canon.
5. Update the PR body when a coordination condition changes; use comments for the progression and discussion when useful.
6. During review, verify that repository statements remain anchored to the version and evidence they describe, while current CI outcomes and PR status are obtained from their own records. Confirm that changed records follow the same placement boundary.

For example, an implementation handoff obligation recorded by a design workflow belongs in the design canon even while outstanding. A wait for another PR to merge belongs in the waiting PR's body.

## Responsibility boundary

This skill determines where information is recorded. CI run records retain results and logs; the existing requirements, design, planning, review, branching, and merge workflows determine the underlying obligations and acceptance conditions.

This skill targets repositories maintained by a single user working with an AI agent.
