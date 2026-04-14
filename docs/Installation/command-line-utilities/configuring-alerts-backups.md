---
title: Configuring Alerts & Backups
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
      slug: email-alerts
      title: Email Alerts
---
Starting from Snipe-IT v3.0, all automated tasks are handled via the scheduler. To set a cron job to run every minute to ping the scheduler:

```shell
* * * * * /path/to/php /path/to/artisan schedule:run >> /dev/null 2>&1
```

The scheduler already knows how often it should trigger the individual tasks, because of this code in the Console Kernel:

```php
$schedule->command('snipeit:expiring-alerts')->daily();
$schedule->command('snipeit:inventory-alerts')->daily();
$schedule->command('snipeit:backup')->weekly();
$schedule->command('backup:clean')->daily();
$schedule->command('snipeit:expected-checkin')->daily();
$schedule->command('snipeit:upcoming-audits')->daily();
$schedule->command('auth:clear-resets')->everyFifteenMinutes();
```

So basically, the scheduler will figure out whether or not it needs to trigger any of these tasks, so that you only need to set one cron job task instead of multiple tasks. 

## Alert Preferences

You can specify the level of inventory and time range that should start to trigger alerts in Admin > General Settings.

![1458](https://files.readme.io/QMx28s5cRZyuLlnCNhaE_Screen%20Shot%202016-06-09%20at%203.43.28%20AM.png "Screen Shot 2016-06-09 at 3.43.28 AM.png")

## Bypassing the Scheduler

To set up cron jobs separately for expiring asset/license alerts for whatever reason (maybe you want to run your tasks more or less often than the scheduler expects to run tasks), you can still invoke the tasks individually.

If you wish to be reminded via email when your assets are about to reach EOL, or when your licenses are expiring, make sure you have an alert email address listed in `Admin > Settings`.

To set up the cron to run every day, set up your crontab as:

```shell cron
@daily /path/to/php /path/to/your/snipe-it/artisan snipeit:expiring-alerts
```

To set it to run every week, use:

```shell cron
@weekly /path/to/php /path/to/your/snipe-it/artisan snipeit:expiring-alerts
```

Or to set your backups to daily instead of weekly:

```text cron
@daily /path/to/php /path/to/your/snipe-it/artisan snipeit:backup
```

## Running Commands Directly

While there's not normally much reason to invoke the alerts commands manually, if you need to do so (for example from another script, or for testing purposes), run them via the command line from your Snipe-IT project root like this:

```shell
/path/to/php artisan snipeit:backup
/path/to/php artisan backup:clean
/path/to/php artisan snipeit:expiring-alerts
/path/to/php artisan snipeit:inventory-alerts
/path/to/php artisan snipeit:expected-checkin
/path/to/php artisan snipeit:user-inventory
/path/to/php artisan snipeit:upcoming-audits
/path/to/php artisan auth:clear-resets
```
