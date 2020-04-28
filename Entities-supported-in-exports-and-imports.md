## Intune (MEM)
| Type        | Export        | Import  |Update (PATCH) | Permission |
| ------------- |-------------| ------|-----|------- |
| Compliance policies | x | x | x | DeviceManagementConfiguration.ReadWrite.All |
| Configuration profiles<sup>1</sup> | x | x | x | DeviceManagementConfiguration.ReadWrite.All |
| PowerShell scripts | x | x |  x | DeviceManagementConfiguration.ReadWrite.All |
| Windows 10 update rings | x | x | - | DeviceManagementConfiguration.ReadWrite.All |
| App protection policies<sup>2,3</sup> | x | x |  x | DeviceManagementApps.ReadWrite.All |
| App configuration policies | x | x | x | DeviceManagementApps.ReadWrite.All |
| Windows Autopilot deployment profiles | x | x | x | DeviceManagementServiceConfig.ReadWrite.All |
| Enrollment restrictions | x | - | - | DeviceManagementServiceConfig.ReadWrite.All |
| Windows enrollment settings | x | - |- | DeviceManagementServiceConfig.ReadWrite.All |
| Scope tags | x | -  |- | DeviceManagementServiceConfig.ReadWrite.All |

<sup>1</sup> Administrative Template Configurations are neither exported nor imported. See https://github.com/nicolonsky/ModernWorkplaceConcierge/issues/40

<sup>2</sup>Assigned apps for Windows Information Protection Policies targeting unmanaged devices are neither imported nor exported.

<sup>3</sup>Windows Information Protection Policies are not updated

## Azure AD Conditional Access: 
| Type        | Export           | Import  | Update (PATCH) | Permission |
| ------------- |-------------| -----| ----- | ----- |
| Conditional access policies<sup>1</sup> | x | x | x | Policy.ReadWrite.ConditionalAccess, Application.Read.All, Policy.Read.All,

<sup>1</sup> Micorosft Graph API has currently a bug with device states, you need to enable them through the portal.