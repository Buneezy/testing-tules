---
title: Asset Acceptance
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
If the asset model that an asset belongs to is part of a category that requires asset acceptance, an email will be dispatched to the user, prompting them to login and click on a link to confirm that they have received the device.

![1169](https://files.readme.io/6b5efdc-Asset_Categories____Snipe-IT_Demo.png "Asset_Categories____Snipe-IT_Demo.png")

## Physical Signatures

Starting from version 3.6.0, you can require a physical signature on asset with the asset acceptance/declination.  With this enabled, users will be prompted with an on-screen signature box where they can sign their name with their mouse, or their finger on any touch-enabled device.

![800](https://files.readme.io/a2e246e-require-signature.gif "require-signature.gif")

To enable this, simply turn it on in your Admin > Settings.

![1486](https://files.readme.io/817bbb3-Screen_Shot_2016-11-02_at_3.53.36_AM.png "Screen Shot 2016-11-02 at 3.53.36 AM.png")

> 🚧 Important
>
> Remember that you must enable the acceptance requirement at the category level for your users to actually receive the email requiring them to accept an asset. This provides more granular acceptance options for a wider range of asset type.

![1171](https://files.readme.io/a4173f9-Update_Category____Snipe-IT_Demo.png "Update_Category____Snipe-IT_Demo.png")

## Viewing Signatures

To review acceptance signatures, simply go to the asset's History tab. (You may need to show the column using the column selector.)

![388](https://files.readme.io/ed65438-Screen_Shot_2018-03-07_at_2.02.02_PM.png "Screen Shot 2018-03-07 at 2.02.02 PM.png")

Once visible, the asset history tab will show the signatures of all users who have signed for acceptance of an asset. 

![1342](https://files.readme.io/e7f5c31-Screen_Shot_2018-03-07_at_2.08.10_PM.png "Screen Shot 2018-03-07 at 2.08.10 PM.png")

Clicking on the signature will display a larger version.

![1343](https://files.readme.io/af03209-Screen_Shot_2018-03-07_at_2.02.27_PM.png "Screen Shot 2018-03-07 at 2.02.27 PM.png")

Signatures files are stored in `storage/private_uploads/signatures`.
