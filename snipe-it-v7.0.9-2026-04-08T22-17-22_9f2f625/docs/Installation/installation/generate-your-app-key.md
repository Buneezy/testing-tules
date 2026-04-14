---
title: Generate Your App Key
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
      slug: requirements
      title: Requirements
    - type: basic
      slug: installation-issues
      title: Installation/Upgrading Issues
    - type: basic
      slug: getting-help
      title: Getting Help
---
Once you've [Downloaded Snipe-IT](doc:downloading), set up your [Configuration](doc:configuration) in your `.env` file, and [Installed Dependencies](doc:install-dependencies), you'll need to set an app key. 

The easiest way to do this is via the artisans command:

```text ssh
php artisan key:generate
```

This should automatically set the APP\_KEY value in your `.env` file for you. After that, you're ready for the [Pre-Flight & Setup](doc:pre-flight-setup)! Just browse to your new Snipe-IT installation in a web browser.

> ❗️ IMPORTANT:
>
> Make sure you keep a copy of your APP\_KEY in a safe place, for example a secure password manager. This key is required to decrypt any encrypted fields in the database.
