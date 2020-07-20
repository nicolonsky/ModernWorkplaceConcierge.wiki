## Intune
The Modern Workplace Concierge exports Intune configuration with the following folder structure within a zip file:

```
IntuneConfig_nicolasuter.ch.zip
┣ DeviceCompliancePolicy/
┣ DeviceConfiguration/
┣ DeviceEnrollmentConfiguration/
┣ DeviceManagementScript/
┣ ManagedAppPolicy/
┣ RoleAssignments/
┣ RoleScopeTags/
┗ WindowsAutopilotDeploymentProfile/
```
* If you want to import only specific policies feel free to delete unwanted policies but make sure that you don't modify the folder structure.
* Also, make sure when re-generating the zip file to have the folder structure at the root of your zip and not nested in a subfolder.

## Conditional access

```
ConditionalAccessConfig_nicolasuter.ch.zip
┣ Admin protection - Azure management- Require MFA_a012a290.json
┣ Attack surface reduction - All apps- Block legacy protocols_1bfc93b5.json
┣ Attack surface reduction - All apps- Block unknown platforms_25dd7eaa.json
┗ Base protection - All apps- Require MFA or trusted device or trusted location_bf908ea1.json
```