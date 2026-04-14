---
title: SAML
excerpt: Configuration guidelines for SAML Single-Sign On (SSO) support
deprecated: false
hidden: false
metadata:
  title: ''
  description: ''
  robots: index
next:
  description: ''
---
> ❗️ TLS Security Warning
>
> If your Snipe-IT instance is not secured by TLS (formerly SSL) and you are using these settings to secure your installation, we HIGHLY recommend you stop here and instead first setup TLS for your instance. Almost always, unless you know what you are doing, an administrator's time would be better spent securing their Snipe-IT installation with TLS before using SAML.

> 📘 Just-in-Time (JIT) Provisioning
>
> **SAML can only authenticate a user in Snipe-IT if the user exists in Snipe-IT.** We do not attempt to create a user on SAML login. This means that if a user exists in your SAML directory but NOT in Snipe-IT, that user will not be able to login to Snipe-IT with SAML. We typically recommend using the [LDAP](https://snipe-it.readme.io/docs/ldap-sync-login) sync or [SCIM](/docs/scim) to pull your users in, then SAML to authenticate them.
>
> For most cases, JIT provisioning kinda doesn't make sense in this scenario, since a newly created, unprivileged user wouldn't only be able to see the assets assigned to them, and if they didn't exist before, they wouldn't have anything assigned to them anyway.

Snipe-IT includes the ability to integrate SAML (Security Assertion Markup Language) for login, which will allow you to login using third-party services such as Azure AD, Google Workspace, Okta, OneLogin, Jumpcloud, and many other standards based SAML Identity Providers (IdP).

<Image align="center" width="100%" src="https://files.readme.io/243b57a-Screen_Shot_2020-10-22_at_7.05.01_PM.png" />

![](https://files.readme.io/1d8217d-Screen_Shot_2020-10-22_at_7.05.10_PM.png "Screen Shot 2020-10-22 at 7.05.10 PM.png")

## General Steps

* Configure SAML values at IdP (Entity-ID, Assertion Consumer Service (ACS) URL, Single Logout Service (SLS) URL)
* Download IdP Metadata or Get IdP Metadata URL
* Upload IdP Metadatafile or Paste IdP Metadata URL to Snipe-IT SAML settings
* *(Optional)* Add additional custom config to Snipe-IT SAML settings. If you're having trouble getting SAML to work, try adding `baseurl=https://assets.example.com/saml/` (with your SAML url) here.

## Snipe-IT SAML settings

**Attribute Mapping - Username**

It is possible to override the default setting which is to use the value from the `NameID` response element to match against the username of existing users. If your IdP uses another element in the SAML response, set that value here.

Relevant example from SAML response:

```xml
<Subject>
    <NameID Format="urn:oasis:names:tc:SAML:1.1:nameid-format:emailAddress">email.address@example.com</NameID>
    <SubjectConfirmation Method="urn:oasis:names:tc:SAML:2.0:cm:bearer">
        <SubjectConfirmationData InResponseTo="ONELOGIN_..." NotOnOrAfter="2020-10-01T00:00:00.000Z" Recipient="https://assets.example.com/saml/acs"/>
    </SubjectConfirmation>
</Subject>
```

If you have existing users configured in Snipe-IT, make sure that their usernames match the value of the `NameID` element!

**SAML Force Login**

When this checkbox is enabled, you will not see a login form of Snipe-IT anymore when you go to the Snipe-IT website. Instead it will redirect you directly to the IdP SAML Login.

When you need to see the login form of Snipe-IT to login with an existing user without SAML login, you could add the following query parameter to your Snipe-IT URL: `/login?nosaml`:

`https://assets.example.com/login?nosaml`

This might be useful when there are some technical problems with your IdP to be able to sill login to Snipe-IT. For this scenario, make sure that there is an "admin" user in the Snipe-IT user database, who does not login via SAML.

**SAML Single Log Out**

When this checkbox is enabled, then Snipe-IT will send a logout request to your IdP when you click on the `Logout` button in Snipe-IT.

This will cause the user to be first redirected to the IdP on logout. Leave unchecked if the IdP doesn't correctly support SP-initiated SAML SLO.

**SAML Custom Settings**

Here you can add custom settings to adjust the configuration of the underlaying library which provides the SAML functionality.

Values are defined as ***key-value pairs*** like the following: `key=value`

Config values are (some may be missing) ([Source](https://github.com/onelogin/php-saml/blob/master/lib/Saml2/Settings.php))

| Config Values                    |
| :------------------------------- |
| `strict=true\\|false`            |
| `baseurl=...`                    |
| `debug=true\\|false`             |
| `sp.anySpConfig=...`             |
| `idp.anyIdpConfig=...`           |
| `security.anySecurityConfig=...` |

When you run Snipe-IT behind a reverse proxy the following property might be necessary: `baseurl=https://assets.example.com/saml`

## Advanced SAML Settings (Security and Encryption)

A few options in the "SAML Custom Settings" can be useful if you're implementing a high-security setup. When implemented, Snipe-IT will use the *same* certificates for all signing and encryption. Changing any of these settings will change the contents of the Snipe-IT Metadata XML, so if your IdP is not directly referencing the Metadata URL, you will need to re-download the Metadata and re-present it to your IdP after changing these settings.

`security.authnRequestsSigned=true` - This will activate signed authorization requests.

`security.wantAssertionsEncrypted=true` - This means that Snipe-IT will require that any assertions coming from your Identity Provider (IdP) **must** be encrypted.

`security.wantAssertionsSigned=true` - This will make Snipe-IT require that any assertions sent by your Identity Provider **must** be digitally signed.

`security.wantNameIdEncrypted=true` - This will make Snipe-IT require that the `NameId` that is sent from the IdP **must** be encrypted.

`security.logoutResponseSigned=false` - This will remove the requirement that Single Logout Service (SLO/SLS) requests be signed. Try setting this if a logout from your Snipe-IT instance results in an error in your `laravel.log` file like:

```
There was an error with SAML SLS: invalid_logout_response  
Reason: Signature validation failed. Logout Response rejected  
```

`security.wantNameId=false` - if you're using some other attribute *other* than NameID to transfer usernames, *and* your identity provider isn't even sending NameID's at all, this setting may help.

## Debug SAML Settings

When you need to check the SAML response which is received by Snipe-IT, a simple workaround might be to use the developer tools of your browser.

After configuring your SAML config in Snipe-IT, just go to an incognito tab, open the devloper tools (mostly with F12) and go to the "network" tab. 

Now open your Snipe-IT website and wait that the login of your IdP is shown. Login in with your IdP credentials and wait until you are redirected back to your Snipe-IT instance.

Now check the entries of your developer tools "network" tab. There should be an entry for "acs" or "saml/acs", which represents the redirect from your IdP to your callback URL which includes the SAML Response as body parameter. Click on the entry and scroll down in the entry's details to the request body and copy the value of the parameter `SAMLResponse`.

The value is base64 encoded, so find a tool which could decode it (I would not suggest to do this online, because the value contains a valid access token for your user at your IdP!). When you have decoded it you have the SAML response in XML format :)

Hint: Works in Google Chrome, and other browsers may work the same way

## Azure AD as SAML Identity Provider

Add an "Azure AD SAML Toolkit" app to your Enterprise apps in Azure AD, and edit the "Single Sign On" page, choosing SAML as the method. Edit the first section with the values below, substituting your own domains.

| Key                                    | Value                                 |
| :------------------------------------- | :------------------------------------ |
| `Entity-ID`                            | `https://assets.example.com`          |
| `Assertion Consumer Service (ACS) URL` | `https://assets.example.com/saml/acs` |
| `Single Logout Service (SLS) URL`      | `https://assets.example.com/saml/sls` |
| `Sign on URL`                          | `https://assets.example.com`          |

Azure will automatically configure a certificate for you to sign the SAML responses. This is included in the metadata file which you download from Azure and upload into the Snipe-IT SAML settings.

Download this metadata once you have filled in all of the above information, by clicking the "Federation Metadata XML" download link. Upload it into Snipe-IT.

Finally, add the users that are allowed to sign in via SAML to the Azure AD app under Users and Groups. If you miss this step, users will receive an error if they try and sign in via SAML.

Alternatively, if you would like to manage user assignment in Azure AD in a different way, refer to this documentation from Microsoft.\
[https://docs.microsoft.com/en-us/azure/active-directory/manage-apps/ways-users-get-assigned-to-applications](https://docs.microsoft.com/en-us/azure/active-directory/manage-apps/ways-users-get-assigned-to-applications) 

### Azure SAML Single Logout Service (SLO / SLS)

To enable SAML SLO Service on Azure in versions of Snipe-IT at version 5.1.2-pre or later, make sure to add:

`retrieveParametersFromServer=true`

to the *SAML Custom Settings* text box near the bottom of the SAML Settings page.

### Using `username` as NameId in Azure (as opposed to email-addresses like `userprincipalname`)

> ❗️ Important Security Note
>
> If your Azure AD tenant allows external or guest users, and you allow *all* authenticated users to sign-in via SAML in Azure AD, it is recommended for security reasons that you do NOT implement this truncated username functionality. This is because any guest with a duplicate non-guest username that exists in your directory will be accepted by the application, and logged in. For example, this could allow `jsmith@anydomain.com` to login as `jsmith@yourorganization.com` as they share the same `jsmith` username.
>
> Instead, you should configure Snipe IT usernames as full email addresses.

In "User Attributes & Claims", for Unique User Identifier (Name ID), you need to add a "Transformation." Pick Trim(), then pick 'Trailing'. For 'Value', type '@yourdomain.com' (for whatever domain you need to 'trim' off of the userprincipalname). If your Azure AD uses multiple domains, you can add multiple transformations to remove each of the domains.

This will ensure that Azure sends just the username-portion of the email address over to Snipe-IT, rather than the full address. If that username-portion matches the username field of a Snipe-IT user, the user will be logged in to Snipe-IT.

Enter \`Username" into the "Attibute Mapping - Username" field.

### Additional Azure AD Troubleshooting

#### Azure AD x509 Error

If you see an error like:

> Sorry, but we're having trouble signing you in.
>
> AADSTS75011: Authentication method 'X509, MultiFactor' by which the user authenticated with the service doesn't match requested authentication method 'Password, ProtectedTransport'. Contact the Snipe-IT application owner.

or

> Sorry, but we're having trouble signing you in.
>
> AADSTS75011: Authentication method 'Multifactor, Fido' by which the user authenticated with the service doesn't match requested authentication method 'Password, ProtectedTransport'. Contact the Snipe-IT application owner.

**For passwordless authentication, add`security.requestedAuthnContext=false` to the "SAML Custom Settings" text box near the bottom of the SAML settings page. This should resolve the error.**

## Okta as SAML Identity Provider:

* In Snipe-IT, check the SAML Enabled checkbox and save.
* Create a new Application in Okta (select web and SAML 2.0).

![](https://files.readme.io/68c5072-Screen_Shot_2022-06-13_at_2_17_52_PM.png "Screen_Shot_2022-06-13_at_2_17_52_PM.png")

![](https://files.readme.io/c25ef55-Screen_Shot_2022-06-13_at_2_18_47_PM.png "Screen_Shot_2022-06-13_at_2_18_47_PM.png")

* Add the **Assertion Consumer Service (ACS) URL** from snipe settings to the **Single sign on URL** field in Okta.
* Add the **Entity ID** from snipe to the **Audience URI (SP Entity ID)** field in Okta.
* Please be sure to select an appropriate Application username! It should match the usernames you use in Snipe-IT

![](https://files.readme.io/10aecdf-3afa17e-Screen_Shot_2022-06-13_at_2_19_53_PM.png "3afa17e-Screen_Shot_2022-06-13_at_2_19_53_PM.png")

* Click next.
* Select the Sign On tab and click on "View Setup Instructions"

![](https://files.readme.io/4f4f797-Screen_Shot_2022-06-13_at_2_22_07_PM.png "Screen_Shot_2022-06-13_at_2_22_07_PM.png")

* Copy the IDP Metada from the setup instructions and paste it to **SAML IdP Metadata** in Snipe-IT.

![](https://files.readme.io/53e769a-Screen_Shot_2022-06-13_at_2_22_43_PM.png "Screen_Shot_2022-06-13_at_2_22_43_PM.png")

After testing the SAML login (do not forget to assign your application in Okta to accounts that should be able to login to Snipe) you can select the **Make SAML the primary login** to bypass classic login.

## Google as SAML Identity Provider

Google *only* will allow you to authenticate via full email address, *not* "short usernames".

TLS on your Snipe-IT server is required - the SSO federation will fail otherwise. This is a Google requirement.

Follow Google's directions here: [https://support.google.com/a/answer/6087519?hl=en\&ref\_topic=7559288](https://support.google.com/a/answer/6087519?hl=en\&ref_topic=7559288)

First, go to [https://admin.google.com](https://admin.google.com), and navigate to "Web and Mobile Apps"

![](https://files.readme.io/57423cc-Screen_Shot_2022-02-11_at_3.54.19_PM.png "Screen Shot 2022-02-11 at 3.54.19 PM.png")

Click Add App > Add custom SAML App

![](https://files.readme.io/511f26d-Screen_Shot_2022-02-11_at_3.55.41_PM.png "Screen Shot 2022-02-11 at 3.55.41 PM.png")

![](https://files.readme.io/93ab6e9-Screen_Shot_2022-02-11_at_3.55.53_PM.png "Screen Shot 2022-02-11 at 3.55.53 PM.png")

Give the app a useful name ("Snipe-IT" is probably a good choice), and an optional description and icon if you like.

When you get to the Google Identity Provider details, choose to 'download the IdP Metadata'. 

![](https://files.readme.io/1f16825-Screen_Shot_2022-02-11_at_3.59.23_PM.png "Screen Shot 2022-02-11 at 3.59.23 PM.png")

Open that file in a text editor, and paste its contents into the Snipe-IT textarea that says "SAMl IdP Metadata". Turn on Make sure to check "SAML enabled" and click save - then you'll see values for the Entity-ID, ACS URL and the SLS URL. 

![](https://files.readme.io/634f4cd-Screen_Shot_2022-02-11_at_4.00.40_PM.png "Screen Shot 2022-02-11 at 4.00.40 PM.png")

Paste those values into the appropriate fields in the Google setup. When prompted for "Additional attributes" you don't need any.

Click Finish. **Then, make sure to enable your Google SAML App for all users in your organization** (or whichever subset you choose). 

![](https://files.readme.io/b89c6a6-Screen_Shot_2022-02-11_at_4.15.29_PM.png "Screen Shot 2022-02-11 at 4.15.29 PM.png")

![](https://files.readme.io/f8c9a2b-Screen_Shot_2022-02-11_at_4.17.43_PM.png "Screen Shot 2022-02-11 at 4.17.43 PM.png")

Click 'ON for everyone' and click 'SAVE'

Please note that it can take up to 24 hours for Google's setup process to complete!

### Additional Google Troubleshooting

#### "Not a SAML app" error message

This usually means you have to wait for Google to finish setting up your App. Please be patient, as this can take up to 24 hours!

## Shibboleth as SAML Identity Provider:

You may wish to use: `urn:oid:1.3.6.1.4.1.5923.1.1.1.6` as your "Attribute Mapping - Username" if you are not identifying users by NameId.

You may also need to set `security.requestedAuthnContext=false` in the "SAML Custom Settings" field.
