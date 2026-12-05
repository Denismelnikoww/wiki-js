---
title: Analytics without creeping anybody out
description: What a tag can see here, and what it deliberately cannot.
published: true
date: '2026-12-05T18:59:58.969Z'
tags:
  - test
  - guide
  - community
editor: markdown
dateCreated: '2026-12-05T18:59:58.969Z'
---

# Analytics without creeping anybody out

A provider is turned on per site, and its snippet is served in the document rather than added by the
app afterwards. That matters for two reasons: several providers verify an installation by fetching
the page and looking for their code, and a tag that arrives after boot has already missed the page
load it exists to measure.

Two deliberate limits.

**The admin area gets no tag at all.** What happens there is the wiki being configured, not read, and
it has no business in a report about readers — still less in whatever a session-replay tool would
make of somebody typing a credential into an authentication strategy.

**Nothing here can be marked sensitive.** Every value is rendered into a document served to the
public, so a setting that had to be kept out of a browser could not be used by a provider anyway.

