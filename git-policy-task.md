# Git branch policy: Task approach
## Index:
- [Git branch policy: Task approach](#git-branch-policy-task-approach)
  - [Index:](#index)
  - [Requirements](#requirements)
  - [Protocol: Local to Dev](#protocol-local-to-dev)
  - [Protocol: Local to UAT](#protocol-local-to-uat)
  - [Protocol: Local to PROD](#protocol-local-to-prod)
  - [Protocol: Tasks that are related to each other](#protocol-tasks-that-are-related-to-each-other)
    - [Solution 01: Common subtask first](#solution-01-common-subtask-first)
    - [Solution 02: Join tasks](#solution-02-join-tasks)

## Requirements
- The term "sprint" refers to a period of development. In this document, this term does not imply the use of a specific methodology, but rather a period where a set of tasks are implemented and deployed.
- Merging into stable branches (`dev`, `uat`, `prod` or `main`), should be done via pull request (PR).
  - No conflict resolution allowed in PR.
- Branches:
  - `main`: Stable branch with the latest stable version of the project. The base for the development of new tasks.
  - `ENV`: Environment branch with the
  - `task/XXX`: Task branch for the development of task `XXX`.
  - `ENV/XXX`: Integration branch of task `XXX` in the environment `ENV`.
    - `dev/XXX`: for integration of task `XXX` in `dev` environment.
    - `uat/XXX`: for integration of task `XXX` in `uat` environment.
    - `prod/XXX`: for integration of task `XXX` in `prod` environment.
  - A task branch (`task/XXX`) will be the one containing the development logic of the task `XXX`.
  - Integration branches will only have integration logic (merge logic, conflict resolution, rebase, reset...).
    - No bugfixes, corrections, documentation or anything else should be done in integration branches.
    - "Just there for managing task between environments".
  - Every task branch should be independent from other task branches.
    - If they are not, see [Protocol: Tasks that are related to each other](#protocol-tasks-that-are-related-to-each-other).
- When sprint is over:
  - All `dev/XXX`, `uat/XXX` and `prod/XXX` branches are deleted.
  - All `task/XXX` branches that were not deployed are "moved" with latest `main`.
    - **TODO**: Make guide for this.

## Protocol: Local to Dev
Every task has its own branch. Each task is created based on the latest stable version of `main`.

Let's call each task by its ID. For example, `001`, `002`, `003`. Therefore, branch `task/XXX` will be the branch for the development of task `XXX`.

```mermaid
---
title: Create new tasks
---
gitGraph
  commit id: "v1"

  branch task/001
  branch task/002
  branch task/003
  checkout task/001
  commit id: "feat: 001"
  checkout task/003
  commit id: "feat: 003"
  checkout task/002
  commit id: "feat: 002"
  commit id: "bugfix: 002"
  commit id: "test: 002"
  checkout task/003
  commit id: "docs: 003"
```

When a task is stable in local environment, it can be prepared for `dev`. In order to do so, as there may be other tasks in progress at the same time, branch `dev/XXX` will manage the integration of task `XXX` in `dev` environment.

This branch will ensure that there are no conflicts with the `dev` branch, and it will allow testing that the task works with the logic already in that environment.


```mermaid
---
title: Prepare for dev
---
gitGraph
  commit id: "v1"
  branch dev

  branch task/001
  branch task/002
  branch task/003
  checkout task/001
  commit id: "001"
  checkout task/002
  commit id: "002"
  checkout task/003
  commit id: "003"

  checkout dev
  commit id: "...changes dev..."
  checkout task/001
  branch dev/001
  merge dev id: "test 001 with dev logic"
  checkout dev
```

Once `dev/XXX` is stable, it can be PR merged into `dev` while other tasks are still in progress.

```mermaid
---
title: PR to dev
---
gitGraph
  commit id: "v1"
  branch dev

  branch task/001
  branch task/002
  branch task/003
  checkout task/001
  commit id: "001"
  checkout task/002
  commit id: "002"
  checkout task/003
  commit id: "003"
  checkout task/001
  commit id: "testing 001"
  checkout task/003
  commit id: "testing 003"

  checkout dev
  commit id: "...changes dev..."
  checkout task/002
  branch dev/002
  merge dev id: "test 002 with dev logic"
  checkout dev
  merge dev/002 id: "merge dev/002"

  checkout task/003
  commit id: "docs 003"
```

This will be done for all tasks.

```mermaid
---
title: Prepare another task for dev
---
gitGraph
  commit id: "v1"
  branch dev

  branch task/001
  branch task/002
  branch task/003
  checkout task/001
  commit id: "001"
  checkout task/002
  commit id: "002"
  checkout task/003
  commit id: "003"
  checkout task/001
  commit id: "testing 001"
  checkout task/003
  commit id: "testing 003"

  checkout dev
  commit id: "...changes dev..."
  checkout task/002
  branch dev/002
  merge dev id: "test 002 with dev logic"
  checkout dev
  merge dev/002 id: "merge dev/002"

  checkout task/003
  commit id: "docs 003"

  checkout task/001
  branch dev/001
  merge dev id: "test 001 with dev logic"
```


```mermaid
---
title: PR to dev
---
gitGraph
  commit id: "v1"
  branch dev

  branch task/001
  branch task/002
  branch task/003
  checkout task/001
  commit id: "001"
  checkout task/002
  commit id: "002"
  checkout task/003
  commit id: "003"
  checkout task/001
  commit id: "testing 001"
  checkout task/003
  commit id: "testing 003"

  checkout dev
  commit id: "...changes dev..."
  checkout task/002
  branch dev/002
  merge dev id: "test 002 with dev logic"
  checkout dev
  merge dev/002 id: "merge dev/002"

  checkout task/003
  commit id: "docs 003"

  checkout task/001
  branch dev/001
  checkout dev/001
  merge dev id: "test 001 with dev logic"
  checkout dev
  merge dev/001 id: "merge dev/001"

```


```mermaid
---
title: PR to dev for all tasks
---
gitGraph
  commit id: "v1"
  branch dev

  branch task/001
  branch task/002
  branch task/003
  checkout task/001
  commit id: "001"
  checkout task/002
  commit id: "002"
  checkout task/003
  commit id: "003"
  checkout task/001
  commit id: "testing 001"
  checkout task/003
  commit id: "testing 003"

  checkout dev
  commit id: "...changes dev..."
  checkout task/002
  branch dev/002
  merge dev id: "test 002 with dev logic"
  checkout dev
  merge dev/002 id: "merge dev/002"

  checkout task/003
  commit id: "docs 003"

  checkout task/001
  branch dev/001
  checkout dev/001
  merge dev id: "test 001 with dev logic"
  checkout dev
  merge dev/001 id: "merge dev/001"

  checkout task/003
  branch dev/003
  checkout dev/003
  merge dev id: "test 003 with dev logic"
  checkout dev
  merge dev/003 id: "merge dev/003"

```

In the case of errors, fixes or corrections needed for task `XXX`, branch `task/XXX` will develop the change, while `dev/XXX` will continue to be used for the integration with `dev`.

In order to address an issue:
- Find the root cause. In this example, `task/001` has a bug that was found in tag `error`.
- Fix it in `task/XXX`.
- Merge the fix to `dev/XXX`.
- Merge `dev/XXX` to `dev`.

```mermaid
---
title: Task approach
---
gitGraph
  commit id: "v1"
  branch dev

  branch task/001
  checkout task/001
  commit id: "001"
  checkout task/001
  commit id: "testing 001"
  checkout task/001
  commit id: "docs 001"

  checkout dev
  commit id: "...changes dev 01..."
  checkout task/001
  branch dev/001
  merge dev id: "test 001 with dev logic"
  checkout dev
  merge dev/001 id: "merge dev/001"

  checkout dev
  commit id: "merge dev/002"
  commit id: "merge dev/003" tag: "error"

  checkout task/001
  commit id: "bugfix: 001"
  checkout dev/001
  merge task/001 id: "merge task/001 into dev/001"
  merge dev id: "test 001 with dev logic and bugfix"

  checkout dev
  merge dev/001 id: "merge dev/001 with bugfix"
```

**Note**: `dev/XXX` should not have conflicts at the time of the PR. Having merged against the latest commit in `dev` can not be mandatory if no conflicts exits

```mermaid
---
title: Task approach
---
gitGraph
  commit id: "v1"
  branch dev

  branch task/001
  checkout task/001
  commit id: "001"
  checkout task/001
  commit id: "testing 001"
  checkout task/001
  commit id: "docs 001"

  checkout dev
  commit id: "...changes dev 01..."
  checkout task/001
  branch dev/001
  merge dev id: "test 001 with dev logic"
  checkout dev
  merge dev/001 id: "merge dev/001"

  checkout dev
  commit id: "merge dev/002"
  commit id: "merge dev/003"

  checkout task/001
  commit id: "bugfix: 001"
  checkout dev/001
  merge task/001 id: "merge task/001 into dev/001"
  checkout dev
  commit id: "merge dev/004"
  checkout dev/001
  merge dev id: "test 001 with dev logic and bugfix"

  checkout dev
  commit id: "merge dev/005"
  merge dev/001 id: "merge dev/001 with bugfix"
```

## Protocol: Local to UAT

Once the protocol to `dev` has been fulfilled, task should be stable and ready for `uat`.

```mermaid
---
title: Prepare for uat
---
gitGraph
  branch uat
  branch dev
  checkout uat
  commit id: "...prev changes uat..."
  checkout dev
  commit id: "...prev changes dev..."
  checkout main
  commit id: "v1"

  branch task/001
  checkout task/001
  commit id: "001"

  checkout dev
  commit id: "...changes dev..."
  checkout task/001
  branch dev/001
  merge dev id: "test 001 with dev logic"
  checkout dev
  merge dev/001 id: "merge dev/001" tag: "001 OK"

  checkout uat
  commit id: "...changes uat..."
```

The protocol is the same as in `dev`. We create branch `uat/XXX` to manage the integration between `uat` and `task/XXX`. In the following example, dev/001 has been removed for visual clarity.

```mermaid
---
title: Prepare for dev
---
gitGraph
  branch uat
  branch dev
  checkout uat
  commit id: "...prev changes uat..."
  checkout dev
  commit id: "...prev changes dev..."
  checkout main
  commit id: "v1"

  branch task/001
  checkout task/001
  commit id: "001"

  checkout dev
  commit id: "...changes dev..."

  checkout task/001
  branch dev/001
  merge dev id: "test 001 with dev logic"
  checkout dev
  merge dev/001 id: "merge dev/001" tag: "001 OK"


  checkout uat
  commit id: "...changes uat..."

  checkout task/001
  branch uat/001
  merge uat id: "test 001 with uat logic"
  checkout uat
  merge uat/001 id: "merge uat/001"

  checkout dev
  commit id: "...more changes dev..."
```

If we hide the dev branch for clarity: Is the same as in `dev`!

```mermaid
---
title: uat
---
gitGraph
  branch uat
  branch dev
  checkout uat
  commit id: "...prev changes uat..."
  checkout dev
  commit id: "...prev changes dev..."
  checkout main
  commit id: "v1"

  branch task/001
  checkout task/001
  commit id: "001"

  checkout dev
  commit id: "...changes dev..."

  checkout task/001
  checkout dev
  commit id: "merge dev/001" tag: "001 OK"

  checkout uat
  commit id: "...changes uat..."

  checkout task/001
  branch uat/001
  merge uat id: "test 001 with uat logic"
  checkout uat
  merge uat/001 id: "merge uat/001"

  checkout dev
  commit id: "...more changes dev..."
```

```mermaid
---
title: uat
---
gitGraph
  branch uat
  branch dev
  checkout uat
  commit id: "...prev changes uat..."
  checkout dev
  commit id: "...prev changes dev..."
  checkout main
  commit id: "v1"

  branch task/001
  checkout task/001
  commit id: "001"

  checkout main
  branch task/002
  checkout task/002
  commit id: "002"

  checkout main
  branch task/003
  checkout task/003
  commit id: "003"

  checkout task/001
  checkout dev
  commit id: "merge dev/001" tag: "001 OK"

  checkout task/001
  branch uat/001
  merge uat id: "test 001 with uat logic"
  checkout uat
  merge uat/001 id: "merge uat/001"

  checkout task/002
  commit id: "tests: 002"

  checkout task/003
  commit id: "tests: 003"

  checkout dev
  commit id: "merge dev/002" tag: "002 OK"

  checkout task/002
  branch uat/002
  checkout uat/002
  merge uat id: "test 002 with uat logic"
  checkout uat
  merge uat/002 id: "merge uat/002"

  checkout task/003
  commit id: "docs: 003"

  checkout dev
  commit id: "merge dev/003 - bug" tag: "003 FAIL"
  checkout task/003
  commit id: "bugfix: 003"
  checkout dev
  commit id: "merge dev/003" tag: "003 OK"

  checkout task/003
  branch uat/003
  merge uat id: "test 003 with uat logic"
  checkout uat
  merge uat/003 id: "merge uat/003"

  checkout dev
  commit id: "...more changes dev..."
```

What if we find a bug in `uat`?
- If it is also in `dev`, the previous protocol must be followed until the bug is fixed. Then, repeat this protocol.

```mermaid
---
title: Prepare for dev
---
gitGraph
  branch uat
  branch dev
  checkout uat
  commit id: "...prev changes uat..."
  checkout dev
  commit id: "...prev changes dev..."
  checkout main
  commit id: "v1"

  branch task/001
  checkout task/001
  commit id: "001"

  checkout dev
  commit id: "...changes dev..."

  checkout task/001
  branch dev/001
  merge dev id: "test 001 with dev logic"
  checkout dev
  merge dev/001 id: "merge dev/001" tag: "001 hidden bug"

  checkout task/001
  branch uat/001
  merge uat id: "test 001 with uat logic"
  checkout uat
  merge uat/001 id: "merge uat/001" tag: "001 bug"

  checkout dev
  commit id: "...more changes dev..."

  checkout task/001
  commit id: "bugfix: 001"
  checkout dev/001
  merge task/001 id: "merge task/001 into dev/001"
  merge dev id: "test 001 with dev logic and bugfix"
  checkout dev
  merge dev/001 id: "merge dev/001 with bugfix" tag: "001 OK"

  checkout uat/001
  merge task/001 id: "merge task/001 into uat/001"

  checkout uat
  commit id: "...more changes uat..."

  checkout uat/001
  merge uat id: "test 001 with uat logic and bugfix"
  checkout uat
  merge uat/001 id: "merge uat/001 with bugfix" tag: "001 OK"

  checkout dev
  commit id: "...more changes dev 2..."
```
- If it is only in `uat`:
  - There is a hidden task that must be related to this task. Locate the root cause. Apply [Protocol: Tasks that are related to each other](#protocol-tasks-that-are-related-to-each-other).
  - Once the dependency issue has been resolved, follow the protocol from `dev`.
  - Keep in mind that the outcome of the [related tasks protocol](#protocol-tasks-that-are-related-to-each-other) is a single task that can be managed the same way as previously described.

## Protocol: Local to PROD

As you may imagine, the same logic described in the previous protocols apply to this one.

```mermaid
---
title: local to prod
---
gitGraph
  commit id: "v0"
  branch prd
  branch uat
  branch dev
  checkout uat
  commit id: "...prev changes uat..."
  checkout dev
  commit id: "...prev changes dev..."
  checkout prd
  commit id: "...prev changes prd..."
  checkout main
  merge prd id: "merge prd into main" tag: "v1"

  branch task/001
  checkout task/001
  commit id: "001"

  checkout task/001
  checkout dev
  commit id: "merge dev/001" tag: "001 OK"
  checkout uat
  commit id: "merge uat/001" tag: "001 OK"


  checkout task/001
  branch prd/001
  merge prd id: "test 001 with prd logic"
  checkout prd
  merge prd/001 id: "merge prd/001"

  checkout prd
  commit id: "release" tag: "v2"

  checkout dev
  commit id: "...more changes dev..."
  checkout uat
  commit id: "...more changes uat..."
```

However, there is a difference: This time, we are talking about a real production environment.

Once again, in theory this should not matter: All tasks will be tested in all environments before. In practice, nothing should be broken in production. And, when something breaks, it needs to be fixed as soon as possible.

Lets imagine that we have the following scenario:

```mermaid
---
title: prd deployment
---
gitGraph
  commit id: "v0"
  branch prd
  checkout prd
  commit id: "release v1"

  checkout main
  merge prd id: "v1" tag: "v1"

  checkout prd
  commit id: "merge prd/001"
  commit id: "..."
  commit id: "merge prd/042"
  commit id: "release v2"
```

Release v2 is deployed to production. We begin testing the new release and... There is a bug in `prod`. Not in `dev`, nor `uat`, production. That is a problem.

In this cases, it is essential to have a clear protocol for this:
- Catastrophic bug: This bug should be fixed as soon as possible, at any cost and there is no time to find a workaround.
  - Perform a rollback to the previous stable release (v1, in this case).
  - Ensure the rollback is stable in the environment.
  - Find the root cause and fix it.
  - Perform the release again.
- Critical bug: This bug should be fixed as soon as possible, but the release should still be deployed.
  - Find the root cause.
  - Create a [hotfix](#protocol-hotfix) to fix the bug.
  - Request permission to deploy the hotfix.
  - Deploy the hotfix.
  - Test and ensure that the release is now stable.
  - Stablish a plan for the next release to remove the hotfix.
- Minor bug: Detected while testing, not critical enough to act on it immediately.
- Non-critical bug: This bug should be fixed as soon as possible, but the release should still be deployed.
  - Register the bug as a task to be fixed.
  - Based on the priority, modify future releases accordingly to tackle this issue.

Once the environment is stable, we can restart the cycle.

```mermaid
---
title: prd deployment
---
gitGraph
  commit id: "v0"
  branch prd
  checkout prd
  commit id: "release v1"

  checkout main
  merge prd id: "v1" tag: "v1"

  checkout prd
  commit id: "merge prd/001"
  commit id: "..."
  commit id: "merge prd/042"
  commit id: "release v2"

  checkout main
  merge prd id: "v2" tag: "v2"

  checkout prd
```


Once the branch is deployed to production, the release cycle can restart. In that case, you can either flag that commit with a tag, or merge into `main`. People sometimes find this `prd` branch a bit verbose, but I believe it allows to differentiate between what goes into production and what is stable (Keep in mind [hotfixes](#protocol-hotfix)).


```mermaid
---
title: sprint cycle
---
gitGraph
  commit id: "v0"
  branch prd
  checkout prd
  commit id: "release v1"

  checkout main
  merge prd id: "v1" tag: "v1"

  checkout prd
  commit id: "merge prd/001"
  commit id: "..."
  commit id: "merge prd/042"
  commit id: "release v2"

  checkout main
  merge prd id: "v2" tag: "v2"

  checkout prd
  commit id: "...."
```

In this example, the actual commit deployed to production is `release v2`. `v2` is the representation of the stable state in a non environmental branch.

```mermaid
---
title: sprint cycle
---
gitGraph
  commit id: "v0" tag: "v0"
  commit id: "release v1" tag: "v1"
  commit id: "merge prd/001"
  commit id: "..."
  commit id: "merge prd/042"
  commit id: "release v2" tag: "v2"
  commit id: "...."
```

The alternative in this case would be to add the merge commit to the `main` branch directly, tagging the commits that became a stable version. The problem with this approach is that a poor tag management can lead to confusion for the team regarding what is stable and what is in progress.

## Protocol: Tasks that are related to each other

**Disclaimer**: Use this only when there is a real need to do this. This **should not** be standard practice.

In theory, each task should be independent from each other. In practice, it is not always the case.

Sometimes, some utility tool is developed in one task, and it allows a concurrent task to also make use of it.

```mermaid
---
title: Tasks that are related to each other
---
gitGraph
  commit id: "v1"
  branch task/001
  branch task/002

  checkout task/001
  commit id: "feat 001: utility tool"
  commit id: "001"

  checkout task/002
  commit id: "002: missing tool"
```

Sometimes, two tasks are implemented in the same period / sprint due to urgency.

```mermaid
---
title: Tasks that are related to each other
---
gitGraph
  commit id: "v1"
  branch task/001
  branch task/002
  checkout task/001
  commit id: "feat 001: frontend for X"

  checkout task/002
  commit id: "feat 002: backend for X"
```

The best approach should be to do everything possible to avoid this.
- If there is a common tool that will be developed, it can be created in a task first. Then, both tasks can be developed in parallel in a future time.

In theory, the only issue is that both tasks should be together while doing the testing. That way, the whole functionality can be tested together. In practice:
- There can, potentially, be conflicts between more than two tasks.
- A task may not promote to a higher branch due to pending testing (or any other reason), slowing down the related task(s).
- A task can be "forgotten" while merging into different stable branches. If `001` has something needed by `002`, but `002` is deployed first, the logic will break.
- A task was correctly added first, but a bug was found and the fix was not correctly propagated, slowing down the other task.

### Solution 01: Common subtask first

A branch is created with the common logic only.

```mermaid
---
title: Tasks that are related to each other
---
gitGraph
  commit id: "v1"
  branch task/001
  branch task/002

  checkout task/001
  commit id: "feat 001: utility tool" type: HIGHLIGHT
  branch task/001-002-tool

  checkout main
  commit id: "...changes..."

  checkout task/002
  commit id: "002: missing tool"

  checkout task/001
  commit id: "001"

  checkout task/001-002-tool
  merge main id: "...task added with protocol..."

  checkout main
  merge task/001-002-tool id: "v2 with tool"


  checkout task/002
  merge main id: "merge 002: now with tools"
  checkout task/001
  merge main id: "merge 001: now with tools"
```

Note: Alternatives to the merge after V2:
- Reset branches `task/001` and `task/002` to `main`. Work there will be discarded.
- Rebase both task branches to `main`. Work will be kept.
```mermaid
---
title: Tasks that are related to each other
---
gitGraph
  commit id: "v1"

  branch task/001-002-tool
  checkout task/001-002-tool
  commit id: "feat: utility tool" type: HIGHLIGHT

  checkout main
  commit id: "...changes..."

  checkout task/001-002-tool
  merge main id: "...task added with protocol..."

  checkout main
  merge task/001-002-tool id: "v2 with tool"

  branch task/001
  branch task/002

  checkout task/001
  commit id: "001"

  checkout task/002
  commit id: "002"
```

### Solution 02: Join tasks
As both need to exist together, they can not be split into different tasks. Therefore, they are the same task: just with different scopes on the same topic. In this cases, both task will join into a common task.

```mermaid
---
title: Tasks that are related to each other
---
gitGraph
  commit id: "v1"
  branch task/001
  branch feature/001-002
  branch task/002

  checkout task/001
  commit id: "feat 001: frontend"

  checkout task/002
  commit id: "feat 002: backend"

  checkout main
  commit id: "...changes..."

  checkout feature/001-002
  merge task/001 id: "merge task/001"
  merge task/002 id: "merge task/002"
```

From that point on, this new branch will be managed as a task branch following the same protocol.

```mermaid
---
title: Tasks that are related to each other
---
gitGraph
  commit id: "v1"

  branch dev
  checkout dev
  commit id: "...changes dev..."

  checkout main
  branch task/001
  branch feature/001-002
  branch task/002

  checkout task/001
  commit id: "feat 001: frontend"

  checkout task/002
  commit id: "feat 002: backend"

  checkout feature/001-002
  merge task/001 id: "merge task/001"
  merge task/002 id: "merge task/002" type: HIGHLIGHT

  branch dev-feature/001-002
  checkout dev-feature/001-002
  merge dev id: "test with dev logic"

  checkout dev
  merge dev-feature/001-002 id: "merge dev-feature/001-002"
  commit id: "..."
```

**Note**: This is what people may call "Epics" or "Features". The idea is the same: group multiple tasks into a single deliverable, such that the whole unit can have independence.
<<<<<<< Updated upstream
=======

## Protocol: Hotfix


```mermaid
---
title: prd deployment
---
gitGraph
  commit id: "v0"
  branch prd
  checkout prd
  commit id: "release v1"

  checkout main
  merge prd id: "v1" tag: "v1"

  branch uat

  checkout uat
  commit id: "merge uat/001"
  commit id: "... "
  commit id: "merge uat/042"
  checkout prd
  commit id: "merge prd/001"
  commit id: "..."
  commit id: "merge prd/042"
  commit id: "release v2"

  checkout main
  merge prd id: "v2" tag: "v2"

  checkout prd
```

>>>>>>> Stashed changes
