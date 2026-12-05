---
title: Shaving a second off every page load
description: Most of it was one query, and it was not the one anybody suspected.
published: true
date: '2026-12-05T18:59:58.567Z'
tags:
  - test
  - performance
editor: markdown
dateCreated: '2026-12-05T18:59:58.567Z'
---

# Shaving a second off every page load

The page itself was fast. The *document* was slow, and it took an embarrassing amount of profiling to
see the difference.

Every request was resolving the site's navigation tree, and the navigation tree was being rebuilt
from the page table each time rather than read from the cache it was supposedly in. The cache key
included a timestamp. It never hit. Not once, in about fourteen months.

```diff
- const key = `nav:${siteId}:${Date.now()}`
+ const key = `nav:${siteId}`
```

Nine hundred milliseconds, on every page, for over a year. The fix is one line and the lesson is
about instrumenting cache hit rates, which we now do.

