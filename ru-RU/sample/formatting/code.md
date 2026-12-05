---
title: Code Blocks
description: Fenced code with a title, a starting line number and highlighted lines.
published: true
date: '2026-12-05T18:59:57.045Z'
tags:
  - test
  - formatting
editor: markdown
dateCreated: '2026-12-05T18:59:57.045Z'
---

# Code Blocks

A plain fence, with the language named:

```js
const wiki = await connect()
await wiki.pages.create({ path: 'home', title: 'Home' })
```

## With a title

```ts title="backend/models/mail.ts"
export const mail = new Mail()
```

## Numbered from somewhere else

Useful when the excerpt starts partway through a file.

```ts title="api/authentication.ts" linesStart=482
app.post('/sites/:siteId/auth/verifyEmail', {
  config: { publicAccess: true },
  onRequest: limitAuthAttempts
}, async (req, reply) => {
  await WIKI.models.users.verifyUserEmail(req.body.token)
  return { ok: true }
})
```

## With lines called out

```js title="fetchStrategies" linesHighlight="3,6-8"
async function fetchStrategies() {
  try {
    state.strategies = await API_CLIENT.get('auth/strategies').json()
  } catch (err) {
    notify({ type: 'negative', message: err.message })
  } finally {
    state.strategiesLoaded = true
  }
}
```

## Other languages

```yaml title="config.yml"
port: 3000
db:
  host: db
  user: postgres
```

```sql
SELECT "folderPath", "fileName" FROM tree WHERE tree = 'folder';
```

```bash
node backend
```

## See also

- [Tables](/sample/formatting/tables)
- [Diagrams](/sample/blocks/diagrams)
- [Back to the sample home](/sample/home)

