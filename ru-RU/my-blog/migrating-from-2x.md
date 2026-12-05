---
title: Migrating from 2.x
description: Export, import, fix the links. In that order, and no shortcuts.
published: true
date: '2026-12-05T18:59:58.800Z'
tags:
  - test
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:58.800Z'
---

# Migrating from 2.x

There is no in-place upgrade. What follows is the path that works.

1. **Export from 2.x to disk.** The storage module writes your pages as markdown files with front
   matter, laid out by locale and folder.
2. **Stand up 3.0 empty**, on its own database. Do not point it at the old one.
3. **Configure a disk target** at the folder you exported to, then run **Import Everything**.
4. **Fix what moved.** Users, groups and permissions do not come across — the models are different
   enough that a translation would be a guess.

Budget an afternoon for a few hundred pages, and do it twice: once to find out what breaks, and once
for real.

