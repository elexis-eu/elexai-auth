# elexai-auth

Single sign-on support for ELEXAI services. Each package checks access tokens
issued by the ELEXAI Keycloak realm (`https://auth.elex.is/realms/elexai`) and
turns them into a user with roles. All packages apply the same rules, written
down in the [token contract](docs/contract.md).

| Package | Directory | For |
| --- | --- | --- |
| `elexai-auth` (Python) | [python/](python/) | FastAPI and Starlette (`protect`), Bottle, Flask and Django (`protect_wsgi`), or plain token checks |
| `elexai/auth` (PHP) | [php/](php/) | Any PHP application (`Guard`, `TokenValidator`) |
| `ElexaiAuth` (MediaWiki extension) | [mediawiki/](mediawiki/) | Bearer tokens on the MediaWiki Action and REST APIs (Wikibase) |

## Which component uses what

| Component | Stack | Use | Guide |
| --- | --- | --- | --- |
| LinkingTK | FastAPI | Python `protect()`, wrapped from outside the LinkingTK repository | [LinkingTK](docs/integrating.md#linkingtk) |
| Elexifier | FastAPI, React | None of these packages: its server signs users in as an OIDC client. Its API does not accept bearer tokens yet | [Elexifier](docs/integrating.md#elexifier) |
| Lexonomy | Python, Bottle | Python `protect_wsgi(optional=True)` next to Lexonomy's own logins | [Lexonomy](docs/integrating.md#lexonomy) |
| Wikibase (`kg.elex.is`) | MediaWiki | The `ElexaiAuth` extension for API calls; the OpenID Connect extension for browser login | [Wikibase](docs/integrating.md#wikibase-mediawiki) |
| Portal | FastAPI | Python `TokenValidator` for its own login | [portal repository](https://github.com/elexis-eu/elexai-portal) |

Browser front ends that call an API directly (Riot, Vue, React) do not use these
packages. They sign in with a standard OIDC library such as `oidc-client-ts` and send the access
token to their API. There is no Node.js server package because no ELEXAI
component needs one yet. If one does, it should follow the
[token contract](docs/contract.md).

## Install

One tag, `vX.Y.Z`, releases every package at the same version.

```bash
# Python (add the [starlette] extra for FastAPI/Starlette)
pip install "elexai-auth[starlette] @ git+https://github.com/elexis-eu/elexai-auth@v0.2.0#subdirectory=python"
uv add "elexai-auth[starlette] @ git+https://github.com/elexis-eu/elexai-auth@v0.2.0#subdirectory=python"
```

```jsonc
// PHP: composer.json
{
    "repositories": [{ "type": "vcs", "url": "https://github.com/elexis-eu/elexai-auth" }],
    "require": { "elexai/auth": "^0.2" }
}
```

For the MediaWiki extension, see [mediawiki/README.md](mediawiki/README.md).

The repository is public, so installing needs no GitHub token.

## Settings

Every package reads the same settings. Services read them from environment
variables; the MediaWiki extension reads `$wgElexaiAuth*` instead.

| Variable | Meaning |
| --- | --- |
| `ELEXAI_AUTH_ISSUER` | Realm URL as it appears in tokens. **Required**: services refuse to start without it. |
| `ELEXAI_AUTH_AUDIENCE` | This service's client ID, which must be in the token's `aud` |
| `ELEXAI_AUTH_JWKS_URL` | Optional; discovered from the issuer by default |
| `ELEXAI_AUTH_LEEWAY` | Allowed clock skew in seconds (default 30) |

## Development

```bash
cd python && uv run pytest                     # Python
composer install && vendor/bin/phpunit          # PHP (or composer:2 in Docker)
docker run --rm -v "$PWD:/elexai-auth:ro" --entrypoint bash \
    mediawiki:1.43 /elexai-auth/mediawiki/tests/smoke.sh   # MediaWiki, end to end
```

CI runs all three on every push. The MediaWiki test installs a real wiki,
signs requests with test keys, and checks sign-in, refusals, an edit, and the
REST API.

A change to how tokens are checked goes into [docs/contract.md](docs/contract.md)
and into every package in the same pull request.

## Releasing

1. Update the version in `python/pyproject.toml` and `mediawiki/extension.json`,
   and add an entry to [CHANGELOG.md](CHANGELOG.md).
2. Tag: `git tag v0.3.0 && git push --tags`.
3. Update the pins in `portal` and `integration`.

## Licence

[Apache 2.0](LICENSE)
