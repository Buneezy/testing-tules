---
title: Branding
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
      slug: general-settings
      title: General Settings
---
Snipe-IT comes with several options for changing the logo and colors for your Snipe-IT installation. Simply click on the Branding section in the Admin panel in the top right navigation menu.

![1097](https://files.readme.io/b5f9af8-Admin____Snipe-IT_Demo.png "Admin____Snipe-IT_Demo.png")

That will open the Branding interface, where you can change the name of your app, upload a logo, select a branding style (logo, text, or both), and select whether or not you want the emails that Snipe-IT generates to link back to your installation. (Disabling this can be helpful if the majority of your users don't interact with the app.)

![1404](https://files.readme.io/7639a09-Screen_Shot_2017-11-15_at_2.35.30_PM.png "Screen Shot 2017-11-15 at 2.35.30 PM.png")

You'll also see a color picker tool that will allow you to select a header color from a palette, but if you know the hex code for the color you want, you may enter that directly as well.

## Custom CSS

Snipe-IT also allows you much greater color customizations if you know a little CSS, by using the Custom CSS field.

In this text box, enter the CSS overrides you would like to use, ***without*** the `<style></style>` tags. 

For example, the following custom CSS:

```css
.skin-blue .sidebar-menu>li.active>a, .skin-blue .sidebar-menu>li:hover>a {
   background-color: red; 
}
```

would modify the hover state of the sidenav, like this:

![2268](https://files.readme.io/080d090-Screen_Shot_2017-11-15_at_2.35.08_PM.png "Screen Shot 2017-11-15 at 2.35.08 PM.png")
