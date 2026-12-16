# Integrating a component

How each ELEXAI component signs users in through the ELEXAI realm. The overall
design, including when to use the oauth2-proxy gateway instead, is in
[section 4.5 of the portal README](https://github.com/elexis-eu/elexai-portal#45-integrating-the-components).

- [Keycloak: register the service](#keycloak-register-the-service)
- [Choose how to integrate](#choose-how-to-integrate)
- [LinkingTK](#linkingtk)
- [Elexifier](#elexifier)
- [Lexonomy](#lexonomy)
- [Wikibase (MediaWiki)](#wikibase-mediawiki)
- [A new Python service](#a-new-python-service)
- [An application with its own sign-in](#an-application-with-its-own-sign-in)

## Keycloak: register the service

Each component gets its own client in the `elexai` realm, and its client ID is
the audience its tokens must carry.

1. **Create the client** (Keycloak admin console → Clients → Create):
   - An API that only accepts tokens: client authentication on, no flows
     enabled. Its client ID is the audience, for example `elexifier`.
   - A server-rendered app that also signs users in (Lexonomy, MediaWiki):
     client authentication on, standard flow on, and its redirect URI.
   - A single-page front end: public client, standard flow with PKCE.

   For `wikibase`, `lexonomy` and `chatlex`, the integration repository has a script:
   [configure-partner-client.sh](https://github.com/elexis-eu/elexai-integration/blob/main/services/partners/configure-partner-client.sh).
2. **Put the service in the token's audience.** A token carries the audience
   of the client that *asked* for it. Every client that calls the service
   (the portal, the service's own front end, another service) needs an
   *Audience* mapper with *Included Client Audience* set to the service. The
   portal already has one for `linkingtk` in
   [realm-elexai.json](https://github.com/elexis-eu/elexai-portal/blob/main/keycloak/realm-elexai.json).
3. **Roles**: every access token already has them in `realm_access.roles`, which
   elexai-auth reads, so an API needs nothing more. ID tokens do not. If an
   application reads roles from the ID token or userinfo (MediaWiki does), add a
   *User Realm Role* mapper to its client: claim name `roles`, multivalued, added
   to the ID token, access token and userinfo. The `portal` and `wikibase`
   clients have one.
4. **Permissions**: add the ones your service checks, named
   `<service>:<action>`, to
   [permissions.tsv](https://github.com/elexis-eu/elexai-portal/blob/main/keycloak/permissions.tsv)
   and `realm-elexai.json`.
5. For a service that checks tokens with elexai-auth, set `ELEXAI_AUTH_ISSUER`
   and `ELEXAI_AUTH_AUDIENCE` (the client ID) on the service.

The issuer is `https://auth.elex.is/realms/elexai` in production and
`http://auth.localhost/realms/elexai` in the local stack. An OIDC library finds
all endpoints from `<issuer>/.well-known/openid-configuration`.

## Choose how to integrate

| Your service | What to do | Example |
| --- | --- | --- |
| An API called with access tokens | Check tokens with elexai-auth | [LinkingTK](#linkingtk), [a new Python service](#a-new-python-service) |
| An application with its own pages and server | Sign users in as a confidential OIDC client and keep your own session | [Elexifier](#elexifier), [general steps](#an-application-with-its-own-sign-in) |
| An application that keeps its existing accounts | Add ELEXAI sign-in next to them | [Lexonomy](#lexonomy) |

## LinkingTK

Already integrated, without changes to the LinkingTK repository. The
[integration repository](https://github.com/elexis-eu/elexai-integration/blob/main/services/linkingtk/elexai_app.py)
wraps the unchanged app:

```python
from elexai_auth import AuthSettings, Rule, protect

protect(
    app,
    AuthSettings.from_env(),
    public=["/health", "/docs", "/docs/oauth2-redirect", "/openapi.json"],
    rules=[
        Rule("*", "/", roles={"linkingtk:use"}),
        Rule("POST", "/link/", roles={"linkingtk:link"}),
    ],
)
```

## Elexifier

Integrated since 15 December 2026, at `elexifier.elex.is`. Elexifier has its own
pages and server, so it signs users in itself (a backend for frontend) and does
not use elexai-auth. Tokens stay on the server; the browser gets Elexifier's own
session cookies.

- **Client:** `elexifier`, confidential, standard flow with PKCE, redirect URI
  `<Elexifier URL>/auth/callback`. The integration repository creates and updates
  it with
  [configure-elexifier.sh](https://github.com/elexis-eu/elexai-integration/blob/main/services/elexifier/configure-elexifier.sh).
- **Settings** (not the `ELEXAI_AUTH_*` ones):

  | Variable | Value |
  | --- | --- |
  | `OIDC_ISSUER` | The realm's issuer URL |
  | `OIDC_CLIENT_ID` | `elexifier` |
  | `OIDC_CLIENT_SECRET` | The client's secret |
  | `OIDC_REQUIRED_ROLE` | `elexifier:convert` |

- **Access:** checked at sign-in. Without `elexifier:convert`, sign-in ends at a
  "no access" page and no user is created. The realm role `admin` makes an
  Elexifier administrator.
- **Sign-out:** ends Elexifier's session, then the one at Keycloak.

Not done yet:

- **Bearer tokens:** the API accepts only Elexifier's own session, so scripts
  cannot call it through the portal's proxy. It is a FastAPI app, so elexai-auth
  can check the tokens, but they must be accepted next to the session cookie.
  The portal's client also needs an Audience mapper for `elexifier`.
- **Back-channel logout:** signing out in the portal does not end Elexifier's
  session.

## Lexonomy

Lexonomy is a Python Bottle app with its own accounts. Sessions are the `email`
and `sessionkey` cookies, and API calls use an email and API key. ELEXAI login
should be added *next to* those so existing users and scripts keep working.

**API calls with ELEXAI tokens.** Wrap the Bottle app in optional mode.
Requests without a token reach Lexonomy unchanged. Requests with a token are
checked, and the user is available to Lexonomy's `@auth` decorators:

```python
# lexonomy.py, where the app is served
import bottle
from elexai_auth import AuthSettings, protect_wsgi, wsgi_user

app = protect_wsgi(bottle.default_app(), AuthSettings.from_env(), public=[], optional=True)
bottle.run(app=app, ...)

# in the verifyLogin path: an ELEXAI user takes precedence over cookies
user = wsgi_user(bottle.request.environ)
if user is not None:
    lexonomy_user = find_or_link_user(user)  # a helper to add to ops.py; see below
```

`ELEXAI_AUTH_AUDIENCE=lexonomy`. Paths are matched against `PATH_INFO`, which
includes Lexonomy's `rootPath`.

**Matching by email needs verified emails.** Anyone can register in the realm,
and it asks people to verify their email only where outgoing mail is set up
(`configure-realm.sh` in the portal repository switches this). Without that
check, someone could register with another person's address and take over their
Lexonomy account. Before linking to an existing account, require the `email_verified`
claim to be true or have the user confirm with their Lexonomy password. Then
store the ELEXAI `sub` and match on that. This applies to API calls and browser
login alike.

**Browser login.** Lexonomy already has a single sign-on entry point for
Sketch Engine (`skelogin.json/<token>`), which validates a JWT and sets the two
cookies. An ELEXAI login works the same way, but through the standard OIDC
authorization code flow:

1. `GET /elexai-login` redirects to the realm's authorization endpoint
   (client `lexonomy`, PKCE, `state`).
2. `GET /elexai-callback` exchanges the code for tokens and validates the ID token:

   ```python
   claims = TokenValidator(AuthSettings.from_env()).decode(id_token, audience="lexonomy")
   ```

   Also check that the `nonce` claim is the one you sent.

3. It finds the Lexonomy user linked to `claims["sub"]`, or links or creates one
   as described above, then sets `email` and `sessionkey` exactly as
   `login.json` does.

The portal's backend ([oidc.py](https://github.com/elexis-eu/elexai-portal/blob/main/backend/src/elexai_portal/oidc.py))
is a worked example of steps 1 and 2. This change goes into the Lexonomy
repository and needs agreement from its maintainers.

## Wikibase (MediaWiki)

There are two separate parts:

| Who | How | Extension |
| --- | --- | --- |
| People in a browser | Log in to the wiki through the ELEXAI realm. Realm roles map to wiki groups (`graph-editor` → editors). | [OpenID Connect](https://www.mediawiki.org/wiki/Extension:OpenID_Connect) + [PluggableAuth](https://www.mediawiki.org/wiki/Extension:PluggableAuth) |
| Scripts and services (LinkingTK writing approved links, notebooks) | `Authorization: Bearer <ELEXAI token>` on `api.php` and `rest.php` | **ElexaiAuth** from this repository |

ElexaiAuth acts as the wiki account that OpenID Connect linked to the same
person. It never creates accounts, so a person signs in to the wiki in a
browser once before their tokens work there. Setup is in
[mediawiki/README.md](../mediawiki/README.md).

The wiki at `kg.elex.is` is run by partners. Its client, `wikibase`, has been in
the production realm since 16 December 2026, with the redirect URI
`https://kg.elex.is/wiki/Special:PluggableAuthLogin`. Browser login is being set
up; installing ElexaiAuth there still needs the partners' agreement (portal
question Q6).

## A new Python service

```python
from elexai_auth import AuthSettings, Rule, current_user, protect

app = FastAPI()
protect(app, AuthSettings.from_env(), public=["/health"],
        rules=[Rule("POST", "/", roles={"myservice:write"})])

@app.get("/me")
def me(user=Depends(current_user)):
    return {"sub": user.sub, "roles": sorted(user.roles)}
```

Then register a client ([above](#keycloak-register-the-service)), add the
service to the portal's `services.yaml`, and give the service a Dockerfile in
the integration repository.

### Calling another service as the user

Forward the incoming token only if the target service is in its audience.
Otherwise use OAuth 2 token exchange (RFC 8693) to get a token for the target,
or client credentials for background jobs with no user.

## An application with its own sign-in

Use a standard OIDC library for your framework, with the authorization code
flow and PKCE. Besides signing users in, the application must:

1. **Validate the ID token:** signature, issuer, audience (your client ID),
   expiry, and the `nonce` you sent. Check `state` in the callback too.
2. **Check a permission at sign-in.** Anyone can register in the realm, so a
   valid sign-in alone must not give access. Read the roles from the access
   token, where the realm always puts them.
3. **Key users on `sub`,** not on username or email, which can change.
4. **Sign out at Keycloak too:** send the browser to the realm's
   `end_session_endpoint` with `id_token_hint` and `post_logout_redirect_uri`.
   Register that URI on the client.
5. **Support back-channel logout,** or keep sessions short. Otherwise signing
   out elsewhere leaves your session open.

Worked examples: the portal's
[oidc.py](https://github.com/elexis-eu/elexai-portal/blob/main/backend/src/elexai_portal/oidc.py)
and Elexifier's `apps/api/src/elexifier_api/auth/oidc.py` and `routers/auth.py`.
