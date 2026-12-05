---
title: Diagrams
description: Mermaid and Kroki, rendered in the page.
published: true
date: '2026-12-05T18:59:57.253Z'
tags:
  - test
  - blocks
editor: markdown
dateCreated: '2026-12-05T18:59:57.253Z'
---

# Diagrams

## Mermaid

::block-diagram{caption="What happens when somebody registers" align="center"}
```mermaid
flowchart TD
  A[Register form] --> B{Email validation on?}
  B -->|No| C[Signed in straight away]
  B -->|Yes| D[Account created unverified]
  D --> E[Confirmation email sent]
  E --> F[Reader presses Confirm]
  F --> G[Account verified]
  G --> H[Sign in]
```
::

## A sequence

::block-diagram{caption="A password reset, end to end"}
```mermaid
sequenceDiagram
  participant R as Reader
  participant W as Wiki
  participant M as Mail server
  R->>W: I forgot my password
  W->>M: Send a reset link
  W-->>R: Check your email
  M-->>R: Reset link
  R->>W: Here is my new password
  W-->>R: Done, sign in
```
::

## Kroki

::block-kroki{type="graphviz" caption="A tiny graph"}
```kroki
digraph G {
  rankdir=LR
  Pages -> Tree
  Pages -> Storage
  Storage -> Disk
  Storage -> Git
}
```
::

## See also

- [Mathematics](/sample/blocks/math)
- [Code Blocks](/sample/formatting/code)
- [Back to the sample home](/sample/home)

