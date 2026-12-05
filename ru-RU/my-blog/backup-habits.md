---
title: Backup habits for small teams
description: A backup you have not restored from is a hypothesis.
published: true
date: '2026-12-05T18:59:58.700Z'
tags:
  - test
  - guide
  - tips
editor: markdown
dateCreated: '2026-12-05T18:59:58.700Z'
---

# Backup habits for small teams

Three things, in order of how often they are skipped.

**Back up the database and the data path together.** The database holds the pages; the data path
holds uploaded files and, if you use the git target, a working copy. Either one alone restores to a
wiki with holes in it.

**Restore one, on purpose, into somewhere else.** Quarterly is plenty. The point is not to check the
backup is valid — it is to find out how long a restore takes before the day you need to know.

**Write down where the backups are.** Not in the wiki.

> [!CAUTION]
> That last one is not a joke. We have watched a team lose an afternoon to credentials stored in the
> system they were trying to bring back.

