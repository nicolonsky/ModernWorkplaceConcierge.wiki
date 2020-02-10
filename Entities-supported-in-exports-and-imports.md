The Modern Workplace Concierge supports exporting and importing the following entities.

### Intune (MEM)
| Type        | Export           | Import  |
| ------------- |-------------| -----|
| Compliance policies | x | x |
| Configuration profiles | x | x |
| PowerShell scripts | x | x |
| Windows 10 update rings | x | x |
| App protection policies* | x | x |
| App configuration policies | x | x |
| Windows Autopilot deployment profiles | x | x |
| Enrollment restrictions | x |  |
| Windows enrollment settings | x |  |
| Scope tags | x |  |

*Assigned apps for Windows Information Protection Policies targeting unmanaged devices are neither imported nor exported

#### Non-configuration exports
| Type        | Export           | Import  |
| ------------- |-------------| -----|
| PowerShell scripts in *.ps1 format | x |  |
| Offline autopilot profiles | x |  |

### Azure AD configuration: 
| Type        | Export           | Import  |
| ------------- |-------------| -----|
| Conditional access policies | x | x |

### Office 365 Planner
| Type        | Export           | Import  |
| ------------- |-------------| -----|
| Exported trello boards in *.json format |  | x |