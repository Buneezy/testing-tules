---
title: Command-Line Utilities
excerpt: ''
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
      slug: configuring-alerts-backups
      title: Configuring Alerts & Backups
    - type: basic
      slug: create-an-admin
      title: Create an Admin
    - type: basic
      slug: purging-soft-deletes
      title: Purging Soft-Deletes
    - type: basic
      slug: disabling-ldap
      title: Disabling LDAP
    - type: basic
      slug: regenerate-asset-tags
      title: Regenerate Asset Tags
    - type: basic
      slug: re-crypter
      title: Re-Crypter
    - type: basic
      slug: asset-location-sync
      title: Asset Location Sync
    - type: basic
      slug: ldap-sync
      title: LDAP Sync
---
Snipe-IT comes with several command-line utilities to allow system admins to easily manage certain aspects of their Snipe-IT installation.

These should not be run as root, and should always be run from the Snipe-IT project directory. 

Many of these tools are meant for one-time data correction/syncing, however be sure to read the documentation for each tool to fully understand what it does. 

Additionally, some tools such as [alerts and backups](doc:configuring-alerts-backups), and [LDAP user syncing](doc:ldap-sync) can be set to run on a cron individually, or through the scheduler.
