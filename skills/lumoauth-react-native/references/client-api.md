# @lumoauth/client API for React Native apps

Reference for `@lumoauth/client` 1.4.0. The package is written for browsers and also runs in React Native when the runtime has the globals that `SKILL.md` step 4 checks. It re-exports everything from `@lumoauth/shared`, so one import path is enough.

## Contents

- [Three objects](#three-objects)
- [LumoAuth client](#lumoauth-client)
- [AuthModule](#authmodule)
- [LumoAuthSession](#lumoauthsession)
- [Storage adapters](#storage-adapters)
- [Scopes](#scopes)
- [Errors](#errors)
- [Endpoints that the SDK calls](#endpoints-that-the-sdk-calls)

## Three objects

| Object | Job | Needs |
|---|---|---|
| `AuthModule` | OAuth 2.0 calls: authorization URL with PKCE, code exchange, refresh, revoke, UserInfo, logout URL | `baseUrl`, `orgId`, `clientId` |
| `LumoAuthSession` | Stores tokens, refreshes the access token, syncs tabs, exposes a small store | An `AuthModule` and the redirect URI |
| `LumoAuth` | Authorization checks with the user's token: `permissions`, `zanzibar`, `abac` | `baseUrl`, `orgId`, a `token` function |

`new LumoAuth(...)` also creates an `AuthModule` as `client.auth`.

## LumoAuth client

```ts
import { LumoAuth } from '@lumoauth/client';

const lumo = new LumoAuth({
  baseUrl: 'https://app.lumoauth.dev',
  orgId: 'acme-corp',
  clientId: 'your-client-id',
  token: async () => (await session.getToken()) ?? '',
});
```

| Option | Type | Default | Description |
|---|---|---|---|
| `baseUrl` | `string` | required | `https://app.lumoauth.dev` or `https://eu.app.lumoauth.dev` |
| `orgId` | `string` | none | Organization slug. Required for `abac` and `auth`. |
| `clientId` | `string` | none | OAuth client ID. Required for `auth`. |
| `token` | `string \| (() => string \| Promise<string>)` | none | The user's access token. Use a function so every request gets the current token. |
| `timeout` | `number` | `30000` | Request timeout in milliseconds |
| `fetch` | `typeof fetch` | global `fetch` | Custom implementation, for tests |
| `headers` | `Record<string, string>` | none | Extra headers on every request |
| `cache` | `false \| { ttl: number; maxSize?: number }` | off | Keeps `permissions.check` results for `ttl` milliseconds, at most 60000. `cache: true` throws |

An organization API key (`lmk_...`) must never be in a mobile app. Pass only the user's access token.

### permissions

| Call | Returns | Notes |
|---|---|---|
| `check(permission, context?)` | `Promise<boolean>` | Cached |
| `checkDetailed(permission, context?)` | `Promise<CheckPermissionResponse>` | Full response |
| `checkBulk(permissions, context?)` | `Promise<{ results: Record<string, boolean> }>` | One request for many slugs |
| `checkAny(permissions, context?)` | `Promise<boolean>` | At least one |
| `checkAll(permissions, context?)` | `Promise<boolean>` | Every one |
| `list()` | `Promise<{ permissions: PermissionObject[] }>` | Needs `authz:read` |
| `listSlugs()` | `Promise<Set<string>>` | Needs `authz:read` |
| `clearCache()` | `void` | Also available as `lumo.clearCache()` |

### zanzibar

| Call | Returns | Notes |
|---|---|---|
| `check({ object, relation, subject })` | `Promise<boolean>` | `object` and `subject` use `namespace:id`, for example `document:doc-123` and `user:{sub}` |
| `checkDetailed({ object, relation, subject })` | `Promise<ZanzibarCheckResponse>` | |
| `isViewer(object, subject)`, `isEditor`, `isOwner`, `isMember`, `isAdmin` | `Promise<boolean>` | Shorthand for `check` with that relation |
| `expand({ object, relation })` | `Promise<ZanzibarUsersetNode>` | Needs `authz:check`. Run it on a server. |

A check about a subject other than the caller needs `authz:check`.

### abac

| Call | Returns | Notes |
|---|---|---|
| `check({ resourceType, action, resourceId?, context? })` | `Promise<{ allowed, reason, matchedPolicies, ... }>` | Needs `abac:read` |
| `isAllowed(resourceType, action, resourceId?, context?)` | `Promise<boolean>` | Needs `abac:read` |
| `checkBulk({ checks, context? })` | `Promise<{ results: [...] }>` | Up to 100 checks. Needs `abac:read`. |
| `getMyAttributes()` | `Promise<AbacUserAttributesResponse>` | Needs `abac:read` |

`context` holds environment values at its top level, for example `{ ip: '203.0.113.1' }`.

## AuthModule

```ts
import { AuthModule } from '@lumoauth/client';

const authModule = new AuthModule({
  baseUrl: 'https://app.lumoauth.dev',
  orgId: 'acme-corp',
  clientId: 'your-client-id',
});
```

| Method | Returns | Description |
|---|---|---|
| `buildAuthorizationUrl({ redirectUri, scope?, extraParams? })` | `Promise<{ url, codeVerifier, state }>` | Creates a PKCE verifier, an S256 challenge and a random `state`. Keep `codeVerifier` and `state` until the callback. Default `scope`: `openid profile email`. |
| `exchangeCodeForTokens({ code, codeVerifier, redirectUri })` | `Promise<TokenResponse>` | `redirectUri` must equal the one in the authorization request. Do not pass `clientSecret` from a mobile app. |
| `refreshToken(refreshToken)` | `Promise<TokenResponse>` | LumoAuth rotates refresh tokens: store the new one, the old one stops working. |
| `revokeToken(token, accessToken?, { tokenTypeHint? })` | `Promise<void>` | Best effort; never throws. Revoking a refresh token also revokes the access tokens that were issued with it. |
| `getUserInfo(accessToken)` | `Promise<UserInfo>` | `sub`, `email`, `email_verified`, `name`, `given_name`, `family_name`, `picture` |
| `buildEndSessionUrl({ idTokenHint?, postLogoutRedirectUri?, state? })` | `string` | URL of the logout endpoint. Open it in the system browser to end the LumoAuth session. It uses the `URL` class; `assets/lumoauth.ts` builds the same URL by hand. |
| `checkEmailExists(email)` | `Promise<EmailCheckResult>` | Sign-in methods for an address. Never throws; every flag is `false` on failure. |
| `requestMagicLink({ email, redirectUri? })` | `Promise<{ sent: boolean }>` | Requests a sign-in link by email |
| `loginWithPassword({ email, password })` | `Promise<{ status, challengeUrl? }>` | For a custom form. Creates a LumoAuth session and returns no tokens; continue with the PKCE redirect. |

`TokenResponse`: `access_token`, `token_type`, `expires_in`, and when issued `refresh_token`, `id_token`, `scope`.

`extraParams` adds query parameters to the authorization request. Examples: `{ provider: 'google' }` goes straight to a social provider, `{ prompt: 'create' }` opens the sign-up page, `{ login_hint: 'user@example.com' }` fills in the email field.

Do not use `passwordGrant()`. The token endpoint does not offer the password grant.

## LumoAuthSession

```ts
import { LumoAuthSession } from '@lumoauth/client';

const session = new LumoAuthSession({
  auth: authModule,
  redirectUri: 'myapp://auth/callback',
  scope: 'openid profile email',
  storage: secureTokenStorage,
  crossTab: false,
});
```

`authModule` is the object from the previous section, and `secureTokenStorage` is the `TokenStorage` object in `assets/lumoauth.ts`.

| Option | Type | Default | Description |
|---|---|---|---|
| `auth` | `AuthModule` | required | |
| `redirectUri` | `string` | required | Used by `buildAuthorizationUrl()` |
| `scope` | `string` | `'openid profile email'` | |
| `storage` | `TokenStorage` | web storage | Always pass a storage object in React Native. See the next section. |
| `crossTab` | `boolean` | `true` | Sync between browser tabs. Set `false` in a mobile app. |
| `onTokens` | `(tokens: StoredTokens) => void` | none | Called after the tokens change |

| Member | Description |
|---|---|
| `hydrate()` | Loads stored tokens, refreshes an expired access token, sets the state and schedules the next refresh. Call it once at startup. |
| `buildAuthorizationUrl(extraParams?)` | Same as the `AuthModule` method, with the session's redirect URI and scope |
| `adopt(tokenResponse)` | Stores the tokens from a code exchange and marks the session signed in |
| `getToken()` | `Promise<string \| null>`. A valid access token; refreshes first when it expires within 30 seconds. |
| `refresh()` | Refreshes now. Calls at the same time share one request. |
| `getTokens()` | `{ accessToken, refreshToken, idToken, expiresAt }` |
| `clearSession(error?, { broadcast?, emit? })` | Drops the tokens from memory and from the storage. It does not end the LumoAuth session in the system browser. |
| `subscribe(listener)` | Calls `listener` after each state change. Returns an unsubscribe function. |
| `getSnapshot()` | `{ status, isLoaded, isSignedIn, error }`. `status` is `'loading'`, `'authenticated'` or `'unauthenticated'`. |
| `dispose()` | Stops the timer and the listeners |

The session refreshes the access token 60 seconds before it expires. When a refresh fails, the session clears itself and `getSnapshot().error` is `'refresh_failed'`. When the session holds no refresh token and the access token expires, the error is `'no_refresh_token'`.

## Storage adapters

The adapters that the package ships (`sessionStorageAdapter`, `localStorageAdapter`, `cookieStorageAdapter`) are for browsers. They use web storage or a same-origin cookie endpoint, which a React Native app does not have. `memoryStorageAdapter()` works anywhere and keeps nothing after an app restart; use it in tests.

In a mobile app, implement the `TokenStorage` interface on top of the device keystore and pass the object as `storage`. `assets/lumoauth.ts` contains such an object for `expo-secure-store`. It keeps each token under its own key.

The interface:

| Member | Signature |
|---|---|
| `name` | `readonly string`, used in diagnostics |
| `get` | `() => StoredTokens \| Promise<StoredTokens>` |
| `set` | `(tokens: StoredTokens) => void \| Promise<void>` |
| `clear` | `() => void \| Promise<void>` |
| `subscribe` (optional) | `(onExternalChange: () => void) => () => void` |

`StoredTokens` is `{ accessToken, refreshToken, idToken, expiresAt }`; each field can be `null`, and `expiresAt` is in epoch milliseconds. The constant `EMPTY_TOKENS` holds four `null` values.

## Scopes

| Call | Scope on the user's token |
|---|---|
| `permissions.check`, `checkBulk`, `checkAny`, `checkAll`; `zanzibar.check` about the caller; `auth.getUserInfo` | none beyond `openid profile email` |
| `permissions.list()`, `permissions.listSlugs()` | `authz:read` |
| `abac.check`, `abac.isAllowed`, `abac.checkBulk`, `abac.getMyAttributes` | `abac:read` |
| `zanzibar.check` about another subject, `zanzibar.expand` | `authz:check` |

To request a scope: add it under **Configuration → Allowed scopes** of the application in the portal, add it to the `scope` option of `LumoAuthSession`, and sign in again.

## Errors

All classes are exported by `@lumoauth/client` and extend `LumoAuthError` (`code`, `statusCode`, `message`).

| Class | When |
|---|---|
| `LumoAuthAuthenticationError` | `401`, or no token is available for a request |
| `LumoAuthPermissionDeniedError` | `403`. `requiredScopes` lists the scopes that the token lacks. |
| `LumoAuthNotFoundError` | `404` |
| `LumoAuthRateLimitError` | `429` |
| `LumoAuthApiError` | Any other error response. The token endpoint reports its `error` value in `code`, for example `invalid_grant`. |
| `LumoAuthNetworkError` | The request did not reach LumoAuth |
| `LumoAuthValidationError` | A response did not match the expected shape |
| `LumoAuthConfigError` | Wrong configuration |

A request with a wrong shape, for example a relationship check without `subject` or with an `object` that is not `namespace:id`, throws a validation error from the schema library before any request is sent.

In interface code, treat every error from a check as "denied".

## Endpoints that the SDK calls

All under `{base}`, with `{slug}` as the organization slug.

| Purpose | Endpoint |
|---|---|
| Authorization | `GET /orgs/{slug}/api/v1/oauth/authorize` |
| Token | `POST /orgs/{slug}/api/v1/oauth/token` |
| Revocation | `POST /orgs/{slug}/api/v1/oauth/revoke` |
| UserInfo | `GET /orgs/{slug}/api/v1/oauth/userinfo` |
| Logout | `GET /orgs/{slug}/api/v1/oauth/logout` |
| Discovery | `GET /orgs/{slug}/api/v1/.well-known/openid-configuration` |
| Permission check | `POST /api/v1/authz/check` (also `check-bulk`, `check-any`, `check-all`) |
| Relationship check | `POST /api/v1/authz/zanzibar/check` |
| Attribute policy check | `POST /orgs/{slug}/api/v1/abac/check` |
