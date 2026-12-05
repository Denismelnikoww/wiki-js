---
title: Tables
description: >-
  Column alignment, inline formatting inside cells, and a table wide enough to
  scroll.
published: true
date: '2026-12-05T18:59:56.993Z'
tags:
  - test
  - formatting
editor: markdown
dateCreated: '2026-12-05T18:59:56.993Z'
---

# Tables

## Alignment

| Left        |   Centered   |         Right |
| :---------- | :----------: | ------------: |
| `markdown`  |   Default    |            42 |
| `html`      |   WYSIWYG    |         1,024 |
| `asciidoc`  |   Optional   |             7 |

## Formatting inside cells

| Setting              | Default   | What it does                                        |
| -------------------- | --------- | --------------------------------------------------- |
| **`sitePrefix`**     | `false`   | Files the tree under a folder named after the site   |
| **`localePrefix`**   | `true`    | Brackets the tree by locale                          |
| **`largeThreshold`** | `10 MB`   | The size at which a file becomes *large*             |

## A wide one

A table wider than the page scrolls inside its own box rather than stretching it.

| Target | Reads | Writes | Presigns | History | Notes                                     |
| ------ | :---: | :----: | :------: | :-----: | ----------------------------------------- |
| `db`   |  yes  |  yes   |    no    |   no    | Always on, cannot be turned off           |
| `disk` |  yes  |  yes   |    no    |   no    | The wiki's tree as files on a filesystem  |
| `git`  |  yes  |  yes   |    no    |   yes   | The same tree, committed and synced       |
| `s3`   |  yes  |  yes   |   yes    |   no    | S3 and anything speaking its API          |
| `azure`|  yes  |  yes   |   yes    |   no    | Azure Blob Storage                        |
| `gcs`  |  yes  |  yes   |   yes    |   no    | Google Cloud Storage                      |
| `sftp` |  yes  |  yes   |    no    |   no    | A copy, never a delivery source           |

## See also

- [Code Blocks](/sample/formatting/code)
- [Storage Targets](/sample/guides/advanced/storage)
- [Back to the sample home](/sample/home)

