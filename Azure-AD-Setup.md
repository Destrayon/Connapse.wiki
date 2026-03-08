# Azure AD Setup

Connapse integrates with Azure AD (Microsoft Entra ID) using **OAuth2 authorization code + PKCE**. Users authenticate via a browser redirect to Microsoft's login page -- Connapse acts as a confidential client with defense-in-depth PKCE.

## Prerequisites

- An Azure AD (Microsoft Entra ID) tenant
- Permission to create app registrations in Azure AD
- Admin access to Connapse (for global settings configuration)

## How It Works

```
Admin registers an Azure AD app and configures ClientId + TenantId + ClientSecret
                           |
User clicks "Connect Azure" on their Profile page
                           |
Connapse generates PKCE code_verifier + code_challenge (S256)
                           |
Browser redirects to Azure AD authorize endpoint with PKCE challenge
                           |
User authenticates with Microsoft --> Azure returns authorization code
                           |
Connapse exchanges code for ID token (with client_secret + code_verifier)
                           |
ID token parsed for oid (Object ID) + tid (Tenant ID) + name
                           |
Identity linked -- user can now access Azure Blob containers
```

## Admin Configuration

### 1. Create an Azure AD App Registration

1. Open the [Azure Portal](https://portal.azure.com) > **Azure Active Directory** > **App registrations**
2. Click **New registration**
3. Configure:
   - **Name:** `Connapse`
   - **Supported account types:** Single tenant (this organization only)
   - **Redirect URI:** Select **Web** platform, enter `https://<your-connapse-host>/api/v1/auth/cloud/azure/callback`
4. Click **Register**
5. Copy the **Application (client) ID** and **Directory (tenant) ID**

> **Important:** Select the **Web** platform, not SPA. Connapse performs a server-side token exchange that requires client credentials.

### 2. Create a Client Secret

1. In your app registration, go to **Certificates & secrets**
2. Click **New client secret**
3. Set a description and expiry (e.g., 24 months)
4. Copy the **Value** immediately (it won't be shown again)

### 3. Configure in Connapse

1. Go to **Settings** > **Azure AD** tab
2. Enter:
   - **Client ID:** Application (client) ID from step 1
   - **Tenant ID:** Directory (tenant) ID from step 1
   - **Client Secret:** Secret value from step 2
3. Click **Test Connection** to verify the tenant is reachable
4. Click **Save Changes**

**What "Test Connection" does:** Fetches the Azure AD OIDC metadata endpoint (`/.well-known/openid-configuration`) to verify the tenant ID is valid. This does not validate the client secret.

### Settings Reference

| Field | Required | Description |
|-------|----------|-------------|
| Client ID | Yes | Application (client) ID from Azure AD app registration |
| Tenant ID | Yes | Directory (tenant) ID from Azure AD |
| Client Secret | Yes | Client secret value from Certificates & secrets |

**API:**
```http
GET  /api/settings/azuread
PUT  /api/settings/azuread
POST /api/settings/test-connection   # category: "azuread"
```

## User Flow

### 1. Connect Azure

1. Navigate to your **Profile** page (click your username in the navigation)
2. In the **Cloud Identities** section, find the **Microsoft Azure** card
3. Click **Connect Azure**

### 2. Authenticate

Your browser redirects to Microsoft's login page:
1. Sign in with your Microsoft account
2. Grant consent if prompted (scopes: `openid profile`)
3. You're automatically redirected back to Connapse

### 3. Identity Linked

After authentication, the Profile page shows:
- **Display Name** -- from the `name` claim
- **Tenant ID** -- your Azure AD directory
- **Object ID** -- your unique identifier in Azure AD
- **Connected date** / **Last used date**

### 4. Disconnect

1. On the Profile page, click **Disconnect** on the Azure card
2. Confirm the disconnection
3. Cached scope entries are evicted immediately

## Scope Enforcement

When you access an Azure Blob container, Connapse checks your linked Azure identity:

1. **Identity Check:** Your Object ID is retrieved from the stored cloud identity
2. **Connectivity Verification:** Connapse verifies the Azure Blob container is accessible
3. **Prefix Scoping:** Access is granted to the configured prefix (or full container if no prefix)
4. **Scope Cache:** Results are cached per user + container (15-min allow TTL, 5-min deny TTL)
5. **Cache Eviction:** Disconnecting your identity immediately evicts all cached entries

**Affected endpoints:** document upload/download/delete, search, folder listing, sync trigger.

## Security Details

### PKCE (Proof Key for Code Exchange)

Even though Connapse is a confidential client (has a client secret), it also sends PKCE parameters for defense in depth:

- **code_verifier:** 32 random bytes, Base64-URL encoded
- **code_challenge:** SHA256 of the code_verifier, Base64-URL encoded
- **Method:** S256

The code_verifier is stored in an HttpOnly, Secure cookie (`__connapse_az_pkce`) during the authorization flow.

### CSRF Protection

A random state parameter is stored in an HttpOnly, Secure cookie (`__connapse_az_state`). The callback validates state before processing.

Both cookies: HttpOnly, Secure, SameSite=Lax, 10-minute TTL, scoped to `/api/v1/auth/cloud/azure`.

### Token Exchange

The exchange sends **both** `client_secret` and `code_verifier`:
- `client_secret` proves client identity (confidential client)
- `code_verifier` proves the request originated from this session (PKCE)

The ID token is parsed for claims (`oid`, `tid`, `name`) without external JWKS validation -- the Azure token endpoint is the authoritative source.

## Troubleshooting

### "Azure AD is not configured"
An admin must set Client ID, Tenant ID, and Client Secret in Settings > Azure AD.

### Test Connection fails
Verify:
- The Tenant ID is a valid GUID from your Azure AD directory
- Network access to `login.microsoftonline.com` is not blocked

### "Invalid or expired state parameter"
The CSRF state cookie expired (10-minute TTL). Try connecting again. Also check:
- Cookies are enabled for your Connapse domain
- Your browser isn't blocking HttpOnly cookies

### "Missing PKCE code verifier"
The PKCE cookie was not preserved. Ensure:
- Cookies are enabled
- You're accessing Connapse over HTTPS (Secure cookies require HTTPS)
- Browser is not in strict privacy mode

### Token exchange fails with 401
The client secret is invalid or expired. Generate a new secret in the Azure portal and update Connapse settings.

### "Azure ID token missing 'oid' claim"
Ensure:
- The `openid` and `profile` scopes are granted
- The app registration uses the **Web** platform (not SPA)

### Azure Blob container access denied after connecting
- Verify the user has appropriate RBAC roles (e.g., `Storage Blob Data Reader`)
- Check the connector config has the correct `storageAccountName` and `containerName`
- Scope cache expires after 15 minutes -- wait or disconnect/reconnect
- If using managed identity, verify `managedIdentityClientId` is correct
