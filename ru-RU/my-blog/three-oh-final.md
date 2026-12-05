---
title: 3.0 is here
description: Two years, one rewrite, and a version number that finally means something.
published: true
date: '2026-12-05T18:59:58.767Z'
tags:
  - test
  - release
editor: markdown
dateCreated: '2026-12-05T18:59:58.767Z'
---

# 3.0 is here

Stable, documented, and safe to point at something you care about — which is more than any previous
post on this blog has been able to say.

## The short version

- A page stores the HTML its editor produced, sanitized against what its author may embed
- Content can live in the database, on disk, in git, or in an object store, at the same time
- Permissions are two systems that no longer pretend to be one
- Everything is REST, and browsable at `/_api`

## The honest version

There is still no automated upgrade from 2.x. Exporting content and importing it is the path, and it
is a real afternoon of work for a large wiki. We would rather say so than ship a migration that half
works.

