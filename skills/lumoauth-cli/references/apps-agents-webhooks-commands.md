# `lumo`: apps, agents, MCP servers, webhooks, social providers

Command tables for OAuth applications, AI agents, MCP servers, webhooks and social login
providers. Add `-o json` to every command whose output you parse. Show the user each command
in a "changes" row before you run it.

Several commands here return a secret exactly once. Run them with `-o json`, store the
secret where the user wants it (a secret manager, or an environment file outside version
control), and do not print it into a log.

## `apps` (aliases `app`, `clients`): OAuth applications

| Command | Changes | Flags and notes |
|---|---|---|
| `lumo apps list` | no | `--search <name>`, `--page`, `--limit` |
| `lumo apps get <client-id>` | no | |
| `lumo apps create` | yes | `--name` (required), `--redirect-uris <uri,...>`, `--grant-types <type,...>`. Returns `data.secret` once |
| `lumo apps update <client-id>` | yes | `--name`, `--redirect-uris <uri,...>`, `--grant-types <type,...>`. Pass the full list, not only the new entry |
| `lumo apps delete <client-id>` | yes | `-y, --yes`. Without a terminal the command refuses to run without `--yes` |
| `lumo apps rotate-secret <client-id>` | yes | Returns the new client secret once. The old secret stops working |

```bash
lumo apps create --name "Acme Web" \
  --redirect-uris http://localhost:3000/callback,https://app.example.com/callback \
  -o json
```

Defaults when a flag is absent: grant types `authorization_code` and `refresh_token`; scopes
`openid`, `profile`, `email`; a confidential client (it has a secret); PKCE required.

The `--type` flag of `lumo apps create` (`web`, `spa`, `native`, `m2m`) does not change the
client that the Admin API creates. For a public client (a single-page or native app, which
must not hold a secret), send the fields that the API reads:

```bash
lumo api POST /clients -o json --data '{
  "name": "Acme SPA",
  "redirectUris": ["http://localhost:3000/callback"],
  "isConfidential": false
}'
```

A redirect URI must be `https`, `http` on a loopback address, or a custom scheme of a native
app. Never put a client secret in browser or mobile code. For the settings of a client and
the choice between client types, use `lumoauth-oauth-oidc`.

## `agents` (alias `agent`): AI agents

| Command | Changes | Flags and notes |
|---|---|---|
| `lumo agents list` | no | `--search <name>` |
| `lumo agents get <agent-id>` | no | |
| `lumo agents create` | yes | `--name` (required), `--type <identity type>`, `--description`, `--capabilities <cap,...>`, `--act-on-behalf`, key lifetime flags. With `--type api_key` or `client_secret` the response holds the credential once |
| `lumo agents enroll` | yes | Gives this machine an agent identity with no stored secret: `--name`, `--capabilities <cap,...>` (required), `--agent-profile`, `--no-browser`. A person approves a code in the portal |
| `lumo agents enrollments` | no | Lists the agents that are enrolled on this machine. `enrollments delete <agent-id>` removes one with its key |
| `lumo agents update <agent-id>` | yes | `--name`, `--description`, `--capabilities <cap,...>`, key lifetime flags (they change the expiry of the current API key) |
| `lumo agents delete <agent-id>` | yes | `-y, --yes`. Without a terminal the command refuses to run without `--yes` |
| `lumo agents enable <agent-id>` | yes | Activates the agent |
| `lumo agents suspend <agent-id>` | yes | Stops the agent now (status `suspended`) |
| `lumo agents deactivate <agent-id>` | yes | Takes the agent out of service (status `inactive`). `lumo agents disable` is a deprecated name for this command |
| `lumo agents rotate-credentials <agent-id>` | yes | Issues a new API key or client secret. The current one stops working at once. Key lifetime flags apply to the new key |
| `lumo agents token <agent-id>` | yes | Mints a bearer token for the agent: `--ttl <seconds>`, `--scopes <cap,...>` (narrows the token), `--resource <resource URI>` (binds the token to a registered MCP server) |

`--type` values: `workload`, `private_key_jwt`, `aauth`, `custom`, `api_key`,
`client_secret`. Without `--type`, `lumo agents create` enrolls the agent on this machine, as
`lumo agents enroll` does, and creates no stored secret. Without a terminal it stops and prints
the alternatives. In CI, prefer `--type workload` with `--workload-provider` and
`--workload-identity`. Release 2.0.0 and earlier create an API key when `--type` is absent.

Key lifetime flags (for an API key agent; use at most one):

| Flag | Value |
|---|---|
| `--key-expires-in-days <n>` | 1 to 3650 |
| `--key-expires-at <when>` | A date `YYYY-MM-DD` (end of that day, UTC) or an RFC 3339 time, in the future |
| `--key-never-expires` | The key is valid until it is revoked or rotated |

```bash
lumo agents create --name "invoice-bot" --type api_key \
  --capabilities invoices:read,invoices:send --key-expires-in-days 90 -o json
lumo agents rotate-credentials agt_3f9a51c07be24d18 --key-expires-in-days 90 -o json
```

A token that is minted with `--resource` is for that MCP server; the LumoAuth API refuses
it. To choose the identity type and to use the credential, use `lumoauth-agent-identity`.

## `mcp`: MCP servers

| Command | Changes | Purpose |
|---|---|---|
| `lumo mcp servers list`, `get <server-id>` | no | Registered MCP servers. `get` says whether the server applies the protections that are switched on |
| `lumo mcp servers create` | yes | Registers a server: `--name`, `--resource-uri` (both required), `--issue-server-key`, `--tool-preset`, `--tool-pinning`, `--require-dpop`, `--allowed-client` |
| `lumo mcp servers update <server-id>` | yes | Only the flags that you pass change. A change that lowers a protection needs `-y, --yes` |
| `lumo mcp servers delete <server-id>` | yes | `-y, --yes` |
| `lumo mcp servers key create <server-id>` | yes | Prints the server key once, as the line `export LUMOAUTH_MCP_SERVER_KEY=...`. With a login token it needs `--mfa-challenge` |
| `lumo mcp servers key delete <server-id>` | yes | `-y, --yes`. A server that runs with a removed key refuses tool calls |
| `lumo mcp doctor <resource-url>` | may mint a token | Checks the authorization of an MCP server step by step and names the first step that fails, with the fix |
| `lumo mcp discovery <server-id>` | no | Fetches the public protected resource metadata (RFC 9728) of one server |
| `lumo mcp test <server-id> <agent-id>` | mints a token | End-to-end check: mints a short-lived token for the agent, bound to the server's resource URI, and sends one JSON-RPC request to the server's endpoint |
| `lumo mcp check-tool <server-id> <tool>` | counts one call | Asks whether a user or an agent may run one tool of the server |

`lumo mcp doctor` needs no sign-in for its public checks. For the token checks pass
`--agent <agent-id>`, or `--interactive` for a sign-in in a browser, which a person must finish.
`--json` prints `ok`, `checks` and `first_failure`. Exit status 1 means that a check failed.

`lumo mcp test` and `lumo mcp doctor --agent` also work with a server that requires DPoP. When
the agent has no key on this machine, the command binds the token to a key that exists only for
the run.

`lumo mcp test` flags: `--scope <scope>` (default: the first scope that the server
advertises), `--ttl <seconds>` (default 300), `--method <JSON-RPC method>` (default
`tools/list`), `--params '<json object>'`. It prints the HTTP status on standard error and
the JSON response on standard output. An HTTP 401 means that the MCP server rejected the
token: compare the server's configuration with the discovery document.

`lumo mcp check-tool` flags:

| Flag | Purpose |
|---|---|
| `--subject <subject>` | Required. `agent:<agent id>` or `user:<user id>` |
| `--no-count` | Asks without counting the question as a call for a limit rule |
| `--client-id <id>` | Asks with the MCP server's own OAuth client in place of the server key. The client must be listed under "Per-tool authorization" on the MCP server |
| `--client-secret <secret>` | With `--client-id`: the client's secret. Prefer the `LUMOAUTH_MCP_CLIENT_SECRET` environment variable |

`<server-id>` is the registered server ID (`mcp_...`), not the resource URI. The command asks as
the MCP server: it signs the question with the server key in `LUMOAUTH_MCP_SERVER_KEY`. Exit
status 0 means allowed, 1 means denied. Release 2.0.0 and earlier always need `--client-id`.

```bash
# LUMOAUTH_MCP_SERVER_KEY is set, as in the environment of the MCP server
lumo mcp check-tool mcp_0123abcd send_reminder --subject agent:agt_3f9a51c07be24d18 --no-count -o json
```

For `mcp tools`, `mcp grants`, `agents budget`, `agents stops` and `agents kill-switch`, read
`agent-security-commands.md` in this folder. To protect an MCP server in code, use
`lumoauth-mcp-server`.

## `webhooks` (aliases `webhook`, `wh`)

| Command | Changes | Flags and notes |
|---|---|---|
| `lumo webhooks list` | no | `--page` |
| `lumo webhooks get <webhook-id>` | no | |
| `lumo webhooks create` | yes | `--url <https url>` (required), `--events <event,...>` (required). Returns `data.secret`, the signing secret, once |
| `lumo webhooks update <webhook-id>` | yes | `--url`, `--events <event,...>` (replaces the list) |
| `lumo webhooks delete <webhook-id>` | yes | `-y, --yes`. Without a terminal the command refuses to run without `--yes` |
| `lumo webhooks deliveries list <webhook-id>` | no | `--status pending\|success\|failed\|dead_lettered`, `--limit <n>` |
| `lumo webhooks deliveries get <webhook-id> <delivery-id>` | no | One delivery with its attempt history |
| `lumo webhooks deliveries replay <webhook-id> <delivery-id>` | yes | Queues the delivery again with the same delivery ID |

Notes:

- The URL must be a public `https` URL. A private or loopback address is refused with HTTP
  400. For local development use `lumo tunnel`.
- The Admin API generates the signing secret. The `--secret` and `--description` flags of
  `create` and `update` do not change what the API stores.
- The status of a delivered event is `success`. The `--status` help text of some CLI
  versions lists `delivered`; the API answers HTTP 400 for that value.
- Endpoints without a command:

```bash
lumo api GET /webhooks/events -o json                 # the event catalogue
lumo api POST /webhooks/42/rotate-secret -o json      # new signing secret, shown once
lumo api POST /webhooks/42/disable -o json
lumo api POST /webhooks/42/enable -o json
```

To write the receiver and verify signatures, use `lumoauth-webhooks`.

## `social` (alias `social-providers`): social login providers

| Command | Changes | Purpose |
|---|---|---|
| `lumo social list` | no | Lists the configured providers |
| `lumo social get <provider-id>` | no | |
| `lumo social delete <provider-id>` | yes | `-y, --yes`. Without a terminal the command refuses to run without `--yes` |

Create a provider through `lumo api`. The Admin API requires `provider`, `clientId`,
`clientSecret` and `displayName`, and a new provider is disabled unless `enabled` is `true`.
`lumo social create` (`--provider`, `--client-id`, `--client-secret`, `--name`, `--scopes`)
does not send `displayName`, so the API refuses its request. Build the body from an
environment variable so that the provider's secret stays out of the shell history:

```bash
BODY=$(jq -n --arg secret "$GOOGLE_CLIENT_SECRET" '{
  provider: "google",
  clientId: "1234567890-example.apps.googleusercontent.com",
  clientSecret: $secret,
  displayName: "Google",
  enabled: true
}')
lumo api POST /social-providers --data "$BODY" -o json
```

For the provider console setup and callback URLs, use `lumoauth-login-methods`.
