---
title: Advanced Debugging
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
Snipe-IT ships with the Laravel Debugbar, an amazing piece of software that lets you introspect much further into the framework and application to troubleshoot issues that may be a little harder to track down. 

To enable the debugbar, set the following in your `.env` file, and clear your config cache:

```text
APP_DEBUG=true
```

Clear your config cache by running:

```text
php artisan config:cache
```

(This will dump your old cache, and then cache your new settings.)

> ❗️ IMPORTANT
>
> **When you're done debugging your issue, set your APP\_DEBUG back to false and clear your config cache again.** Not doing so will expose sensitive information about your system that could make it vulnerable to attack.

When you reload, you should see the debugbar at the bottom of the screen.

![1206](https://files.readme.io/078f97c-11_20_17__2_12_PM.png "11_20_17__2_12_PM.png")

If the debugbar isn't visible, look for a small orange icon in the bottom left of the screen and click on that to expand it.

![1181](https://files.readme.io/155eb2a-11_20_17__2_11_PM.png "11_20_17__2_11_PM.png")

Once the debugbar is expanded, you'll see several icons at the top of the debugbar console. Clicking on these will give you information about different parts of the application.

![1181](https://files.readme.io/5cb65e5-11_20_17__2_12_PM.png "11_20_17__2_12_PM.png")

If you're trying to troubleshoot a query, for example, you might click on the Queries icon. 

Some request within Snipe-IT are made by JavaScript/Ajax requests. To introspect on those use the dropdown on the top right of the debugbar.

![1181](https://files.readme.io/681b13b-11_20_17__2_12_PM.png "11_20_17__2_12_PM.png")

For example, selecting the Queries icon and selecting `activity` from the dropdown let's us introspect into all of the queries that are being run by the Activity Report Ajax request made by the dashboard.

![1181](https://files.readme.io/1bdd464-11_20_17__2_23_PM.png "11_20_17__2_23_PM.png")

> ❗️ IMPORTANT
>
> **When you're done debugging your issue, set your APP\_DEBUG back to false and clear your config cache again.** Not doing so will expose sensitive information about your system that could make it vulnerable to attack. (Yes, this is so important, we had to say it twice.)
