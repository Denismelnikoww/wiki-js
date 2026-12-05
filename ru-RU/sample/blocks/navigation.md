---
title: Index and Include
description: Listing the pages under a folder, and pulling one page into another.
published: true
date: '2026-12-05T18:59:57.455Z'
tags:
  - test
  - blocks
editor: markdown
dateCreated: '2026-12-05T18:59:57.455Z'
---

# Index and Include

## An index of a folder

Everything filed under the guides, two levels deep:

::block-index{path="sample/guides" depth="2" columns="2" showIcons="true"}
::

## An index by tag

Every page in this sample set carries the `test` tag, which is also what the purge action looks for:

::block-index{tags="blocks" limit="10" orderBy="title"}
::

## Including another page

The glossary, rendered inside this one:

::block-include{path="sample/reference/glossary" showTitle="true"}
::

## See also

- [Links, Images and Footnotes](/sample/formatting/media)
- [Back to the sample home](/sample/home)

