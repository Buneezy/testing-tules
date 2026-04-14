---
title: /users
excerpt: List users
api:
  file: snipe-it-v6-api.json
  operationId: users
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
By default, if just pass the `search` field, Snipe-IT will try to do a fuzzy search against many fields, which is useful in some cases and less so in others. As of v4.9.4, you can now also pass `email` and `username` to the search API endpoint and it will look for exact matches to those fields.
