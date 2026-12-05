---
title: Search
description: What is indexed, and when.
published: true
date: '2026-12-05T18:59:57.834Z'
tags:
  - test
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:57.834Z'
---

# Search

A page is indexed from its rendered HTML rather than its source, which is why a block's output is
searchable and its `::block-name` line is not.

1. The page is saved.
2. Its render is reduced to plain search text.
3. The row is written to the index.

::block-index{path="sample/reference" columns="1" showIcons="true"}
::

## See also

- [Permissions](/sample/guides/advanced/permissions)
- [API Reference](/sample/reference/api)
- [Back to the sample home](/sample/home)

