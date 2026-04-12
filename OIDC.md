# OpenID Connect (OIDC) / SSO

Sentinel can use an external OpenID Connect provider for dashboard login (Authorization Code flow).
When OIDC is configured, the dashboard UI will show an OIDC login option in addition to local login.

## Enable OIDC in Sentinel (environment variables)

Set these on the `sentinel-server` container (or the Rust server process):

> **Note:** OIDC settings are read from the plain `OIDC_*` environment variables (not `OIDC_*_FILE` secrets).

| Variable | Example | Required | Description |
|----------|---------|----------|-------------|
| `OIDC_ISSUER_URL` | `https://auth.example.com/application/o/acme/` | yes | The **issuer URL** used for OIDC discovery (the provider’s `iss`). Sentinel performs discovery using this value. |
| `OIDC_CLIENT_ID` | `sentinel-dashboard` | yes | OIDC client id registered with your provider. |
| `OIDC_CLIENT_SECRET` | `...` | yes | OIDC client secret registered with your provider. |
| `OIDC_REDIRECT_URL` | `https://monitor.example.com/api/auth/oidc/callback` | yes | The exact redirect/callback URL to register in the provider (must match byte-for-byte). |
| `OIDC_SCOPES` | `openid profile email` | no | Space-separated scopes Sentinel requests. Default: `openid profile email`. |
| `OIDC_ADMIN_GROUP` | `SentinelAdmins` | no | If the ID token contains `groups` and one matches this value, the user gets role `admin`. |
| `OIDC_OPERATOR_GROUP` | `SentinelOperators` | no | If the ID token contains `groups` and one matches this value, the user gets role `operator`. |

### Notes about the `groups` claim

Sentinel assigns roles based on an ID token claim named `groups`:

- It looks for a JSON claim called `groups`.
- The claim is expected to be an array of strings (e.g. `["Admins","Ops"]`).
- If no `OIDC_ADMIN_GROUP` / `OIDC_OPERATOR_GROUP` match, the user defaults to role `viewer`.

If your provider uses a different claim name (common), configure a mapper so that the ID token includes a `groups` claim with group names.

## Provider setup checklist

In your OIDC provider, enable/configure:

1. **Authorization Code flow** (this is what Sentinel uses).
2. **Redirect/callback URL**: add `OIDC_REDIRECT_URL` as an allowed redirect.
3. **Issuer / discovery**:
   - `OIDC_ISSUER_URL` must correspond to the provider’s `iss` value in the ID token.
   - Ensure discovery works from the Sentinel server (network/DNS/access).
4. **ID token claims**:
   - Ensure the ID token includes `groups` as an array of group names.
   - Ensure the user/group values match `OIDC_ADMIN_GROUP` and/or `OIDC_OPERATOR_GROUP` exactly (string match).

## How Sentinel’s OIDC endpoints work

These routes exist on the Sentinel server:

- `GET /api/auth/oidc/login`
  - Redirects the browser to the provider’s authorization endpoint.
  - Sets short-lived cookies (`oidc_state`, `oidc_nonce`, and `oidc_return_to`) used during callback validation.
- `GET /api/auth/oidc/callback`
  - Validates the returned `state` and `nonce`.
  - Exchanges the authorization `code` for tokens.
  - Validates the ID token and creates a dashboard session cookie.

Both endpoints are unprotected (no dashboard cookie required yet).

## Reverse proxy / HTTPS requirements

OIDC login and session cookies depend on HTTPS detection:

- Sentinel enforces HTTPS by default (`ENFORCE_HTTPS=true`).
- If you are behind a reverse proxy, ensure the proxy sends `X-Forwarded-Proto: https` (and for WebSockets it may send `wss`).
- Cookies will be marked `Secure` when HTTPS is detected; wrong proxy headers can break login.

For local testing over plain HTTP, set `ENFORCE_HTTPS=false` and use an `OIDC_REDIRECT_URL` that matches what your provider allows for non-TLS dev.

## Role provisioning behavior

On first login via OIDC, Sentinel creates a local dashboard user row and records identity (`issuer`, `subject`).
After that, Sentinel does **not** overwrite roles on every login: it maps groups to a default role on first provision, then admins can manage roles in the app.

