Having a .env file allows you to store your keys and client secrets in a single location that isn't hardcoded or visible to anyone that looks at the code.

### Utilise .env.template

In your cloned repo you'll see a file called '.env.template'. Open this file and save a new version (to the same folder) naming it '.env', then edit the .env file with notepad/notepad++/whatever. You will see the following 5 variables:

```
AZURE_TENANT_ID=your-tenant-id

AZURE_CLIENT_ID=your-client-id

AZURE_CLIENT_SECRET=your-client-secret

TOP_LEVEL_USER_EMAIL=ceo@yourcompany.com

TOP_LEVEL_USER_ID=optional-user-id
```

<img width="709" height="363" alt="image" src="https://github.com/user-attachments/assets/57d51dd5-c8a3-4f4c-89ac-ba2ad1d73747" />

### Azure variables
To obtain the first three variables (Tenant ID, Client ID and Client Secret) please check [this wiki page.](https://github.com/jaffster595/DB-Auto-Org-Chart/wiki/Registering-the-app-in-Azure)

### Top level user variables

Your top level user will be the person that appears at the very top of your Org Chart. It must be an individual and they must have a clear reporting line below them, utilising the 'Manager' field in Azure AD.

The two bits of information we need are the e-mail address of the top level user and their user ID. To do so, you need to open Azure AD/Entra and locate your top level user, open their 'properties' tab and get the following bits of info:

<img width="942" height="682" alt="image" src="https://github.com/user-attachments/assets/6b3066bc-0376-462e-bdee-7c6f67834cbb" />

Populate those two bits of information into the last 2 variables in the .env file.