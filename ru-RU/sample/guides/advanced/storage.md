---
title: Storage Targets
description: Where a page goes when it is saved.
published: true
date: '2026-12-05T18:59:57.769Z'
tags:
  - test
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:57.769Z'
---

# Storage Targets

Content is **written** to every target that claims it, and **read** from one. Those are two separate
questions with two separate answers.

::block-diagram{caption="One upload, several destinations"}
```mermaid
flowchart LR
  U[Upload] --> S{Which targets claim this type?}
  S --> DB[(Database)]
  S --> D[Disk]
  S --> G[Git]
  DB --> R[Served to readers]
```
::

## The targets that ship

| Key     | What it is                                        |
| ------- | ------------------------------------------------- |
| `db`    | Bytes in the asset's own row. Always on.          |
| `disk`  | The wiki's tree as files                          |
| `git`   | That same tree, with history and a remote         |
| `s3`    | S3, and anything speaking its API                 |
| `azure` | Azure Blob Storage                                |
| `gcs`   | Google Cloud Storage                              |
| `sftp`  | The tree on another host. A copy, never a source. |

> [!CAUTION]
> A pull from a git remote is authoritative, and that includes deletions. Push access to the remote
> is effectively write access to the wiki.

## See also

- [Configuration](/sample/guides/getting-started/configuration)
- [Search](/sample/guides/advanced/search)
- [Back to the sample home](/sample/home)

