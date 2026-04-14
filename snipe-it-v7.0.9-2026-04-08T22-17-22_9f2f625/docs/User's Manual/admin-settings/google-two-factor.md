---
title: '- Google Two-Factor'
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
Starting in version 3.6.0, Snipe-IT now supports Google Authenticator two-factor authentication. To turn this on, simply turn it on in your Admin > Settings.

![1914](https://files.readme.io/a0ed7c5-Screen_Shot_2016-11-02_at_3.35.25_AM.png "Screen Shot 2016-11-02 at 3.35.25 AM.png")

The three options available are:

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th>
        Option
      </th>

      <th>
        Description
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Disabled
      </td>

      <td>
        Two-factor will not be enforced for any users.
      </td>
    </tr>

    <tr>
      <td>
        Selective
      </td>

      <td>
        Users can opt-in to enable two-factor authentication in their profile if their individual or group permissions allow it.
      </td>
    </tr>

    <tr>
      <td>
        Required
      </td>

      <td>
        All users must use two-factor authentication.
      </td>
    </tr>
  </tbody>
</Table>

## Device Enrollment

The first time a user attempts to login to an account with two-factor enabled or required, they will be presented with a QR code to add the two-factor configuration to their device. They should simply be able to scan the QR code from within the Google Authenticator or Authy apps, and enter the verification code. 

## Enabling/Disabling Per User

If your two-factor settings are set to "Selective", you can disable or enable two-factor on specific users by editing their settings within People > Edit User. 

![1654](https://files.readme.io/563f09a-Screen_Shot_2016-11-02_at_3.39.19_AM.png "Screen Shot 2016-11-02 at 3.39.19 AM.png")

If you want to prevent the user from changing this setting in their profile, make sure you disallow that permission in their user or group Permissions. 

## Resetting the Two-Factor Device for a User

In that same section of the user's profile, you'll see an option to reset the two-factor secret. You'll want to do this if, for example, your user's device is lost or stolen. It will clear the Google Authenticator secret and will present them with a new QR configuration the next time they login, so they can register their new device. You can find that button on the Edit User page.
