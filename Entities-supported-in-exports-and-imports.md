## Intune (MEM)
| Type        | Export        | Import  |Update |
| ------------- |:-------:| :------:|:-----:|
| Compliance policies<sup>4</sup> | x | x | x |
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

<sup>4</sup>Actions for noncompliance are overwritten with a default value of: "Mark as noncompliant immediately"

## Azure AD Conditional Access: 
| Type        | Export| Import  | Update |
| ----------- |:-----:| :-----: | :-----:|
| Conditional access policies | x | x | x |