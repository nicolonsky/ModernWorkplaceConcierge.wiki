## Intune (MEM)
| Type        | Export        | Import  |Update | Permission |
| ------------- |:-------:| :------:|:-----:|------- |
|<pre>Compliance policies<pre> | x | x | x | DeviceManagementConfiguration.ReadWrite.All |
|<pre>Configuration profiles<sup>1</sup><pre> | x | x | x | DeviceManagementConfiguration.ReadWrite.All |
|<pre>PowerShell scripts<pre> | x | x |  x | DeviceManagementConfiguration.ReadWrite.All |
|<pre>Windows 10 update rings<pre> | x | x | - | DeviceManagementConfiguration.ReadWrite.All |
|<pre>App protection policies<sup>2,3</sup><pre> | x | x |  x | DeviceManagementApps.ReadWrite.All |
|<pre>App configuration policies<pre> | x | x | x | DeviceManagementApps.ReadWrite.All |
|<pre>Windows Autopilot deployment profiles<pre> | x | x | x | DeviceManagementServiceConfig.ReadWrite.All |
|<pre>Enrollment restrictions<pre> | x | - | - | DeviceManagementServiceConfig.ReadWrite.All |
|<pre>Windows enrollment settings<pre> | x | - |- | DeviceManagementServiceConfig.ReadWrite.All |
|<pre>Scope tags<pre> | x | -  |- | DeviceManagementServiceConfig.ReadWrite.All |

<sup>1</sup> Administrative Template Configurations are neither exported nor imported. See https://github.com/nicolonsky/ModernWorkplaceConcierge/issues/40

<sup>2</sup>Assigned apps for Windows Information Protection Policies targeting unmanaged devices are neither imported nor exported.

<sup>3</sup>Windows Information Protection Policies are not updated

## Azure AD Conditional Access: 
| Type        | Export           | Import  | Update (PATCH) | Permission |
| ------------- |:---------:| :-----:| :-----: | ----- |
| <pre>Conditional access policies</pre> | x | x | x | Policy.ReadWrite.ConditionalAccess, Application.Read.All, Policy.Read.All |