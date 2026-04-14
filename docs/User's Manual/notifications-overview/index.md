---
title: System Notifications
excerpt: An overview of all of the notifications that Snipe-IT sends
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
  pages:
    - type: basic
      slug: email-alerts
      title: Email Alerts
    - type: basic
      slug: configuring-alerts-backups
      title: Configuring Alerts & Backups
---
The primary notification methods in Snipe-IT are email notifications and Slack notifications. Most of the notifications can be turned on or off based on particular settings, but we thought it might be helpful to lay out all of the possible notifications the system generates.

Slack notifications will naturally only be sent if you have your Slack details added in Admin Settings > Slack.

<Table align={["left","left","left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Notification
      </th>

      <th style={{ textAlign: "left" }}>
        Type
      </th>

      <th style={{ textAlign: "left" }}>
        User/Admin
      </th>

      <th style={{ textAlign: "left" }}>
        Triggered By
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        New user welcome
      </td>

      <td style={{ textAlign: "left" }}>
        email
      </td>

      <td style={{ textAlign: "left" }}>
        user
      </td>

      <td style={{ textAlign: "left" }}>
        Option on user creation/import
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Password reset
      </td>

      <td style={{ textAlign: "left" }}>
        email
      </td>

      <td style={{ textAlign: "left" }}>
        user
      </td>

      <td style={{ textAlign: "left" }}>
        Clicking on the forgotten password link
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Checkin/Checkout
      </td>

      <td style={{ textAlign: "left" }}>
        email, slack
      </td>

      <td style={{ textAlign: "left" }}>
        user, admin
      </td>

      <td style={{ textAlign: "left" }}>
        Set at the item category level
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Require acceptance
      </td>

      <td style={{ textAlign: "left" }}>
        email
      </td>

      <td style={{ textAlign: "left" }}>
        user
      </td>

      <td style={{ textAlign: "left" }}>
        Admin Settings > General
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Expected checkin
      </td>

      <td style={{ textAlign: "left" }}>
        email
      </td>

      <td style={{ textAlign: "left" }}>
        user, admin
      </td>

      <td style={{ textAlign: "left" }}>
        `php artisan snipeit:expected-checkin`
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Item expiration
      </td>

      <td style={{ textAlign: "left" }}>
        email
      </td>

      <td style={{ textAlign: "left" }}>
        admin
      </td>

      <td style={{ textAlign: "left" }}>
        `php artisan snipeit:expiring-alerts`
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Low inventory alerts
      </td>

      <td style={{ textAlign: "left" }}>
        email
      </td>

      <td style={{ textAlign: "left" }}>
        admin
      </td>

      <td style={{ textAlign: "left" }}>
        `php artisan snipeit:inventory-alerts`
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Audit
      </td>

      <td style={{ textAlign: "left" }}>
        slack
      </td>

      <td style={{ textAlign: "left" }}>
        admin
      </td>

      <td style={{ textAlign: "left" }}>
        Auditing an asset
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Audit Due / Overdue
      </td>

      <td style={{ textAlign: "left" }}>
        email
      </td>

      <td style={{ textAlign: "left" }}>
        admin
      </td>

      <td style={{ textAlign: "left" }}>
        `php artisan snipeit:upcoming-audits`
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Asset requested
      </td>

      <td style={{ textAlign: "left" }}>
        email, slack
      </td>

      <td style={{ textAlign: "left" }}>
        admin
      </td>

      <td style={{ textAlign: "left" }}>
        User requests an asset or asset model
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Asset request canceled
      </td>

      <td style={{ textAlign: "left" }}>
        email, slack
      </td>

      <td style={{ textAlign: "left" }}>
        admin
      </td>

      <td style={{ textAlign: "left" }}>
        User cancels a request for an asset or asset model
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Slack test
      </td>

      <td style={{ textAlign: "left" }}>
        slack
      </td>

      <td style={{ textAlign: "left" }}>
        admin
      </td>

      <td style={{ textAlign: "left" }}>
        Click on the Test Slack button in Settings
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Test email
      </td>

      <td style={{ textAlign: "left" }}>
        email
      </td>

      <td style={{ textAlign: "left" }}>
        admin
      </td>

      <td style={{ textAlign: "left" }}>
        Click on the Test Email button in Settings
      </td>
    </tr>
  </tbody>
</Table>

> 📘 New User Welcome Email
>
> Please note that the New User Welcome email cannot be resent after the user is created, as passwords are stored in a one-way hash. Since we cannot decrypt them, we cannot send a user their password after they've been created. The user can use the Forgotten Password link to reset their password instead.
