---
title: /settings/backups/download/:file
excerpt: ''
api:
  file: snipe-it-v6-api.json
  operationId: backupsdownloadfile
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
Downloads a specified backup via API.

> ❗️ Accept: application/zip
>
> The actual MIME-type of the contents of this call will be `application/zip` - a ZIP file. Regardless of whether or not you have an `Accept` header of `application/json`
