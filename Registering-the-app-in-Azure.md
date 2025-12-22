In order to be able to query employee data via Graph API we need to do a few things in Azure. **You will need administrator privileges to do this.**

All of the information that you record from the below steps will be copied into your .env file.


### Step 1. Create an App Registration in Azure AD:

a. Go to Azure Portal > Azure Active Directory > App registrations

b. Click "New registration"

c. Name your app (e.g., "DB AutoOrgChart")

d. Select "Accounts in this organizational directory only"

e. No redirect URL needed for this application


### Step 2. Configure API Permissions:

a. In your app registration, go to "API permissions"

b. Click "Add a permission" > "Microsoft Graph" > "Application permissions"

c. Select User.Read.All

d. Click "Grant admin consent" (requires admin privileges)


### Step 3. Create Client Secret:

a. Go to "Certificates & secrets"

b. Click "New client secret"

c. Choose an expiration period

d. Copy the secret value IMMEDIATELY (it won't be shown again) **this is your 'AZURE_CLIENT_SECRET'**


### Step 4. Note Your IDs:

From the Overview page, copy:

- Application (client) ID **this is your 'AZURE_CLIENT_ID'** 

- Directory (tenant) ID **this is your 'AZURE_TENANT_ID'**


### Step 5. Populate the .env file with your information

See the wiki page for the .env file.