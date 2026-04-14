---
title: WAMP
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
<Table align={["left","left"]}>
  <thead>
    <tr>
      <th style={{ textAlign: "left" }}>

      </th>

      <th style={{ textAlign: "left" }}>

      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td style={{ textAlign: "left" }}>
        Download install visual c++ redistributable for visual studio 2012 update 4. Install both x86 and x64 version
      </td>

      <td style={{ textAlign: "left" }}>
        [download](http://www.microsoft.com/en-us/download/details.aspx?id=30679)
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Download and install WAMP 32 bit
      </td>

      <td style={{ textAlign: "left" }}>
        [download](https://sourceforge.net/projects/wampserver/files/WampServer%203/WampServer%203.0.0/wampserver3.0.6_x86_apache2.4.23_mysql5.7.14_php5.6.25-7.0.10.exe/download)
      </td>
    </tr>

    <tr>
      <td style={{ textAlign: "left" }}>
        Download and install composer
      </td>

      <td style={{ textAlign: "left" }}>
        [download](https://getcomposer.org/Composer-Setup.exe)
      </td>
    </tr>
  </tbody>
</Table>

## 1. Install Composer (composer.exe)

<Image title="20db708c-cdd3-11e6-9781-814b4815a1ca.jpg" alt={582} src="https://files.readme.io/6c5f717-20db708c-cdd3-11e6-9781-814b4815a1ca.jpg">
  Installing composer
</Image>

Browse to C:\wamp\bin\php\php7.0.10\php.exe. 

![575](https://files.readme.io/5d9c53d-7494f5fe-cdd3-11e6-9a57-6c82c4da7025.jpg "7494f5fe-cdd3-11e6-9a57-6c82c4da7025.jpg")

## 2. Select your version of PHP in WAMP

Select PHP 7+

![533](https://files.readme.io/824e7a3-94ae5f24-cdd3-11e6-9405-5e899d569aa9.jpg "94ae5f24-cdd3-11e6-9405-5e899d569aa9.jpg")

## 3. Set up your database

Open your MySQL console:

![481](https://files.readme.io/d045f9d-a51f3626-cdd3-11e6-8b75-dc715fbd4164.jpg "a51f3626-cdd3-11e6-8b75-dc715fbd4164.jpg")

![588](https://files.readme.io/2925775-b4cc00f4-cdd3-11e6-8976-9eb53356a14d.jpg "b4cc00f4-cdd3-11e6-8976-9eb53356a14d.jpg")

Press enter for default password, or enter your master MySQL password if you changed it to something else previously.

![597](https://files.readme.io/433719d-c6ebb6f8-cdd3-11e6-92f1-68ea56e3acf5.jpg "c6ebb6f8-cdd3-11e6-92f1-68ea56e3acf5.jpg")

Run the following commands to create and verify database:

```shell
create database snipeit;
show databases;
```

![594](https://files.readme.io/75dc574-e2c93328-cdd3-11e6-9788-d176125079ef.jpg "e2c93328-cdd3-11e6-9788-d176125079ef.jpg")

Create a database user and grant access to your new snipeit database:

```shell
create user snipe_user;
grant all on snipeit.* to 'snipe_user'@'localhost' identified by 'password123';
```

(Change `password123` in the example above to something more secure, please.)

![582](https://files.readme.io/c29bc70-2969dd28-cdd4-11e6-85e1-38a071a2157d.jpg "2969dd28-cdd4-11e6-85e1-38a071a2157d.jpg")

## 4. Extract and configure Snipe-IT and run composer

Download and exact Snipe-IT to c:\wamp\www\snipe-it.

![600](https://files.readme.io/c66b6c6-3c370714-cdd4-11e6-8929-0f57eab1fde7.jpg "3c370714-cdd4-11e6-8929-0f57eab1fde7.jpg")

Edit `.env.example`

![570](https://files.readme.io/5156417-558d95c0-cdd4-11e6-8226-cb6d717cbae8.jpg "558d95c0-cdd4-11e6-8226-cb6d717cbae8.jpg")

See the [Configuration](doc:configuration) options for more information on how to configure your Snipe-IT installation.

Save your edited `env.example` as `.env`

![727](https://files.readme.io/384a6b6-65e22486-cdd4-11e6-95f9-ac144f639355.jpg "65e22486-cdd4-11e6-95f9-ac144f639355.jpg")

Open command prompt then change directory to `c:\wamp\www\snipe-it\`. Then run:

```shell
composer install --no-dev --prefer-source
```

![600](https://files.readme.io/5e4adf6-7ba0458c-cdd4-11e6-8926-5a6a1c4f47a0.jpg "7ba0458c-cdd4-11e6-8926-5a6a1c4f47a0.jpg")

## 5. Generate your app key

Run:

```shell
php artisan key:generate
```

This will update the app key in your `.env` file:

![342](https://files.readme.io/d5f6ee0-a9aa6426-cdd4-11e6-99ee-79e4f09db77e.jpg "a9aa6426-cdd4-11e6-99ee-79e4f09db77e.jpg")

> ❗️ IMPORTANT
>
> Be sure to keep this app key in a safe place, as it is necessary for decrypting any encrypted fields you might add.

## 6. Update your virtual host settings

Edit \`httpd.conf. Remember to the change http\://yourcomputername to whatever address you wish to access Snipe-IT by. (These values are case-sensitive.)

![500](https://files.readme.io/092a1af-bc7fadea-cdd4-11e6-898f-0b7f9add2ef0.jpg "bc7fadea-cdd4-11e6-898f-0b7f9add2ef0.jpg")

Then restart WAMP:

![280](https://files.readme.io/f60a3e5-cef434c8-cdd4-11e6-82d7-d5747b130f0e.jpg "cef434c8-cdd4-11e6-82d7-d5747b130f0e.jpg")

Then browse to the address you set up in httpd.conf, and you should see the [Pre-Flight & Setup](doc:pre-flight-setup)  screen. Follow the on-screen instructions, and you're all set.
