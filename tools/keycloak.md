# Keycloak

Keycloak is an open-source identity and access management server (a CNCF incubating project, originally from Red Hat). It gives your apps and services standard OpenID Connect, OAuth 2.0 and SAML login, so you don't have to build authentication, token issuance, SSO and user federation yourself.

## Why teams adopt it

Every org eventually ends up with the same identity needs: single sign-on across internal tools, service-to-service tokens, MFA, social or corporate IdP login, and a place to manage users, roles and groups. Many teams start with hand-rolled session code or a separate auth library in each service. That drifts fast. Keycloak centralizes it behind open protocols, so any OIDC-aware library, API gateway, service mesh or SaaS tool can plug in without custom code.

Core concepts:
- **Realm**: an isolated tenant with its own users, clients, roles, keys and login settings. The built-in `master` realm is only for administering Keycloak itself.
- **Client**: an application that asks Keycloak to authenticate users or issue tokens. Examples: a SPA (public client with PKCE), a backend web app (confidential client), or a machine identity using the client-credentials grant.
- **Roles, groups and client scopes**: these decide which claims end up in the issued JWTs. Your services authorize requests based on those claims.
- **Identity brokering and user federation**: delegate login to Google, GitHub, Azure AD/Entra or another SAML/OIDC IdP, or read users straight from LDAP or Active Directory.
- **Authentication flows**: configurable pipelines for login, MFA (TOTP, WebAuthn and passkeys), required actions and step-up auth.

Common adoption triggers:
- You're running a platform with many internal services and want one issuer of JWTs that every service validates the same way.
- You need SSO for internal tools (Grafana, Argo CD, Backstage, Vault and others all speak OIDC) and don't want to pay per-seat for a SaaS IdP, or you can't use one because of data residency or air-gapped environments.
- You're building a B2B product and need per-customer realms or brokering to each customer's own IdP.
- You want machine-to-machine auth (client-credentials tokens) without hand-distributing shared API keys.

The main alternatives are managed IdPs like Auth0, Okta and Entra ID (less to operate, priced per user), and lighter self-hosted options like Zitadel, Authentik, Ory and Dex. Keycloak's draw is that it's mature, has the broadest feature set, and is free. The cost is that you operate a stateful Java service.

## Basic usage

**1. Run a dev server and create a realm plus a service client:**
```bash
# Dev mode: embedded H2 database, HTTP, relaxed hostname checks. Never use it in prod.
docker run -d --name kc -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin \
  quay.io/keycloak/keycloak:26.0 start-dev
# (Before v26 the variables were KEYCLOAK_ADMIN / KEYCLOAK_ADMIN_PASSWORD.)

# Script it with the bundled admin CLI.
KCADM="docker exec kc /opt/keycloak/bin/kcadm.sh"
$KCADM config credentials --server http://localhost:8080 --realm master \
  --user admin --password admin

$KCADM create realms -s realm=acme -s enabled=true

# A confidential client that uses only the client-credentials grant (machine-to-machine).
$KCADM create clients -r acme \
  -s clientId=orders-api -s enabled=true \
  -s publicClient=false -s serviceAccountsEnabled=true \
  -s standardFlowEnabled=false -s directAccessGrantsEnabled=false

# Look up the internal ID, then read the generated secret.
ID=$($KCADM get clients -r acme -q clientId=orders-api --fields id --format csv --noquotes)
$KCADM get clients/$ID/client-secret -r acme
```

**2. Get a token and validate it in a service:**
```bash
# Every realm publishes standard OIDC discovery metadata.
curl -s http://localhost:8080/realms/acme/.well-known/openid-configuration | jq .issuer

TOKEN=$(curl -s -X POST http://localhost:8080/realms/acme/protocol/openid-connect/token \
  -d grant_type=client_credentials \
  -d client_id=orders-api \
  -d client_secret="$SECRET" | jq -r .access_token)
```
```python
# The resource server validates tokens locally against the realm's JWKS. No call to Keycloak per request.
import jwt  # PyJWT

ISSUER = "http://localhost:8080/realms/acme"
jwks = jwt.PyJWKClient(f"{ISSUER}/protocol/openid-connect/certs")  # caches the signing keys

def verify(token: str) -> dict:
    key = jwks.get_signing_key_from_jwt(token)
    return jwt.decode(
        token, key.key, algorithms=["RS256"],
        issuer=ISSUER,
        audience="orders-api",  # requires an audience mapper on the client, see pitfalls
    )
```

**3. Production-style startup (optimized build, Postgres, behind a proxy):**
```bash
# Build-time options (DB vendor, features) get baked in once, typically in your Dockerfile:
#   RUN /opt/keycloak/bin/kc.sh build --db=postgres --health-enabled=true --metrics-enabled=true
# Then start with runtime options only:
docker run -p 8080:8080 -p 9000:9000 my-keycloak:26.0 start --optimized \
  --db-url=jdbc:postgresql://db:5432/keycloak \
  --db-username=keycloak --db-password="$DB_PASSWORD" \
  --hostname=https://auth.example.com \
  --proxy-headers=xforwarded \
  --http-enabled=true   # TLS terminates at the load balancer

# Health and metrics are served on the management port (9000) since v25:
curl -s localhost:9000/health/ready
```
To manage realms, clients and roles as code, prefer the Terraform provider (`keycloak/keycloak`) or `keycloak-config-cli` over clicking through the admin console. On Kubernetes, the official Keycloak Operator manages the deployment and can import realms through `KeycloakRealmImport` resources.

## Pitfalls and things to watch out for

- **Issuer mismatch is the #1 "invalid token" bug.** The `iss` claim comes from the hostname Keycloak thinks it has. If browsers reach it at `https://auth.example.com` but services fetch tokens from `http://keycloak:8080`, issuers won't match. Set `--hostname` explicitly, configure `--proxy-headers` correctly, and make sure every client uses the same public URL. If internal traffic must stay internal, look at `--hostname-backchannel-dynamic`.
- **`start-dev` is not a lightweight prod mode.** It uses an embedded H2 file database, plain HTTP and lax hostname checks. Production needs `start` with an external database (Postgres is the common choice), TLS at the server or proxy, and ideally an optimized build so startup doesn't recompile the Quarkus app.
- **Don't put applications in the `master` realm.** Keep `master` for admins only, and lock down or remove the bootstrap admin once real admin accounts exist. A compromised `master` admin owns every realm.
- **Missing `aud` claims.** By default, Keycloak access tokens often carry `aud: account` or no audience for your API. Add an audience mapper (or a dedicated client scope) so resource servers can enforce audience. Don't disable audience checks to make the error go away.
- **JWTs can't be revoked.** Logging a user out or disabling them doesn't invalidate access tokens already issued. Keep access-token lifetimes short (minutes), rely on refresh tokens for longevity, and use token introspection only on the few endpoints that need real-time revocation.
- **Token bloat.** Each realm role, client role and group you map ends up in every token. Users in hundreds of groups produce multi-KB JWTs that break header size limits in proxies like nginx and Envoy. Map only the claims a client actually needs, using client scopes and "full scope allowed" turned off.
- **Loose redirect URIs.** Wildcards like `https://*.example.com/*` or a bare `*` turn into open-redirect and token-theft vectors. Use exact redirect URIs, PKCE for public clients, and set Web Origins deliberately.
- **Brute-force detection is off by default.** Turn it on per realm, and put rate limiting in front of `/protocol/openid-connect/token`.
- **Operating it is real work.** Keycloak is a stateful JVM service with a distributed cache (Infinispan) for sessions. Size heap and DB connection pools, run at least two nodes, and test failover. Since v26, user sessions persist to the database by default, which helps restarts but adds DB load. Thousands of realms in one cluster degrades startup and admin performance, so for multi-tenant SaaS consider organizations (v26+) or fewer realms.
- **Upgrades move fast.** Major versions ship several times a year, and options, endpoints and environment variables get renamed (for example, the move from WildFly to Quarkus, the `/auth` context path removal, and hostname v2). Read the migration guide for every version you skip, back up the database first (schema migrations run automatically on startup), and pin image tags.
- **Realm JSON exports aren't a GitOps strategy.** Exports include generated IDs and sometimes secrets, and importing them over a live realm is all-or-nothing. Use declarative tooling (Terraform or keycloak-config-cli) for config, and database backups for user data.
