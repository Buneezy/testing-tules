---
title: Installation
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
The installation instructions provided here are for a production installation of Snipe-IT. If you are a developer looking to contribute to Snipe-IT, please see the [Contributing](doc:contributing) page.

## Installation Overview

Once you have [downloaded Snipe-IT](doc:downloading), you'll need to complete all of the steps in the installation section, in addition to configuring your server. 

That means you will now create an empty MySQL/MariaDB database, customize your configuration file, [install the dependencies with composer](doc:install-dependencies), and then configure your web server. 

Your steps should look something like this:

<Table align={["left","left","left"]}>
  <thead>
    <tr>
      <th>
        Step
      </th>

      <th>
        Description
      </th>

      <th>
        Est. Time
      </th>
    </tr>
  </thead>

  <tbody>
    <tr>
      <td>
        Step 1
      </td>

      <td>
        [Download Snipe-IT](doc:downloading)
      </td>

      <td>
        \< 1 minute
      </td>
    </tr>

    <tr>
      <td>
        Step 2
      </td>

      <td>
        [Creating a Database and User](doc:creating-a-database-and-user)
      </td>

      <td>
        \< 1 minute
      </td>
    </tr>

    <tr>
      <td>
        Step 3
      </td>

      <td>
        [Configure Snipe-IT for your environment](doc:configuration)
      </td>

      <td>
        \< 3 minutes
      </td>
    </tr>

    <tr>
      <td>
        Step 4
      </td>

      <td>
        [Install package dependencies via composer](doc:install-dependencies)
      </td>

      <td>
        \< 3 minutes
      </td>
    </tr>

    <tr>
      <td>
        Step 5
      </td>

      <td>
        [Generate Your App Key](doc:generate-your-app-key)
      </td>

      <td>
        \< 1 minute
      </td>
    </tr>

    <tr>
      <td>
        Step 6
      </td>

      <td>
        [Configure your webserver](doc:server-configuration)
      </td>

      <td>
        \~10 minutes
      </td>
    </tr>

    <tr>
      <td>
        Step 7
      </td>

      <td>
        [Pre-Flight & Setup](doc:pre-flight-setup)
      </td>

      <td>
        \< 3 minutes
      </td>
    </tr>
  </tbody>
</Table>

Installation should take around twenty minutes or less, if nothing goes wrong, and if you're pretty familiar with web server configuration.

If this all looks too overwhelming for you, we do offer [affordable hosted solutions](https://snipeitapp.com/hosting/) for folks who want to use Snipe-IT but don't know how to run a web server, or don't have time to keep up with updates. Hosted customers also get email support, and assistance with importing data.
