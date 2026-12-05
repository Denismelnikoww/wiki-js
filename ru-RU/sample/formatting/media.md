---
title: Links, Images and Footnotes
description: How a page points at another page, at a file, and at a note of its own.
published: true
date: '2026-12-05T18:59:57.157Z'
tags:
  - test
  - formatting
editor: markdown
dateCreated: '2026-12-05T18:59:57.157Z'
---

# Links, Images and Footnotes

## Links within the wiki

An absolute path addresses a page from the site root: [the glossary](/sample/reference/glossary),
[the permissions guide](/sample/guides/advanced/permissions), or
[three folders down](/sample/guides/getting-started/first-page).

A link can also carry a fragment, to land on a heading: [straight to the tables](/sample/formatting/tables#a-wide-one).

## Links that leave

[The Wiki.js website](https://js.wiki) is marked as external by the renderer, because it resolves to
a different origin than the page it is written on.

## Images

An image is addressed the way a file beside the page would be, and resolved at render time — so the
source stays readable if the page is ever exported to a repository.

![The wiki's own logo](/_assets/logo-wikijs.svg =120x)

## Footnotes

The storage system writes to every target that claims a content type[^write] and reads from exactly
one[^read].

[^write]: An upload goes to all of them; a write that fails anywhere fails the upload.
[^read]: `assetDelivery.servedTypes` names it, at most one target per type.

## See also

- [Index and Include](/sample/blocks/navigation)
- [Back to the sample home](/sample/home)

