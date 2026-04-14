---
title: Pre-Flight & Setup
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
Snipe-IT comes with a pre-flight check and setup to help make sure your environment is set up correctly, create the database tables and add your first admin user.

![1912](https://files.readme.io/qck7wCtR2Cvrgl8EnvNQ_Screen%20Shot%202016-05-14%20at%203.38.55%20PM.png "Screen Shot 2016-05-14 at 3.38.55 PM.png")

**If you've been able to get through the first few steps ([Downloading](doc:downloading), [Configuration](doc:configuration), and [Installing Dependencies](doc:install-dependencies)) successfully, you should be almost ready to start the pre-flight.** 

Additionally you will also need to modify your proxy as described in the next section ([server-configuration](server-configuration)) so that the pre-flight page will be displayed when you navigate to the server.  This is usually only a few lines of code.

Just go to your Snipe-IT URL (whatever you've set that to) in a web browser, and you should be redirected to the Pre-Flight screen. If you see a "Whoops" error or some other error, check the [Common Issues](doc:common-issues) page to see where you might have gone wrong. 

Simply follow the on-screen instructions. You'll be prompted to create your first user, with an option to email yourself the credentials you used to create your user. 

![1912](https://files.readme.io/WmZkARJR8Odu6fpoek0A_Screen%20Shot%202016-05-14%20at%203.42.20%20PM.png "Screen Shot 2016-05-14 at 3.42.20 PM.png")

If you've entered all of the fields correctly, you'll see a final message informing you that your Snipe-IT setup is complete and prompting you to login.

![1930](https://files.readme.io/v8qo9LnDSDaQlWGF1quH_Screen%20Shot%202016-05-14%20at%203.42.31%20PM.png "Screen Shot 2016-05-14 at 3.42.31 PM.png")

If you need to restart the pre-flight before you've added a user, you can do so without breaking anything. The database migrations page will just show you that there's nothing to migrate if your migrations have already completed.

> 🚧 If for some reason you need to delete your database or database tables and start the pre-flight again, be sure to clear your browser cookies before attempting to restart the pre-flight.

.
