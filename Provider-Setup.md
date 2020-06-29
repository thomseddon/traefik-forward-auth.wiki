
# General Settings

## Redirect URIs

When you setup any auth provider, the provider should ask for valid/authorised "Redirect URIs". You should enter all the hosts you will allow authentication from, appended with the `url-path` (e.g. `https://app.example.com/_oauth`).

By default, when not using Auth Host Mode, this will be every host in your setup (e.g. `https://app1.example.com/_oauth`, `https://app2.example.com/_oauth`)
If you are using Auth Host Mode, this will just be your `auth-host` (e.g. `https://auth.example.com/_oauth`)

# Providers

## Google

You can obtain your client credentials from the developer console: https://console.developers.google.com
Create a new project then search for and select "Credentials" in the search bar. Fill out the "OAuth Consent Screen" tab. Click "Create Credentials" > "OAuth client ID". Select "Web Application", fill in the name of your app, skip "Authorized JavaScript origins" and fill "Authorized redirect URIs" as per the details in [General Settings](#general-settings) above.

Use the `google` provider and set `providers.google.client-id` and `providers.google.client-secret` config options.

## Microsoft

You should obtain your client credentials by registering an app in the Azure Portal [App Registrations](https://go.microsoft.com/fwlink/?linkid=2083908), full details of this process can be found here: https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app

Once you have your credentials, use the `oidc` provider and set `providers.oidc.issuer-url` to `https://login.microsoftonline.com/{tenant}/v2.0`, where `{tenant}` can be one of ([source](https://docs.microsoft.com/en-us/azure/active-directory/develop/v2-protocols-oidc)):

| `{tenant}`                                                              | Description                                                                                                                                                                                                                                                                                                                         |
|---------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `common`                                                              | Users with both a personal Microsoft account and a work or school account from Azure AD can sign in to the application.                                                                                                                                                                                                                                                                                                                         |
| `organizations`                                                       | Only users with work or school accounts from Azure AD can sign in to the application.                                                                                                                                                                                                                                                                                                                                                           |
| `consumers`                                                           | Only users with a personal Microsoft account can sign in to the application.                                                                                                                                                                                                                                                                                                                                                                    |
| `8eaef023-2b34-4da1-9baa-8bc8c9d6a490`   or   `contoso.onmicrosoft.com` | Only users from a specific Azure AD tenant (whether they are members in the directory with a work or school account, or they are guests in the directory with a personal Microsoft account) can sign in to the application. Either the friendly domain name of the Azure AD tenant or the tenant's GUID identifier can be used. You can also use the consumer tenant, `9188040d-6c67-4c5b-b112-36a304b66dad`, in place of the consumers tenant. |

You must also set the `providers.oidc.client-id` and `providers.oidc.client-secret` config options.

## Gitea

Use the `generic-oauth` provider and set the following config options:

| Config Option | Value |
|----------------------------------|-------|
| `providers.generic-oauth.auth-url` | `<gitea url>/login/oauth/authorize` |
| `providers.generic-oauth.token-url` | `<gitea url>/login/oauth/access_token` |
| `providers.generic-oauth.user-url` | `<gitea url>/api/v1/user` |
| `providers.generic-oauth.client-id` | `<gitea client id>` |
| `providers.generic-oauth.client-secret` | `<gitea client secret>` |
| `providers.generic-oauth.token-style` | `query` |

## Github

You only need to register an "OAuth Application" (as opposed to a full "Github Application"), which you can do here: https://github.com/settings/applications/new

Add your redirect URIs under "User authorization callback URL".

Use the `generic-oauth` provider and set the following config options:

| Config Option | Value |
|----------------------------------|-------|
| `providers.generic-oauth.auth-url` | `https://github.com/login/oauth/authorize` |
| `providers.generic-oauth.token-url` | `https://github.com/login/oauth/access_token` |
| `providers.generic-oauth.user-url` | `https://api.github.com/user` |
| `providers.generic-oauth.client-id` | `<github client id>` |
| `providers.generic-oauth.client-secret` | `<github client secret>` |

Note: as per [Github's documentation](https://developer.github.com/v3/users/#get-a-user), their `/user` endpoint only returns the user's email if it's publicly visible. As such, you will not be able to use the User Restriction features with the Github provider, unless all your users have their email addresses public.
