---
title: Where your content actually lives
description: Written to every target that claims it, read from exactly one.
published: true
date: '2026-12-05T18:59:58.499Z'
tags:
  - test
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:58.499Z'
---

# Where your content actually lives

A storage target is somewhere a site keeps its content: the database, a folder on disk, a git
repository, an object store. A site can have several at once, and this is where people trip.

**Writing and reading are two separate questions.**

- An upload goes to *every* target configured to hold that kind of content. All of them, or the
  upload fails.
- A reader's request is answered from *one* — the target nominated for that content type, and the
  database if nobody is nominated.

Which means enabling a target does not move anything. It changes where the next upload goes, and a
target switched on today holds nothing that was uploaded yesterday.

