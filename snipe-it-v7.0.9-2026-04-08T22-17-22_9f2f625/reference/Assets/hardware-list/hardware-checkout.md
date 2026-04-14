---
title: /hardware/:id/checkout
excerpt: Checkout an asset to a user, location or another asset
api:
  file: snipe-it-v6-api.json
  operationId: hardware-checkout
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
An asset ID and checkout\_to\_type is always required, in addition to *one* of the following:

* assigned\_user
* assigned\_asset
* assigned\_location
