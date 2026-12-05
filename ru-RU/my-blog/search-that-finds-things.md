---
title: Making search that actually finds things
description: Ranking is the easy half. Knowing what a reader may see is the other one.
published: true
date: '2026-12-05T18:59:58.366Z'
tags:
  - test
  - design
  - performance
editor: markdown
dateCreated: '2026-12-05T18:59:58.366Z'
---

# Making search that actually finds things

Full-text search over a few thousand pages is a solved problem. Postgres will do it, it will do it
quickly, and the ranking will be good enough that nobody complains.

The part that is not solved by the database is **permissions**. Which pages a given reader may open
is decided by rules that match on path, locale and tags, resolved one page at a time — which is not
something you can express as a `WHERE` clause. So the choice is either to filter after reading, or
to leak the existence of pages somebody was never told about.

We filter after reading. It costs more, and it is the only answer that is actually correct.

