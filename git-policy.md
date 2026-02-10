## Task approach

### Requirements
- PRs to dev, uat, prod
  - No conflict resolution allowed in PR.
- When sprint is over:
  - All `dev/XXX`, `uat/XXX` and `prod/XXX` branches are deleted?
  - All `task/XXX` branches are rebased - merged with latest `main`.

### Protocol: Local to Dev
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
