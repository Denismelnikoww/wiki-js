---
title: Watching a wiki with Prometheus
description: One endpoint, two registries, and a path you can move.
published: true
date: '2026-12-05T18:59:59.066Z'
tags:
  - test
  - performance
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:59.066Z'
---

# Watching a wiki with Prometheus

The metrics endpoint is off by default and its path is a setting, which is why it is a hook rather
than a route — a route table is fixed at boot and this is not.

Two kinds of number come out of it.

**Runtime metrics** are this process: memory, event loop lag, garbage collection. In a cluster a
scrape lands on whichever instance answered, which is what the `instance` label is for.

**Wiki metrics** are the whole installation: pages, users, comments, assets. They are database counts
built fresh per scrape, so they cost about a dozen queries — which is why they are off unless you ask
for them.

Anonymous access is decided per address class. Local, private and external are three separate
answers, and anything that is not an IP address counts as external.

