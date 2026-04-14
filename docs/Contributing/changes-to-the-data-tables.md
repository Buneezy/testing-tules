---
title: Changes to the Data Tables
excerpt: ''
deprecated: false
hidden: true
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
While it's pretty straightforward, getting a new field to appear in a data table (the list of results that gets Ajaxed in on one of the list pages) take a little more work than you might expect. This is because we need to update multiple different files in order to ensure the data is displayed correctly.

## The API Controller

This is the first place to start when adding something to the data tables. Incidentally, since the data tables consume the API, you'll also be adding this to the API itself.

In the initial query for the  method you're looking at, you may see an array called `$allowed_columns`. This array is used to tell the controller what table-specific fields can be  searched/sorted on. The reason we have to do that is because many of the columns that appear in the data tables do not exist on the main table you're looking at, but instead exist through relational tables elsewhere. If you try to click on the table header to sort by a relationship on  another table, you'll get an error since that column doesn't exist on the base table.

In this example, we're stating what columns on the `assets` table can be safely sorted by, since those are fields that actually exist on the `assets` table. 

```php
$allowed_columns = [
            'id',
            'name',
            'asset_tag',
            'serial',
            'model_number',
            'last_checkout',
            'notes',
            'expected_checkin',
            'order_number',
            'image',
            'assigned_to',
            'created_at',
            'updated_at',
            'purchase_date',
            'purchase_cost',
            'last_audit_date',
            'next_audit_date',
            'warranty_months',
            'checkout_counter',
            'checkin_counter',
            'requests_counter',
        ];
```
