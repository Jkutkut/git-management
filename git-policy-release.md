```mermaid
---
title: Release approach
---
gitGraph
    commit id: "v1.0" tag: "v1.0"
    branch develop
    checkout develop
    commit id: "...changes 1..."
    branch feature/12345-new-page
    checkout feature/12345-new-page
    commit id: "feature: page created"

    checkout develop
    commit id: "...changes 2..."
    branch feature/4321-new-site
    checkout develop

    checkout feature/4321-new-site
    commit id: "feature: site created"
    commit id: "bugfix: site updated"
    checkout develop
    merge feature/4321-new-site id: "merge feature/4321-new-site"
    merge feature/12345-new-page id: "merge feature/12345-new-page"

    commit id: "...changes 3..."
    branch feature/32322-other-task
    checkout feature/32322-other-task
    commit id: "feature: other task created"
    checkout develop
    merge feature/32322-other-task
    commit id: "...changes 4..."

    checkout main
    branch release/v1.1
    merge feature/4321-new-site id: "merge feature/4321-new-site to release/v1.1"
    merge feature/32322-other-task id: "merge feature/32322-other-task to release/v1.1"

    checkout main
    merge release/v1.1 id: "v1.1" tag: "v1.1"

    checkout develop
    merge main id: "v1.1 in develop"
```
