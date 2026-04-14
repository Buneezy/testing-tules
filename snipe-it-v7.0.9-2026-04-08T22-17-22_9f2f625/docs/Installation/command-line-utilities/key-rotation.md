---
title: Key Rotation
excerpt: >-
  This command lets you generate a new `APP_KEY` and re-encrypt any existing
  encrypted values you have
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
In the case that your `APP_KEY` is exposed, you MUST update it. 

Your `APP_KEY` is NOT used for password hashing for user logins, but it *is* used for:

* Encrypting cookies (which Snipe-IT uses for sessions)
* Creating the signature for signed URLs and queued closures (which Snipe-IT does not use)
* Encrypting values using the `encrypt()` and `decrypt()` helpers, which Snipe-IT *does* use in encrypted custom fields (if you use those) and also in storing your LDAP password in your admin settings (if you use LDAP syncing).

If you do not rotate your `APP_KEY` after it's been leaked, you can make yourself vulnerable to session replay attacks. 

Fortunately, we make rotating your key really easy to do in Snipe-IT:

```text
php artisan snipeit:rotate-key
```

You can see how straightforward that script is (if you can read any PHP) by [visiting the source code here](https://github.com/snipe/snipe-it/blob/master/app/Console/Commands/RotateAppKey.php). 

It basically just generates a new key, decrypts your old data, updates your `APP_KEY` with the newly generated one, and recrypts the previously encrypted data with the new key. 

> ❗️ WARNING
>
> Simply changing your `APP_KEY` without running the above key rotation script can result in data loss if you have data such as encrypted custom fields or your stored LDAP Bind User password. This data cannot be recovered without the original key. 
>
> If you have neither encrypted custom fields nor a stored LDAP password, you can simply run `php artisan key:generate` and generate a new key, but we **STRONGLY** recommend backing up your database and your `.env` before doing so, just in case there's an encrypted field you weren't aware of.

For more info on how Laravel's `APP_KEY` works, [see this great piece](https://divinglaravel.com/app_key-is-a-secret-heres-what-its-used-for-how-you-can-rotate-it) by Mohamed Said, one of the developers of the Laravel framework.
