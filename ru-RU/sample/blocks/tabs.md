---
title: Tabs
description: Content split across tabbed panels.
published: true
date: '2026-12-05T18:59:57.204Z'
tags:
  - test
  - blocks
editor: markdown
dateCreated: '2026-12-05T18:59:57.204Z'
---

# Tabs

A set of tabs is fenced with three colons, because the panels inside it are blocks of their own.

:::block-tabs
::block-tab{label="npm"}
Install the dependencies from the workspace directory:

```bash
npm install
```
::

::block-tab{label="Docker"}
Or build the production image:

```bash
docker build -f dev/build/Dockerfile -t wikijs .
```
::

::block-tab{label="From source"}
Node 26 runs the backend's TypeScript directly, so there is no build step:

```bash
node backend
```
::
:::

## Tabs with icons

:::block-tabs
::block-tab{label="Linux" icon="mdi:linux"}
Everything the wiki needs is in the package manager.
::

::block-tab{label="macOS" icon="mdi:apple"}
Homebrew has Node and PostgreSQL.
::

::block-tab{label="Windows" icon="mdi:microsoft-windows"}
Use the installers, or WSL.
::
:::

## See also

- [Diagrams](/sample/blocks/diagrams)
- [Back to the sample home](/sample/home)

