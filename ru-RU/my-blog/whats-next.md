---
title: What's next
description: Three things being worked on, and one that is not.
published: true
date: '2026-12-05T18:59:59.100Z'
tags:
  - test
  - announcement
editor: markdown
dateCreated: '2026-12-05T18:59:59.100Z'
---

# What's next

**A moderation queue for comments.** The column is already there; what is missing is the screen and
the decision about who may see it.

**Better conflict handling on the git target.** A pull is authoritative today, which is correct and
occasionally brutal. There is room for a middle answer.

**Real-time collaborative editing**, which is further off than anybody wants and involves rather more
than turning on a library.

And one thing that is not being worked on: server-side rendering. A page's HTML is already a string
in the database, produced once when it was saved. Rendering it again on the server would solve a
problem this schema does not have.

