---
title: Configuration
description: Where settings live, and which of them are files.
published: true
date: '2026-12-05T18:59:57.539Z'
tags:
  - test
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:57.539Z'
---

# Configuration

Settings come from three places, merged in this order:

1. `base.yml` — the defaults for every key, which defines the shape.
2. `config.yml` — what this instance overrides, and the only one an operator edits.
3. The `settings` table — everything the admin area writes.

::block-infobox{name="config.yml"}
```yaml
Read at: boot
Also read by: the frontend dev server
Holds: port, database, data path
Never holds: anything the admin area can change
```
::

## What belongs where

A value an operator sets before the wiki starts belongs in `config.yml`. A value an administrator
changes while it is running belongs in the database, because changing it must not need a restart.

> [!WARNING]
> `base.yml` is not a user-facing config. It defines the shape of what the other two merge into.

## Next

- [Your First Page](/sample/guides/getting-started/first-page)
- [Storage Targets](/sample/guides/advanced/storage)
- [Back to the sample home](/sample/home)

