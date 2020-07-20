## Intune (MEM)
| Type        | Export        | Import  |Update |
| ------------- |:-------:| :------:|:-----:|
| Compliance policies | x | x | x |
| Configuration profiles| x | x | x |
| Administrative templates| x | x | - |
| PowerShell scripts | x | x |  x |
| Windows 10 update rings | x | x | - |
| App protection policies<sup>2,3</sup> | x | x |  x |
| App configuration policies | x | x | x |
| Windows Autopilot deployment profiles | x | x | x | 
| Scope tags | x | x  |- |
| Custom roles | x | x  | x |
| Enrollment restrictions | x | - | - | 
| Windows enrollment settings<sup>1</sup> | x | - |- |

<sup>1</sup> Contains configuration like Windows Hello for Business default settings

<sup>2</sup>Assigned apps for Windows Information Protection Policies targeting unmanaged devices are neither imported nor exported.

<sup>3</sup>Windows Information Protection Policies are not updated.

## Azure AD Conditional Access: 
| Type        | Export| Import  | Update |
| ----------- |:-----:| :-----: | :-----:|
| Conditional access policies | x | x | x |