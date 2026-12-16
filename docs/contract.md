# Token contract

What every ELEXAI service checks before it trusts a request. The Python and
PHP packages and the MediaWiki extension implement exactly this. A new
implementation, for example in Node.js, must too.

## Tokens

The ELEXAI Keycloak realm issues the tokens: OAuth 2 access tokens, as JWTs
signed with RS256. A service accepts a token only if all of these hold:

| Check | Rule |
| --- | --- |
| Algorithm | The header's `alg` is in the allowed list, which is `RS256` by default. Never accept `none` or HMAC. |
| Signature | Verified with the realm key named by the header's `kid`. Keys come from the realm's JWKS (`jwks_uri` in `<issuer>/.well-known/openid-configuration`). Only keys with `"use": "sig"` count. |
| Required claims | `exp`, `iat`, `iss` and `sub` are present and not null. |
| Expiry | `exp` is in the future, with a leeway of 30 seconds by default. |
| Issuer | `iss` equals the configured issuer exactly, for example `https://auth.elex.is/realms/elexai` (no trailing slash). |
| Audience | `aud`, a string or a list, contains the service's own client ID. Skipping this check is only for tests. |

Signing keys are cached for 5 minutes. A token with an unknown `kid`
refreshes the cache once, because Keycloak may have rotated its keys. Such
refreshes are limited to one every 30 seconds.

Failing to fetch keys counts as an invalid token. It never lets the request
through.

## The user

| Field | Claim |
| --- | --- |
| `sub` | `sub`: stable ID, the same in every service. Key stored data on this. |
| `username` | `preferred_username` |
| `email` | `email` |
| `name` | `name` |
| `roles` | Union of `roles` (flat claim, only from clients with a mapper for it, such as `portal`) and `realm_access.roles` (Keycloak default, in every access token) |
| `groups` | `groups`, without the leading `/` of Keycloak group paths |
| `claims` | All claims, for anything else |

`roles` holds both kinds of realm role: the **roles** people are granted
(`user`, `lexicographer`, ...) and the **permissions** those roles include,
named `<service>:<action>` (`linkingtk:link`, ...). Keycloak expands composite
roles into the token, so no lookup is needed. Services should check
permissions, so that which roles include them can change without touching the
service. Both are described in the
[portal README](https://github.com/elexis-eu/elexai-portal#43-roles).

## Requests

The token comes in the `Authorization` header as `Bearer <token>`. The scheme
is case-insensitive.

The guard (`protect`, `protect_wsgi`, `Guard`) decides each request in this
order:

1. **Skipped:** `OPTIONS` requests (CORS preflights) and public paths. A public
   entry that ends in `/` is a prefix; any other entry must equal the path.
2. **No bearer token:** 401 `invalid_request`. In *optional* mode, a request
   with no `Authorization` header at all passes through anonymously. A
   different scheme, such as `Basic`, is still refused.
3. **Invalid token:** 401 `invalid_token`.
4. **Rules:** each rule has a method (`*` for any), a path prefix and a set of
   roles. Every rule that matches the request needs at least one of its roles,
   or the response is 403 `insufficient_scope`.
5. Otherwise the request passes, and the application can read the user.

Refusals follow RFC 6750:

```http
HTTP/1.1 401 Unauthorized
Content-Type: application/json
WWW-Authenticate: Bearer realm="elexai", error="invalid_token"

{"error": "invalid_token", "error_description": "Signature has expired"}
```

The MediaWiki extension reports refusals as MediaWiki API errors, with the same
HTTP status.

## Configuration

| Setting | Environment variable | Default |
| --- | --- | --- |
| Issuer | `ELEXAI_AUTH_ISSUER` | none; **required**, so services refuse to start without it |
| Audience | `ELEXAI_AUTH_AUDIENCE` | none |
| JWKS URL | `ELEXAI_AUTH_JWKS_URL` | discovered from the issuer |
| Leeway | `ELEXAI_AUTH_LEEWAY` | 30 seconds |
