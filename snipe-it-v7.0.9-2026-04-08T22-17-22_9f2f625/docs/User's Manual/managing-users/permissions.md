---
title: Permissions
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
Snipe-IT provides two privileged user account tiers, Admin and Superadmin, and a wide variety of more granular permissions for non-admin/non-superadmin users.

<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>
        Role
      </th>

      <th style={{ textAlign: "left" }}>
        Permission
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        Superadmin
      </td>

      <td style={{ textAlign: "left" }}>
        Can edit ALL admin settings, create new Groups, Locations, Status Labels, etc, and is NOT constrained by Company scoping when [Full Company Support](docs:general-settings#section-full-multiple-companies-support) is enabled.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Admin
      </td>

      <td style={{ textAlign: "left" }}>
        Can NOT access Admin Settings, and IS constrained by Company scoping when [Full Company Support](docs:general-settings#section-full-multiple-companies-support) is enabled, but can perform all functions (create, edit, delete, etc) for all other aspects of the app.
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Other
      </td>

      <td style={{ textAlign: "left" }}>
        Can NOT access Admin Settings. All other privileges are granted on a group-level or individual level.
      </td>
    </tr>
  </tbody>
</Table>

**All other permissions, for example, the ability to add or view users, the ability to create, edit, or delete assets, and so on, are assumed at the admin/superadmin level, but must be granted individually to non-admin/non-superadmin users.**

In general, it will be easier if you use [Permission Groups](docs:groups) (`Admin > Groups`) to manage the permissions of your users in a role-based context.

Users inherit permissions from the permission groups they are in, unless implicitly denied or granted permission on their user account.

> 📘 IMPORTANT:
>
> When you grant Admin or Superadmin permissions to a user or group, all other more granular permissions are ignored.
