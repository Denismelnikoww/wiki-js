---
title: 3.0 beta, and what changed
description: Still no upgrade path, but the schema has stopped moving under us.
published: true
date: '2026-12-05T18:59:58.432Z'
tags:
  - test
  - release
editor: markdown
dateCreated: '2026-12-05T18:59:58.432Z'
---

# 3.0 beta, and what changed

The schema is stable enough that migrations are now written rather than regenerated, which is the
real difference between the alpha and this.

## Added since the alpha

- Storage targets, with disk and git both working
- Comments, both built in and through a provider
- The audit log, and a retention setting behind it

## Changed

- Page rules are resolved per path rather than per site
- The render is stored with the page rather than produced on read

Still no upgrade path from 2.x. That is not an oversight; it is the trade that made the rest of this
possible.

