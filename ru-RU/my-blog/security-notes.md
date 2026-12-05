---
title: Security notes for self-hosters
description: Four settings that matter more than everything else on the page.
published: true
date: '2026-12-05T18:59:58.835Z'
tags:
  - test
  - security
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:58.835Z'
---

# Security notes for self-hosters

**Turn on `trustProxy` if and only if you are behind one.** It decides whether the address in
`X-Forwarded-For` is believed. On, with nothing in front of the wiki, anybody can claim any address
— which defeats the rate limiter. Off, behind a proxy, every request appears to come from the proxy
— which also defeats the rate limiter, more quietly.

**Check what the guests group can do.** It is the anonymous reader, and on a public wiki that is
correct. On a private one it should deny everything, and it is worth verifying rather than assuming.

**Elevated permissions are a category, not a list.** Anything that can rewrite who holds what can
grant itself the rest, in one step or two.

**Audit log retention has a floor of thirty days**, deliberately, because the permission that
shortens it belongs to exactly the person the log exists to record.

