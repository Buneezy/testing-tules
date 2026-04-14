---
title: Power BI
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
To pull data from the Snipe-IT API into Power BI, you will need to set up a new data source in Power BI. Go to `Get Data > Web` in [Power BI](http://app.powerbi.com/).

**Replace`yourslug.snipeitapp.com` in this example with whatever the URL of your Snipe-IT install is**.

<Image title="image (1).png" alt={1079} src="https://files.readme.io/6856d87-image_1.png">
  Power BI > Get Data > Web
</Image>

Next you will set up your URL and HTTP parameters. You must use your API URL. You can find more information about our API endpoints within this documentation. 

For the *parameters* you will need to [generate an API key](/reference/generating-api-tokens) for the “Authorization” header which you will precede with “Bearer”. 

As is the same whenever you [authenticate with the Snipe-IT REST API](/reference/authenticating-with-the-api), you will need to set an `Accept` header and set that value to `application/json`, and also a `Content-Type` header, and set that value to `application/json`.

It should look something like this, if your API key were `MY-AWESOME-API-KEY`:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Header
      </th>

      <th>
        Value
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `Authorization`
      </td>

      <td>
        `Bearer MY-AWESOME-API-KEY`
      </td>
    </tr>

    <tr>
      <td>
        `Accept`
      </td>

      <td>
        `application/json`
      </td>
    </tr>

    <tr>
      <td>
        `Content-Type`
      </td>

      <td>
        `application/json`
      </td>
    </tr>
  </tbody>
</Table>

The Snipe-IT URL should include `/api/v1/` and then whatever Snipe-IT specific endpoints you're looking to interact with.  

![703](https://files.readme.io/ec62982-image_2.png "image (2).png")

Next be sure the connection type is set to Anonymous and then you are ready to connect.

![701](https://files.readme.io/83ddcfd-image_3.png "image (3).png")

This should complete your data source setup. Repeat these steps for each API URL you wish to query.
