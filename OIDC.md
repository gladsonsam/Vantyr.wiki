# Single sign-on (OIDC)

People can sign in to the dashboard through Authentik or another OpenID Connect provider. Password sign-in keeps working next to it and can't be turned off.

> [!WARNING]
> Set `OIDC_ALLOWED_GROUPS`. If it is empty, everyone your provider accepts gets a Vantyr account, at least as a viewer. Viewers can watch screens and read typed text.

## Settings

All four required values must be set, or single sign-on stays off. Restart the server after a change.

| Setting | Required | Value |
| --- | --- | --- |
| `OIDC_ISSUER_URL` | Yes | The provider's issuer, exactly as it reports it, including any final `/`. |
| `OIDC_CLIENT_ID` | Yes | From the provider. |
| `OIDC_CLIENT_SECRET` | Yes | From the provider. |
| `OIDC_REDIRECT_URL` | Yes | `https://vantyr.example.com/api/auth/oidc/callback`. Register the same address at the provider. |
| `OIDC_ALLOWED_GROUPS` | No | Groups that may get an account, separated by commas or spaces. Group names with spaces don't work here. |
| `OIDC_ADMIN_GROUP` | No | Members become admins. One group. |
| `OIDC_OPERATOR_GROUP` | No | Members become operators. One group. |
| `OIDC_SCOPES` | No | Separated by spaces. Default: `openid profile email`. |
| `OIDC_AUTO_LOGIN` | No | `1` skips the Vantyr sign-in page. |

These are read from the environment only, so `OIDC_CLIENT_SECRET_FILE` does not work.

The home setup ignores these until you add [one extra file](Deployment#add-more-settings).

## Groups and roles

Vantyr reads the `groups` list in the provider's ID token. Names must match exactly, including capitals.

| Groups | Role |
| --- | --- |
| Contains the admin group | Admin |
| Contains the operator group | Operator |
| Neither | Viewer |

If you set allowed groups, include the admin and operator groups in them.

**Groups count only the first time someone signs in**, when the account is made. Later changes at the provider don't change the role or remove the account. An admin changes roles under **People > Manage > Change role**, and turns off **Can sign in** to shut someone out.

## Existing accounts

Vantyr does not match people by name or email. Someone with a local account gets a second one when they first use single sign-on. If both would have the same username, that sign-in fails.

To use the existing account instead, link it before their first sign-in:

1. Open **People**, then **Manage > Linked identities** for that person.
2. Enter the **Issuer** (the same as `OIDC_ISSUER_URL`) and the **Subject (sub)**, which is the person's ID at the provider.
3. Choose **Link identity**.

The account keeps its role and password. Keep at least one local admin, so you can get in when the provider is down.

## Automatic sign-in

With `OIDC_AUTO_LOGIN=1`, the dashboard goes straight to the provider. To reach the normal sign-in page, open:

```text
https://vantyr.example.com/?local=1
```

Signing out also stays on the sign-in page. If a try fails, that tab won't go to the provider again by itself.

Vantyr's own two-factor sign-in covers passwords only. Use your provider's for single sign-on.

## Example: Authentik

1. In Authentik, create the groups `vantyr-users` and `vantyr-admins`, and add people to them.
2. Create an application with an **OAuth2/OpenID** provider:
   - Client type: confidential.
   - Redirect URI: strict, `https://vantyr.example.com/api/auth/oidc/callback`.
   - Signing key: choose a certificate. Leave the encryption key empty.
   - Scopes: `openid`, `profile` and `email`. Authentik's own `profile` scope includes the groups.
3. Copy the client ID, the client secret and the **OpenID Configuration Issuer**.
4. Add this to Vantyr's `.env`:

   ```bash
   OIDC_ISSUER_URL=https://auth.example.com/application/o/vantyr/
   OIDC_CLIENT_ID=your-client-id
   OIDC_CLIENT_SECRET=your-client-secret
   OIDC_REDIRECT_URL=https://vantyr.example.com/api/auth/oidc/callback
   OIDC_ALLOWED_GROUPS=vantyr-users,vantyr-admins
   OIDC_ADMIN_GROUP=vantyr-admins
   ```

5. Recreate the server with `docker compose up -d`.
6. Choose **Sign in with Authentik**. The button says this for every provider.

The server must be able to reach Authentik itself, not only your browser.

## Import people from Authentik

This is optional. It copies Authentik's people into **People**, so you can choose who may sign in before they try.

| Setting | Value |
| --- | --- |
| `VANTYR_AUTHENTIK_DIRECTORY_TOKEN` | An Authentik API token. Use a separate account that may only view users, preview users and view this one provider. |
| `VANTYR_AUTHENTIK_DIRECTORY_PROVIDER_ID` | The number of the provider Vantyr signs in with. |

Single sign-on must already work, and the issuer must use `https://`.

When an admin opens **People**, Vantyr syncs if the last sync is more than five minutes old. **Sync Authentik** does it at once. It reads up to 1024 people.

- New people arrive as **viewer** with **Can sign in** off, whatever groups they are in. Existing accounts keep their role and access.
- **After the first import, single sign-on no longer creates accounts by itself**, and allowed groups no longer let new people in. Sync first, then turn on **Can sign in**.
- A person whose username is taken gets one that starts with `oidc-`.

## Errors

These appear as plain text in the browser.

| Message | Cause |
| --- | --- |
| `OIDC not configured` | One of the four required settings is missing or not passed to the container. |
| `Your account is not authorized to access this dashboard.` | The person is in none of the allowed groups, or the ID token has no `groups`. |
| `Sign-in has not been enabled for this person. Ask a parent to enable it.` | People were imported from Authentik, but not this one. Sync, then turn on **Can sign in**. |
| `Sign-in is not enabled for this person.` | **Can sign in** is off under **People**. |
| `Invalid state` or `Missing nonce` | The sign-in took over 10 minutes, or began on another address than the one in `OIDC_REDIRECT_URL`. Start again from the right address. |
| `Internal server error` | See the server log, below. |

For `Internal server error`, run `docker compose logs server` and look for:

| In the log | Cause |
| --- | --- |
| `Request failed` or `OIDC discovery failed` | The server can't reach the issuer, or doesn't trust its certificate. |
| `unexpected issuer URI` | `OIDC_ISSUER_URL` differs from what the provider reports. Check the final `/`. |
| `OIDC token exchange failed` | Often a wrong client secret. |
| `OIDC identity verification failed` | The ID token was not accepted. Check the signing key, and that `groups` is a list of at most 64 names. |
| `duplicate key` with `username` | A local account has that username. Link it, or change the local username. |

When a sync fails, **People** shows the reason:

| Message | Cause |
| --- | --- |
| `Authentik directory access was refused. Check its read permissions.` | The token is wrong or lacks a permission. |
| `Authentik provider needs configuration` | The provider ID is missing or not a number. |
| `Authentik directory must use this app’s sign-in provider` | The provider ID belongs to another application. |
