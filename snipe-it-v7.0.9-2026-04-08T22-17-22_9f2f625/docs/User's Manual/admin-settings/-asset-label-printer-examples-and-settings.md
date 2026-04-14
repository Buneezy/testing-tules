---
title: '- Asset Label Printer Examples and settings'
excerpt: Some specific settings that some users have had success with
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: noindex
next:
  description: ''
---
While Snipe-IT should work with any standard printer using sheet table stock and adjusting the label settings to whatever you need (based on label size), some users prefer to use label printers. 

While we haven't tested every available label printer, users have reported success with at least the following machines:

* Brother QL-800 and 2.4" tape
* Brother PT-E500 (24mm tape and scale can be used for 12mm)
* Brother PT-P700 (TZe-S241 3/4" (0.7) Extra Strength Adhesive Labels)

Using the 3/4" tape, to produce an asset label with Asset Tag and Serial, plus square logo and QR code use the settings here:

* Label Dimensions - 2.8 wide, 0.73 high
* Label Spacing 0.05 horizontal, 0 vertical
* Page Margins - 0.1 top, 0 bottom, 0.1 right, 0.2 left
* Page dimensions - 2.9 wide, 0.74 high
* Label visible fields - Serial and Asset Tag
* Dymo Labelwriter 400 with Large Address Labels (89mm x 36 mm)
* Zebra LP2824 Plus with 2.25 x 1.25 labels

## Brother PT-P950NW printer with 24mm (TZE251) laminated labels

Here are the settings for a Brother PT-P950NW printer with 24mm (TZE251) laminated labels.  Custom CSS is required to get everything to fit.  The printer spits out an extra 1" before the label for the feed, but if you switch to chain printing and just keep printing chains, there's no extra feed.   The final labels come out to 2.25".  There is about a 1/16" additional feed after the initial 2.25"

```text Custom CSS
div.qr_img {
    width: 0.795in;
    height: 0.795in;
    float: left;
    display: inline-block;
    padding-right: .04in;
    padding-top: .02in;
  }
    img.qr_img {
    width: 100%;
    height: 100%;
    margin-top: 0%;
    padding-left:5px;
  }
    img.barcode {
    width: 100%;
    display: block;
    margin-left: auto;
    float: left;
    padding-top:5px;
  }
 .qr_text {
    width: 60%;
    height: 0.42in;
    padding-right: 3px;
    padding-top: 5px;
    font-family: arial, helvetica, sans-serif;
    overflow: hidden !important;
    display: inline-block;
    white-space: nowrap;
    text-align: left;
  }
  div.barcode_container {
      float: left;
      width: 60%;
      display: inline;
      height: 35px;
      overflow: hidden !important;
  }
div.label-logo {
    float: right;
    display: inline-block;
}
img.label-logo {
    height: 0.43in;
}
```

![693](https://files.readme.io/9c5e46e-brother-printer.PNG "brother-printer.PNG")

![1229](https://files.readme.io/6b30338-label-settings.PNG "label-settings.PNG")

![1328](https://files.readme.io/b1345d9-chrome-printer.PNG "chrome-printer.PNG")

![2784](https://files.readme.io/b563596-20220525_074501.jpg "20220525_074501.jpg")

## Avery L6011 labels on A4 sheets

![701](https://files.readme.io/c04898e-Avery_L6011_A4.png "Avery_L6011_A4.png")
