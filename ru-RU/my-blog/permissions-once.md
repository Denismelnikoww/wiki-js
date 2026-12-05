---
title: Permissions, explained once
description: Two kinds, granted separately, checked in different places.
published: true
date: '2026-12-05T18:59:58.400Z'
tags:
  - test
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:58.400Z'
---

# Permissions, explained once

There are two kinds, and almost every confusion about this comes from treating them as one.

**Global permissions** are held across the whole site and are bound to no path. `read:users`,
`manage:sites`, `access:admin` — these say what somebody may do to the wiki as an installation.

**Page rule permissions** are bound to paths. `read:pages`, `write:pages`, `manage:comments` — these
say what somebody may do at a place in the tree, and a group grants them through rules that match
paths and tags.

> [!IMPORTANT]
> Nothing is granted by default, and where several rules match, the most specific one wins. A rule
> over `/guides` does not quietly extend to `/guides-archive`.

The practical consequence: if a permission has a path in the question, it is a page rule, and no
amount of adding global permissions will produce it.

