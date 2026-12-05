---
title: Dark mode, and why it took a while
description: Two themes is not one theme with the colours swapped.
published: true
date: '2026-12-05T18:59:58.332Z'
tags:
  - test
  - design
editor: markdown
dateCreated: '2026-12-05T18:59:58.332Z'
---

# Dark mode, and why it took a while

The naive version took an afternoon: invert the greys, lighten the brand colour, ship it. It looked
fine in screenshots and wrong in use, and it took a while to work out why.

Shadows are the obvious case. A shadow is black in both themes, so the same `rgba(0, 0, 0, 0.06)`
that reads as a card lifted off a white page reads as nothing at all against a near-black one. Every
shadow needs its own value per theme, and the value is not a formula.

The subtler case is contrast between two *lit* surfaces. In a light theme a raised element is
brighter than the page. In a dark theme it is brighter too — not darker, which is what inverting
gives you. Elevation is light, and light does not invert.

