---
title: An accessibility pass over the editor
description: Keyboard traps, unlabelled controls, and one very confident toolbar.
published: true
date: '2026-12-05T18:59:58.631Z'
tags:
  - test
  - design
editor: markdown
dateCreated: '2026-12-05T18:59:58.631Z'
---

# An accessibility pass over the editor

We went through the editor with a keyboard and nothing else for a day. The findings were not subtle.

- The formatting toolbar was fourteen buttons with icons and no accessible names. To a screen reader
  it was fourteen buttons called "button".
- Tab order went from the title field into the preview pane and back out of the document entirely,
  skipping the thing you were meant to be typing in.
- The unsaved-changes dialog could be opened by keyboard and closed by nothing.

All fixed, none of them hard. The uncomfortable part is that every one of these would have been
caught by trying it once, at any point in the preceding two years.

