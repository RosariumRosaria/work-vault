Sure thing, I can be of help here, I'll also link our documentation on this as a starter guide:

https://cdn.cdata.com/help/RSM/jdbc/pg_spoauthcustomappcreate.htm


**Azure Setup:**

To begin, the customer will need to set up a custom Entra ID App. To do so they'll need to navigate to their Azure portal, then to Azure Active Directory, and then to App Registrations.

_Screenshot_

Then the user will need to click **Add**, and set the following:

- **App Name:** Any name
- **Directory:** Multi Tenant
- **Redirect URL:** `http://localhost:33333` or another port

_Screenshot_

Then the user will need to configure API permissions. Navigate to **API Permissions → Add a permission → Microsoft Graph** and add the **delegated permissions** required for your SharePoint access (e.g., `Sites.Read.All`, `Files.Read.All`). Click **Grant admin consent** if required by the organization.

_Screenshot_

Next, navigate to **Certificates & Secrets → New client secret**. Set an expiration and copy the secret value immediately — it will not be shown again. This value will be used as the `OAuthClientSecret` in TDV.

_Screenshot_

Finally, note the **Application (client) ID** from the app's Overview page. This will be used as the `OAuthClientID`.

---

**Java Project:**

Due to limitations of TDV, interactive OAuth flows are impossible. To avoid this, we provide a Java project to complete the one-time flow to fetch the initial OAuth tokens. I've attached a version of this project made for SharePoint. 


---

**TDV Setup:**

Inside TDV, the user will need to set the following properties on the CData SharePoint data source:

- **AuthScheme:** `AzureAD`
- **Schema:** `REST` 
- **SharePointEdition:** `SharePointOnline`
- **URL:** The base URL of the Microsoft SharePoint site to connect to. 
- **InitiateOAuth:** `REFRESH` 
- **CallbackURL:** Must match the Redirect URL in the Azure, e.g. `http://localhost:33333`
- **OAuthClientID:** The Application (client) ID from the Azure app registration
- **OAuthClientSecret:** The client secret generated in Azure
- **OAuthSettingsLocation:** The file path where the driver will store OAuth tokens.

Once configured, TDV will refresh tokens to automatically as needed without requiring user interaction.