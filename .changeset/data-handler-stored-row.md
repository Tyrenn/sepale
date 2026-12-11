---
"@sepale/components": minor
---

DataHandler: `update` may return the row as stored, which then replaces the one on the page, so what the server computes from a change (a total, a date, a related field) shows without fetching the page again. Its type is now `PromiseLike<Model | void>`: a function returning something else than a row no longer type-checks.
