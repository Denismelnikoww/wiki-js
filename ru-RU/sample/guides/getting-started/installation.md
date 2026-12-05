---
title: Installation
description: What the wiki needs before it will start.
published: true
date: '2026-12-05T18:59:57.501Z'
tags:
  - test
  - guide
editor: markdown
dateCreated: '2026-12-05T18:59:57.501Z'
---

# Installation

## Requirements

| Component  | Version   |
| ---------- | --------- |
| Node.js    | 26 or later |
| PostgreSQL | 16 or later |

## Steps

1. Install the dependencies in each workspace — they are installed separately, and there is no root
   package.
2. Copy `config.sample.yml` to `config.yml` and point it at your database.
3. Build the frontend, which is what the backend serves.
4. Start the backend from the repository root.

```bash
cd backend && npm install
cd ../frontend && npm install && npm run build
cd .. && node backend
```

> [!TIP] The dev container does all of this
> Open the repository in the dev container and it installs everything, brings up PostgreSQL, pgAdmin
> and a mail server, and leaves you at a prompt.

## Next

- [Configuration](/sample/guides/getting-started/configuration)
- [Your First Page](/sample/guides/getting-started/first-page)
- [Back to the sample home](/sample/home)

