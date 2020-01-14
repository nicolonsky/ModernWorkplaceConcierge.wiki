If you cannot use the public instance of the ModernWorkplaceConcierge (because of legal and/or compliance reasons) you can deploy an instance in your Azure tenant. When you intend to use the ModernWorkplaceConcierge on a commercial basis [donations are highly appreciated](https://www.paypal.com/cgi-bin/webscr?cmd=_s-xclick&hosted_button_id=3G942ADJY78QW&source=url). 

## Deploy to Azure
Deploy the ModernWorkplaceConcierge in your tenant. By default the free Azure app service plan is selected.

[![Deploy to Azure](https://azurecomcdn.azureedge.net/mediahandler/acomblog/media/Default/blog/deploybutton.png)](https://azuredeploy.net/?repository=https://github.com/nicolonsky/ModernWorkplaceConcierge/tree/master)

<a href="http://armviz.io/#/?load=https://raw.githubusercontent.com/nicolonsky/ModernWorkplaceConcierge/dev/azuredeploy.json" target="_blank">
  <img src="http://armviz.io/visualizebutton.png"/>
</a>

## Azure AD App registration

In order to sign-in you users you need to create a multi tenant app registration in your tenant.

* Note down the URL of your Azure Web App ![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/AppServiceURL.png)

* Create a new App registration ![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/NewAppRegistration.png)

* Make sure to select Multi-Tenant for the supported account types! Enter the previously collected URL as reply-url 
![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/AppRegistrationMain.png)

* Allow the app registration to issue ID tokens, enter {appurl}/Account/SignOut as signout-url.
![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/AppIdTokens.png)

* Create a new client secret and note it down
![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/ClientSecret.png)

* Note down your app ID
![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/AppID.png)

* Add the app ID, app secret and url you previously collected to your webapp configuration
![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/WebAppSettings.png)

* Try to sign-in and consent to the requested permissions
![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/Consent.png)

## Updating your instance
* To update your instance initiate a sync in the deployment center
![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/master/Doc/SelfHosting/Update.png)

## Current limitations
* Version is always displayed as 1.0.0 for self-hosted instances
