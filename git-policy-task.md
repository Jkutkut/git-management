# Git branch policy: Task approach
## Index:
- [Git branch policy: Task approach](#git-branch-policy-task-approach)
  - [Index:](#index)
  - [Requirements](#requirements)
  - [Protocol: Local to Dev](#protocol-local-to-dev)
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
