---
title: Asset Counter Sync
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
This command should never need to be run manually, but we provide it just in case something went wrong during the single-use migration that is responsible for updating the counters of the number of checkouts, checkins and requests.

```text
php artisan snipeit:counter-sync
```

This command walks through your list of assets and totals up the number of checkouts/checkins/requests, and then populates the corresponding fields on the assets table.
