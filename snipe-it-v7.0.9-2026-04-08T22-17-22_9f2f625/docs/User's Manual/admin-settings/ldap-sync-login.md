---
title: LDAP Sync & Login
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: 'Command line tools for LDAP in Snipe-IT:'
  pages:
    - type: basic
      slug: '-hosted-ldap-providers'
      title: '- Hosted LDAP Providers'
    - type: basic
      slug: ldap-sync
      title: LDAP Sync
    - type: basic
      slug: disabling-ldap
      title: Disabling LDAP
---
> 🚧 WARNING ABOUT USERNAMES & SYNCING
>
> Snipe-IT considers the *username* of a user to be the unique identifier when syncing with LDAP/AD. 
>
> If you manually created some users, or imported them via CSV, using a non-email address style username, you are likely to create duplicate users when you subsequently sync with AD, Okta, Azure, etc. 
>
> **Make sure you confirm what the username style is in the directory service you are syncing with BEFORE actually syncing for the first time.**

For example, if your manually created or CSV imported usernames look like `jane.smith` (with an `email` value of `jane.smith@yourdomain.com`), you should  confirm that the directory service you're syncing to uses `jane.smith` as a `username` value, OR update the usernames of your users to be consistent with what the directory service will use.

`jane.smith` is not the same as `jane.smith@yourdomain.com`, so you'll end up with duplicate users, one for `jane.smith` and one for `jane.smith@yourdomain.com`.

> ❗️ TAKE A BACKUP
>
> Whenever you're touching data directly via MySQL, you should ALWAYS take a backup FIRST.

If you've already created your users manually or via CSV import, you can update a plain username to an email address using the following mysql command:

```sql
UPDATE users SET username = CONCAT(username,'@yourdomain.com') WHERE username NOT LIKE '%@%' AND deleted_at IS NULL;
```

This will look through the `users` table for any non-deleted records with  `username` fields with a value that is missing an `@` symbol, and then modify that record to be `username@yourdomain.com`.

If you just want to copy user email addresses into their username field, thus changing their login username to be their email address, you can run the following:

```text
UPDATE `users` SET `username` = `email` where email!='';
```

**You should make sure that all of your email addresses are unique before running this command.**

## Rebranding

If you need to change the email address domain for your usernames and email addresses, for example after a rebrand or if your company got acquired, you could run this:

```sql
UPDATE `users` SET `email` = REPLACE(email, '@old-domain.com', '@new-domain.com') WHERE `email` LIKE '%@old-domain.org';
UPDATE `users` SET `username` = `email` where email!='';
```

## Changing Email Format

If you need to convert your email addresses (and/or usernames) to a `firstname.lastname@domain.com` format, you can run:

```sql
UPDATE `users` SET `email` = lower(CONCAT(first_name, '.', last_name,'@yourdomain.com')) WHERE `last_name`!='';
UPDATE `users` SET `username` = `email` where email!='';
```

## Checking for Duplicates

To check for duplicate usernames for users that have not been soft-deleted:

```sql SQL
SELECT id, username, email, first_name, last_name, COUNT(*) FROM users WHERE deleted_at IS NULL GROUP BY email HAVING COUNT(*) > 1;
```

To return a count of duplicates for all rows for users that have not been soft-deleted:

```sql
SELECT id, username, email, first_name, last_name, COUNT(*) FROM users WHERE deleted_at IS NULL GROUP BY username;
```

This will return all usernames with the number of duplicates for each one.

> 🚧 You must have the `php-ldap` extension installed for LDAP integration to work

The LDAP functionality will import any users in your LDAP/Active Directory using the LDAP sync (in People > LDAP), and will update existing users. It will also allow users to use their LDAP credentials to login to Snipe-IT. 

To set up your Snipe-IT installation to be able to use LDAP for user login and import, go to `Admin > Settings` and scroll down to the LDAP settings sections.

**We never, ever write anything to your LDAP server**, and a read-only administrator account can be used for these settings. 

## LDAP Login Overview

When you have LDAP enabled and a user tries to login, it will first query your LDAP server with their credentials. If they authenticate successfully with your LDAP server, their local user record will be updated and they will be logged in.

If the user does not authenticate successfully against your LDAP server, their local user is NOT updated, and the system falls back to trying to authenticate them as a local (non-LDAP) account. 

## Configuration

Some settings are only used during LDAP Sync, some are only used during LDAP Login, and some settings are used for both. Check the "Used For" column to determine which settings are used for which.

> ❗️ Warning:
>
> All LDAP attribute values **except "LDAP Authentication Query"** *MUST* be entered in all lowercase.

<Table align={["left","left","left","left","left"]}>
  <thead>
    <tr>
      <th>
        Option
      </th>

      <th>
        Example
      </th>

      <th>
        Notes
      </th>

      <th>
        Required
      </th>

      <th>
        Used For
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        LDAP Server
      </td>

      <td>
        `ldap://ldap.example.com`
      </td>

      <td>
        The URL of the LDAP server, beginning with `ldap://` or `ldaps://`
      </td>

      <td>
        Yes
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Password Sync
      </td>

      <td>
        unchecked
      </td>

      <td>
        If the user has succesfully authenticated before, and the LDAP server is down, this will enable the user to continue to log in.
      </td>

      <td>
        No
      </td>

      <td>
        Login
      </td>
    </tr>

    <tr>
      <td>
        LDAP Permissions Group
      </td>

      <td>
        No Default Group
      </td>

      <td>
        The Permissions Group you want to assign to newly-created users
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        Active Directory Domain
      </td>

      <td>
        `ad.yourdomain.com`
      </td>

      <td>
        The domain to authenticate your AD against. This is often your company email domain, but not always. We concatenate this with your user's username to execute the authentication, so if your user was janedoe, and your AD domain was mysite.com, we create the User Principal Name by combining them.  

        This is only needed for AD (not LDAP) connections.
      </td>

      <td>
        No
      </td>

      <td>
        Login
      </td>
    </tr>

    <tr>
      <td>
        Client-Side TLS key
      </td>

      <td>

      </td>

      <td>
        Almost always only used for Google Secure LDAP (GSuite)
      </td>

      <td>
        No
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        Client-Side TLS Certificate
      </td>

      <td>

      </td>

      <td>
        Almost always only used for Google Secure LDAP (GSuite)
      </td>

      <td>
        No
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        Use TLS
      </td>

      <td>
        unchecked
      </td>

      <td>
        If your LDAP server supports the STARTTLS extension to encrypt a normally-unencrypted connection, check this. Usually it's just better to use ldaps\:// but if you can't do that for some reason, this is a reasonable fallback
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        Use SSL certificate validation
      </td>

      <td>
        Checked - "Allow invalid SSL certificate"
      </td>

      <td>
        If you use a directory server that does not have a *public* verifiable TLS certificate, then you should check this box. This is true for *most* Active Directory servers.
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Bind Username
      </td>

      <td>
        `cn=read-only-admin,dc=example,dc=com`
      </td>

      <td>
        Admin username to use to connect to LDAP to search the OU for LDAP import.
      </td>

      <td>
        Yes
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        LDAP Bind Password
      </td>

      <td>
        `password`
      </td>

      <td>
        Password to use when authenticating to LDAP
      </td>

      <td>
        Yes
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        Base Bind DN
      </td>

      <td>
        `dc=example,dc=com`
      </td>

      <td>
        The base where the search for users will be executed.
      </td>

      <td>
        Yes
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Filter
      </td>

      <td>
        `&(cn=*)`
      </td>

      <td>
        The search filter for the LDAP query.  

        For AD filter enabled users using:\
        &(sAMAccountType=805306368)(!(userAccountControl:1.2.840.113556.1.4.803:=2))  

        * *This should EXCLUDE the  final enclosing parentheses.\*\* For example, \`&(cn=*)`, NOT `(&(cn=\*))\`.
      </td>

      <td>
        Yes
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        Username Field
      </td>

      <td>
        `uid`
      </td>

      <td>
        The name of the field in your LDAP that you want to use for Snipe-IT username.  

        AD: usually `samaccountname`\
        LDAP: usually `uid`
      </td>

      <td>
        Yes
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        Last Name
      </td>

      <td>
        `sn`
      </td>

      <td>
        The name of the field in your LDAP to use for last name. This is often `sn` (for surname).
      </td>

      <td>
        Yes
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP First Name
      </td>

      <td>
        `cn`
      </td>

      <td>
        The name of the field in your LDAP to use for first name.  

        AD: Usually `givenname`\
        LDAP: Usually `cn`
      </td>

      <td>
        Yes
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Authentication query
      </td>

      <td>
        `uid=`
      </td>

      <td>
        The LDAP query we should use to search your LDAP users. **THIS IS THE ONLY FIELD THAT SHOULD BE MIXED CASE!**  

        AD: Usually `sAMAccountName=`
      </td>

      <td>
        Yes
      </td>

      <td>
        Login
      </td>
    </tr>

    <tr>
      <td>
        LDAP Version
      </td>

      <td>
        `3`
      </td>

      <td>
        Version of LDAP. This is usually going to be `3`
      </td>

      <td>
        Yes
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Active Flag
      </td>

      <td>
        `active`
      </td>

      <td>
        Optional flag for disabled user accounts. *WARNING*: if this flag is set, and doesn't exist in your directory, users will not be able to log in!
      </td>

      <td>
        No
      </td>

      <td>
        Sync
      </td>
    </tr>

    <tr>
      <td>
        LDAP Employee Number
      </td>

      <td>
        `emp_no`
      </td>

      <td>
        Only necessary if you use a field in LDAP to store an employee number. Can otherwise be left blank.
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Department
      </td>

      <td>
        `department`
      </td>

      <td>
        LDAP field that should map to Departments in Snipe-IT. If the Department in Snipe-IT doesn't exist, it will be created
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>

    <tr>
      <td>
        LDAP Email
      </td>

      <td>
        `mail`
      </td>

      <td>
        LDAP field that should map to an email address for the user.
      </td>

      <td>
        No
      </td>

      <td>
        All
      </td>
    </tr>
  </tbody>
</Table>

For an extensive list of Active Directory filters that can help you narrow down the users you sync, check out the [documentation on Microsoft's website](https://social.technet.microsoft.com/wiki/contents/articles/5392.active-directory-ldap-syntax-filters.aspx?Sort=MostRecent). 

Once your settings are entered, make sure you check the `LDAP Integration` checkbox to enable LDAP authentication.

## Testing LDAP Settings

In Snipe-IT `v4.0.10` and higher, there is an easier way to determine if your LDAP settings are correct.

Once you have entered your LDAP settings (in Admin > LDAP/AD), and you have checked the "Enable LDAP" checkbox and saved your settings, you will see two LDAP test buttons at the bottom of your LDAP Settings page.

(Click on the images below for a larger, animated demonstration if they do not play automatically.)

The first checks to make sure your LDAP binding and OU is correct, and we can search your directory. This is necessary for syncing your users via the LDAP Sync utility. 

![](https://files.readme.io/fefd001-test-ldap-bind.gif "test-ldap-bind.gif")

The second LDAP test button attempts to actually authenticate with your LDAP server as if you were one of your users logging in, so you will need to provide a valid username and password for an LDAP user account that has permission to bind to your LDAP server. This user does not need to have searching/indexing capabilities. 

![](https://files.readme.io/de6c1a4-test-ldap-login.gif "test-ldap-login.gif")

## Using Active Directory

If your LDAP server is an Active Directory server, make sure you check the AD checkbox on your LDAP Settings page (`Admin > LDAP/AD`), and add an Active Directory Domain to your settings. 

![](https://files.readme.io/e53cee0-Screen_Shot_2017-10-16_at_10.44.12_AM.png "Screen Shot 2017-10-16 at 10.44.12 AM.png")

Snipe-IT will first check to see if you've set your LDAP server as an AD server, and will then try to use whatever AD Domain you've specified. If you don't add an AD Domain, it will try to guess the user's distinguished name using the email domain you set in your settings.

In the code, that looks like this:

```php
if ($settings->is_ad =='1') {
	
    // Check if they are using the userprincipalname for the username field.
    // If they are, we can skip building the UPN to authenticate against AD
    if ($ldap_username_field=='userprincipalname') {
        $userDn = $username;
    } else {
        // In case they haven't added an AD domain
        if ($settings->ad_domain == '') {
            $userDn      = $username.'@'.$settings->email_domain;
        } else {
            $userDn      = $username.'@'.$settings->ad_domain;
        }
    }

} else {
    $userDn      = $ldap_username_field.'='.$username.','.$settings->ldap_basedn;
}
```

## LDAP Command Line Sync

LDAP syncing is available via the GUI and also available via the [LDAP Sync](doc:ldap-sync) command line tool.

> 📘 For Hosted Snipe-IT  Customers
>
> If you need to set up an LDAP sync cron job on the hosted platform, just shoot us an email at [support@snipeitapp.com](mailto:support@snipeitapp.com) and we'll get you sorted. :)
