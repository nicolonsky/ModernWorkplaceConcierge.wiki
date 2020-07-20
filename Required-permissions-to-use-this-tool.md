The Modern Workplace Concierge requires an enterprise application in your Azure AD tenant which asks for the delegated permissions listed on this [page](https://mwconcierge.azurewebsites.net/About). Initially, consent from a global administrator is required (only to register the app).

![image](https://user-images.githubusercontent.com/32899754/87932918-9a3ad300-ca8c-11ea-8522-4f222c5f3495.png)

Afterwards, the app works with delegated permissions which means that all actions are performed on behalf of the signed-in user. Therefore your account needs to have appropriate permissions like an Intune or Conditional Access administrator role.

