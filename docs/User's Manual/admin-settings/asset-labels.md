---
title: Asset Labels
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
      slug: '-asset-label-printer-examples-and-settings'
      title: '- Asset Label Printer Examples and settings'
    - type: basic
      slug: ldap-sync-login
      title: LDAP Sync & Login
---
Generating labels for your assets is very simple in Snipe-IT. Simply go to any of the asset listing views (Ready to Deploy, Deployed, etc) and use the checkboxes in the leftmost column to select the assets you'd like to generate labels for. Once you've finished your selection, scroll down to the bottom of the asset listing table, and select "Generate Labels" from the dropdown list.

![682](https://files.readme.io/pZUTILEYRWaV0LV76Dg1_generate-labels-v3.gif "generate-labels-v3.gif")

This will generate labels based on the size specifications you set in Admin > Settings > Labels. (The outline around the labels that you see on your screen will not be printed.)

![2104](https://files.readme.io/8VfQCyxVQNKFLOrgv3qC_Screen%20Shot%202016-06-21%20at%2012.29.21%20PM.png "Screen Shot 2016-06-21 at 12.29.21 PM.png")

The labels you generate can have a 1D barcode and a 2D barcode. The QR code will provide a quick link within the system to your asset, using any QR code reader on any mobile device. 

The bottom barcode will work with the top asset tag search, for use with USB barcode scanners. Any standard USB or bluetooth barcode scanner should work.)

![514](https://files.readme.io/slJStP5NQDeRbw4x4Z0M_Screen%20Shot%202016-05-19%20at%207.52.51%20PM.png "Screen Shot 2016-05-19 at 7.52.51 PM.png")

**NOTE: You must have barcodes enabled in Admin > Settings for labels to be generated.**
