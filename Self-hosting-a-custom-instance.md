If you cannot use the tool from the public instance (because of legal and/or compliance reasons) you can deploy your own instance on Azure. Assuming that usage will be on a commercial basis donations are highly appreciated. 

## Deploy to Azure

[![Deploy to Azure](https://azurecomcdn.azureedge.net/mediahandler/acomblog/media/Default/blog/deploybutton.png)](https://azuredeploy.net/?repository=https://github.com/nicolonsky/ModernWorkplaceConcierge/tree/master)

<a href="http://armviz.io/#/?load=https://raw.githubusercontent.com/nicolonsky/ModernWorkplaceConcierge/dev/azuredeploy.json" target="_blank">
  <img src="http://armviz.io/visualizebutton.png"/>
</a>

## Azure AD App registration

In order to sign-in you users you need to create a multi tenant app registration in your tenant.

* Note down the URL of your Azure Web App ![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/SelfHosting/AppServiceURL.png)

* Create a new App registration. Make sure to select Multi-Tenant for the supported account types! Enter the previously collected URL as reply-url. ![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/SelfHosting/NewAppRegistration.png)

![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/SelfHosting/AppRegistrationMain.png)

![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/SelfHosting/AppIdTokens.png)

![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/SelfHosting/ClientSecret.png)

![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/SelfHosting/AppID.png)

![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/SelfHosting/WebAppSettings.png)

## Updating your instance
![](https://github.com/nicolonsky/ModernWorkplaceConcierge/blob/dev/Doc/SelfHosting/Update.png)

## Current limitations
* Version is always displayed as 1.0.0 for self-hosted instances
