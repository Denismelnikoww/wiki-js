---
title: A deep dive into content blocks
description: Web components in a page, and why they are not plugins.
published: true
date: '2026-12-05T18:59:58.916Z'
tags:
  - test
  - guide
  - design
editor: markdown
dateCreated: '2026-12-05T18:59:58.916Z'
---

# A deep dive into content blocks

A block is a web component you can put in a page. Tabs, diagrams, a map, a set of steps — things
markdown has no syntax for and never will.

They are deliberately **not** plugins. A block cannot read the wiki's data, call its API or know who
is reading; it gets its attributes and its slotted content and draws something. That boundary is why
a block can be added without a security review of what it might reach.

```
::block-steps
1. Write the block
2. Build it
3. Reference it in a page
::
```

Nothing is fetched until a block's tag actually appears in a page, so a block nobody uses costs a
reader nothing at all.

