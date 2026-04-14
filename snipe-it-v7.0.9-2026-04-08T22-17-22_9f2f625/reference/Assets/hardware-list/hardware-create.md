---
title: /hardware
excerpt: Creates a new asset
api:
  file: snipe-it-v6-api.json
  operationId: hardware-create
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
To update the values of custom fields, use the `DB Field Name` value in your `Settings > Custom Fields` for the field you want to update.

![943](https://files.readme.io/eda4cd5-Manage_Custom_Fields____Snipe-IT_v6_Demo-2.png "Manage_Custom_Fields____Snipe-IT_v6_Demo-2.png")

If you don't see that column, be sure to use the column selector to un-hide it:

![938](https://files.readme.io/bcba11f-Manage_Custom_Fields____Snipe-IT_v6_Demo.png "Manage_Custom_Fields____Snipe-IT_v6_Demo.png")

You can do a **checkout on creation** if you add *one of* the following fields: `assigned_user`, `assigned_asset`, or `assigned_location`. This should be a valid primary key of the user, asset or location you wish to checkout to.
