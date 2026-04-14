---
title: /hardware
excerpt: Return a listing of assets
api:
  file: snipe-it-v6-api.json
  operationId: hardware-list
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
## Sortable Columns

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Field Name
      </th>

      <th style={{ textAlign: "left" }}>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        `id`
      </td>

      <td style={{ textAlign: "left" }}>
        Asset ids
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `name`
      </td>

      <td style={{ textAlign: "left" }}>
        Asset names
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `asset_tag`
      </td>

      <td style={{ textAlign: "left" }}>
        Asset unique asset tag
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `serial`
      </td>

      <td style={{ textAlign: "left" }}>
        Asset serial numbers
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `model`
      </td>

      <td style={{ textAlign: "left" }}>
        Name of the associated asset model
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `model_number`
      </td>

      <td style={{ textAlign: "left" }}>
        Model number of the associated asset model
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `last_checkout`
      </td>

      <td style={{ textAlign: "left" }}>
        Date the asset was last checked out
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `category`
      </td>

      <td style={{ textAlign: "left" }}>
        Name of the asset model's associated category
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `manufacturer`
      </td>

      <td style={{ textAlign: "left" }}>
        Name of the asset's manufacturer
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `notes`
      </td>

      <td style={{ textAlign: "left" }}>
        Asset notes
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `expected_checkin`
      </td>

      <td style={{ textAlign: "left" }}>
        Expected checkin date
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `order_number`
      </td>

      <td style={{ textAlign: "left" }}>
        Order number associated with the asset
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `companyName`
      </td>

      <td style={{ textAlign: "left" }}>
        Company name associated with the asset, if applicable
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `location`
      </td>

      <td style={{ textAlign: "left" }}>
        Name of the location of the asset, either the default Ready to Deploy location, or the assigned user's location
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `image`
      </td>

      <td style={{ textAlign: "left" }}>
        Name of the optional image file associated with the asset
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `status_label`
      </td>

      <td style={{ textAlign: "left" }}>
        Name of the status label associated with the asset
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `assigned_to`
      </td>

      <td style={{ textAlign: "left" }}>
        Name of the person the asset is assigned to
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `created_at`
      </td>

      <td style={{ textAlign: "left" }}>
        Date the asset was created
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `purchase_date`
      </td>

      <td style={{ textAlign: "left" }}>
        Date the asset was purchased
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        `purchase_cost`
      </td>

      <td style={{ textAlign: "left" }}>
        Purchase cost of the asset
      </td>
    </tr>
  </tbody>
</Table>
