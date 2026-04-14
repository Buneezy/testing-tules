---
title: Webhook Integration
excerpt: ''
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
  pages:
    - type: basic
      slug: asset-tags
      title: Asset Tags
---
Snipe-IT allows integration with Slack, Google Workspaces, Microsoft Teams, or other arbitrary compatible webhooks, which will allow you to get notifications to a specified channel when someone checks an asset, license, component or consumable in or out. 

To configure your Snipe-IT installation with Slack integration, go to `Admin > Settings`, and click on the `Integrations` section. 

![](https://files.readme.io/bbf29b6-Screen_Shot_2018-06-21_at_7.47.19_AM.png "Screen Shot 2018-06-21 at 7.47.19 AM.png")

If you're using Slack, you'll need to [create an incoming Slack webhook integration](https://my.slack.com/services/new/incoming-webhook) in your Integrations page on the Slack website, and then grab the endpoint that Slack provides you. Paste that URL into the Slack Endpoint field, and then select a valid Slack channel (this should start with `#`, like `#IT-ops`).

You can use the "Test Integration" button ONLY after you've saved your initial Slack settings.
