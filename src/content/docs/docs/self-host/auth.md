---
title: Auth and tokens
description: Built-in OAuth 2.1, browser consent, rotating tokens, manual access and optional external SSO.
sidebar:
  order: 3
---

The following settings apply to the **v3 release candidate**. For a local trial, follow [Get started](/docs/get-started/).

**Dev Playbook includes its own authorization server.** Shared listeners use it
by default. The dashboard, consent screen, client registry and MCP endpoint use
one process and one SQLite database. External identity infrastructure is optional.

| Deployment | Configuration | Sign-in |
|---|---|---|
| Trusted local machine | Default Compose settings | Local MCP access, separate dashboard login |
| Shared server | Set `MCP_OAUTH_RESOURCE` and a private admin password | Built-in browser login with consent |
| Existing organization SSO | Set `MCP_AUTH_MODE=external` and provider settings below | External provider |
| Legacy bearer clients | Set `MCP_AUTH_MODE=manual` and `MCP_AUTH=true`, omit OAuth settings | Operator-supplied bearer token |

Use an OAuth-capable Streamable HTTP client for automatic sign-in. The
bundled SSE plugin and hooks currently require a supplied access token and
cannot refresh it. Stdio runs as a trusted local process.

## Set up built-in sign-in

1. Choose a dedicated HTTPS origin. Set a strong, unique
   `MCP_ADMIN_PASSWORD` privately before first boot. Existing stores keep their
   passwords. Check the accounts on a backup before connecting a shared instance.
   Do not expose an instance with the local default credentials.
2. Start from the following configuration, substituting your public hostname.
   These settings also work with the loopback Compose mapping behind a trusted
   reverse proxy. The server requires the exact public resource for discovery
   and audience validation. It cannot infer that value from an incoming request.

```dotenv
MCP_AUTH_MODE=builtin
MCP_AUTH=true
MCP_OAUTH_RESOURCE=https://play.example.com/mcp
MCP_SCAFFOLD=false
```

3. Route the entire origin to the private backend. Validate and preserve Host,
   replace incoming forwarded headers at the proxy and set
   `X-Forwarded-Proto: https`. Set `FORWARDED_ALLOW_IPS` to the trusted proxy
   peer address as seen by Uvicorn. Never trust arbitrary peers. Keep the
   backend inaccessible from outside. The health check can still use HTTP.
4. Register `https://play.example.com/mcp` in the client. Sign in with a
   Dev Playbook account. Verify the account, client ID, return address and
   permissions before granting access. The displayed client name is supplied
   by the client. Use **Tokens → Connected apps** to disconnect a grant.
   Signing out of the dashboard closes that browser session only.
5. Test the following responses from the public side of the proxy.

```bash
curl -i https://play.example.com/mcp
curl -i https://play.example.com/.well-known/oauth-protected-resource/mcp
curl -i https://play.example.com/.well-known/oauth-authorization-server
```

Expect a 401 Bearer challenge, a resource document naming the same origin as
issuer and authorization server metadata advertising S256. A 403 scope
challenge requires fresh consent. To allow admins to create projects set
`MCP_SCAFFOLD=true` explicitly. The owner-approved preview ID remains required.

## Client and token behavior

- The supported flow is authorization code with PKCE S256. The client sends
  the exact `resource` on authorization, exchange and refresh. Public clients
  use `none`. Confidential clients use `client_secret_basic` or
  `client_secret_post`. There is no password grant.
- For desktop compatibility, `POST /register` supports dynamic registration
  with explicit loopback HTTP ports and callback paths. For a web client, list
  trusted, exact HTTPS callback URLs in `MCP_OAUTH_REDIRECT_URIS`, separated
  by commas. Queries, fragments and wildcards are unsupported. Register the
  callback URL including its port exactly as used. An operator can register a
  client once and provision the returned ID in clients that accept static IDs.
  The built-in issuer does not retrieve client metadata from arbitrary URLs.
- The read permission covers all projects. The creation permission includes
  reads and requires a current admin role. Each authorization receives a
  separate consent screen. Refresh cannot expand the grant.
- Consent requests last five minutes, codes 90 seconds and access tokens
  15 minutes. Clients registered for refresh receive a rotating refresh token
  for up to 30 days from the original exchange. Serialize refreshes and replace
  saved credentials atomically. A repeated refresh invalidates the whole grant.
  Use `POST /revoke` with the registered client and a token to disconnect.
- On older deployments previously using `MCP_AUTH=true` with local bearer
  tokens, explicitly select manual mode when retaining that flow on a shared
  listener. OAuth disables local token issuance. Review old tokens before
  switching back. Legacy sessions without a server expiry require a new login.

## Optional external OAuth

Dev Playbook can act as a protected resource for an external OAuth 2.1
authorization server. Use Streamable HTTP at the public `/mcp` URL. The
[authorization model](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
is independent of protocol negotiation. This build uses MCP Python SDK 1.30.0
and negotiates up to protocol 2025-11-25.

1. Configure the provider's authorization server metadata or OpenID Connect
   discovery. Enable authorization code with PKCE S256. Pre-register your
   clients or use Client ID Metadata Documents where supported. The provider
   owns sign-in, consent, registration, refresh and revocation.
2. Register the exact HTTPS resource and restrict the creation scope to trusted
   maintainers. Clients should send this URL as the `resource` parameter on
   authorization and token requests. Configure a separate confidential client
   with permission to introspect access tokens for this resource.
3. Set the following variables on the server. Supply `MCP_ADMIN_PASSWORD` and
   `MCP_OAUTH_CLIENT_SECRET` separately through deployment secrets. Use a
   non-default local dashboard admin password. Keep the backend private.

```dotenv
MCP_AUTH_MODE=external
MCP_AUTH=true
MCP_SCAFFOLD=false
MCP_OAUTH_RESOURCE=https://play.example.com/mcp
MCP_OAUTH_ISSUER=https://login.example.com/realms/engineering
MCP_OAUTH_INTROSPECTION_URL=https://login.example.com/realms/engineering/protocol/openid-connect/token/introspect
MCP_OAUTH_CLIENT_ID=playbook-resource
```

The resource must use the path `/mcp`. The HTTPS introspection endpoint must
share the issuer's origin and support `client_secret_basic`. Require the
provider to accept only access tokens for introspection by this client.
The server checks each request using [RFC 7662](https://www.rfc-editor.org/rfc/rfc7662.html).
The response must include `active=true`, the exact `iss`, an `aud` containing
the resource, future integer `exp`, `token_type=Bearer`, `sub`, `client_id`
and a space-separated `scope`. A supplied `nbf` must have passed. The service
rejects incomplete configuration. Provider errors return 503.

4. Forward the public metadata routes and the MCP endpoint through the HTTPS
   proxy. Preserve the Authorization and WWW-Authenticate headers. To test
   discovery without credentials, run these commands.

```bash
curl -i https://play.example.com/mcp
curl -i https://play.example.com/.well-known/oauth-protected-resource/mcp
```

Expect a 401 Bearer challenge pointing to the second URL and a JSON document
with the exact resource, issuer and scopes. Root discovery is also available
at `/.well-known/oauth-protected-resource`. An expired or invalid token returns
401. A 403 challenge names the scopes to request before retrying.

- `playbook:read` grants access to readers across this instance. Creation
  defaults off in OAuth mode. When enabled, requests from readers are limited
  to 1 MiB for scope checks.
- Set `MCP_SCAFFOLD=true` to enable `playbook:scaffold`. This scope includes
  read access and allows previews and approved creation. The manifest and
  preview ID checks still apply. Reconnect legacy SSE after changing scope.
- OAuth mode replaces manual bearer validation on MCP and hook endpoints.
  Local JSON token issuance and dashboard token generation are disabled.
  Browser dashboard login remains separate. Existing manual tokens are
  preserved and may become usable again if the operator switches back.
- Use an OAuth-capable client for interactive sign-in. The bundled SSE plugin
  and its hooks require an operator-supplied access token and do not refresh it.
  Stdio remains a trusted local process.
