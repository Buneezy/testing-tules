---
title: Custom Fields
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
Custom fields and fieldsets are available in Snipe-IT versions `2.1.0-pre` and later.

Custom fields allow you to track additional information about your assets that the default asset attributes don't cover.

Check out the short video tutorial below for a full walkthrough:

<Embed url="https://www.youtube.com/watch?v=AmKc0GuQbAU&feature=youtu.be" title="Snipe-IT Turbo Tutorial: Custom Fields" favicon="https://s.ytimg.com/yts/img/favicon-vfl8qSV2F.ico" image="https://i.ytimg.com/vi/AmKc0GuQbAU/hqdefault.jpg" provider="youtube.com" href="https://www.youtube.com/watch?v=AmKc0GuQbAU&feature=youtu.be" html="%3Ciframe%20class%3D%22embedly-embed%22%20src%3D%22%2F%2Fcdn.embedly.com%2Fwidgets%2Fmedia.html%3Fsrc%3Dhttps%253A%252F%252Fwww.youtube.com%252Fembed%252FAmKc0GuQbAU%253Ffeature%253Doembed%26url%3Dhttp%253A%252F%252Fwww.youtube.com%252Fwatch%253Fv%253DAmKc0GuQbAU%26image%3Dhttps%253A%252F%252Fi.ytimg.com%252Fvi%252FAmKc0GuQbAU%252Fhqdefault.jpg%26key%3Df2aa6fc3595946d0afc3d76cbbd25dc3%26type%3Dtext%252Fhtml%26schema%3Dyoutube%22%20width%3D%22640%22%20height%3D%22480%22%20scrolling%3D%22no%22%20frameborder%3D%220%22%20allow%3D%22autoplay%3B%20fullscreen%22%20allowfullscreen%3D%22true%22%3E%3C%2Fiframe%3E" />

Think of custom fieldsets as collections of custom fields. You can have a custom fieldset with just one custom field in it, or multiple custom fields. The idea of fieldsets is to keep commonly used fields grouped together so you don't have to add fields one-by-one to asset models.

<Image width="100%" src="https://files.readme.io/6297ad0-Screen_Shot_2018-08-18_at_1.01.21_AM.png" />

Custom fieldsets are assigned at the asset model level. So, for example, if you track mobile phones as Assets, you could create custom fields for "IMEI", "SIM", "Phone Number", etc.

You would then add all of those mobile phone related fields to a new "Mobile Phones" custom fieldset, and assign it to one of your mobile phone asset models.

<Image width="100%" src="https://files.readme.io/057c591-Screen_Shot_2021-05-19_at_3.49.59_PM.png" />

> ❗️ WARNING
>
> Encrypting a field makes it unsearchable and unable to be sorted on in the database.

<Image title="mobile-phones.png" alt="1368" src="https://files.readme.io/l5XhzgB5TEmX6jL8kEGk_mobile-phones.png">
  Mobile phones fieldset
</Image>

When you're adding a field to a fieldset, you can select whether that field should be required, what order it should appear in, and then select the fieldset to add from the select box.

<Image width="100%" src="https://files.readme.io/7d4ee71-Screen_Shot_2021-05-19_at_3.58.34_PM.png" />

Then, for any mobile phone assets you create that belong to that asset model, the custom fields attributes will automatically appear.

To break it down step by step:

* Create the new custom fields you want in your custom fieldset.
* Create the new custom fieldset, and add the custom fields you just created.
* Go to Admin > Asset Models and edit an asset model, selecting the custom fieldset you just created.

You can create the fields first, or the fieldset first, but be sure to add the new fields to your fieldset, and then associate that fieldset to an asset model to see those new fields on your asset forms.

Once your asset models have custom fieldsets associated with them, your new values will appear on the asset view and edit pages, and in the main asset listing table. You will be able to search/sort on these fields (as well as show/hide them in the table view) the same as you can the other built-in fields.

## Custom Field Validation

We have provided support for basic input validation on the custom fields you create. When creating the fields, you'll have the option of selecting the `Format` the text input for your new fields should be in when your admins add or edit assets. You have several pre-defined options:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Format
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        `ANY`
      </td>

      <td>
        No input validation. Any text is acceptable.
      </td>
    </tr>

    <tr>
      <td>
        `ALPHA`
      </td>

      <td>
        The field under validation must be entirely alphabetic characters.
      </td>
    </tr>

    <tr>
      <td>
        `ALPHA-DASH`
      </td>

      <td>
        The field under validation may have alpha-numeric characters, as well as dashes and underscores.
      </td>
    </tr>

    <tr>
      <td>
        `NUMERIC`
      </td>

      <td>
        The field under validation must be numeric.
      </td>
    </tr>

    <tr>
      <td>
        `ALPHA-NUMERIC`
      </td>

      <td>
        The field under validation must be entirely alpha-numeric characters.
      </td>
    </tr>

    <tr>
      <td>
        `EMAIL`
      </td>

      <td>
        The field under validation must be formatted as an e-mail address.
      </td>
    </tr>

    <tr>
      <td>
        `DATE`
      </td>

      <td>
        The field under validation must be a valid date according to the `strtotime` PHP function.
      </td>
    </tr>

    <tr>
      <td>
        `URL`
      </td>

      <td>
        The field under validation must be a valid URL.
      </td>
    </tr>

    <tr>
      <td>
        `IP`
      </td>

      <td>
        The field under validation must be an IP address.
      </td>
    </tr>

    <tr>
      <td>
        `IPV4`
      </td>

      <td>
        The field under validation must be an IPv4 address.
      </td>
    </tr>

    <tr>
      <td>
        `IPV6`
      </td>

      <td>
        The field under validation must be an IPv6 address.
      </td>
    </tr>

    <tr>
      <td>
        `MAC`
      </td>

      <td>
        The field under validation must be a valid MAC address.
      </td>
    </tr>

    <tr>
      <td>
        `BOOLEAN`
      </td>

      <td>
        The field under validation must be able to be cast as a boolean. Accepted input are true, false, 1, 0, "1", and "0".
      </td>
    </tr>

    <tr>
      <td>
        `CUSTOM`
      </td>

      <td>
        This field allows you to use a regex expression for validation. It should start with `regex:` - for example, to validate that a custom field value contains a valid IMEI (15 numeric digits), you would use `regex:/^[0-9]{15}$/`.
      </td>
    </tr>
  </tbody>
</Table>

> 🚧 Note:
>
> To import custom fields, please see the [Importing](doc:importing-assets)  notes.

## Common Custom Fields Regexes

Multiple Mac addresses: `regex:/^([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2}|([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2}(,([0-9a-fA-F]{2}[:-]){5}[0-9a-fA-F]{2})*/`
