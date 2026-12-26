---
description: >-
  API v2: build one app that many SimpleSpa businesses can connect to, using
  OAuth 2.0 with PKCE.
---

# Partner apps (OAuth)

A partner app is one integration that many SimpleSpa businesses can connect to, for example a marketing tool, an accounting sync or a booking marketplace. Instead of asking each spa to copy an API key, the spa clicks **Connect** on a SimpleSpa consent screen and your app gets its own access token for that business.

{% hint style="success" %}
Connecting an approved partner app is free for any business on a paid SimpleSpa plan. The business does not need the API add-on.
{% endhint %}

SimpleSpa uses the standard OAuth 2.0 authorization code flow with PKCE (S256).

## 1. Register your app

1. Sign in to your own SimpleSpa account as the owner (Admin role).
2. Go to **Settings > Apps & API**. At the bottom, next to "Are you a developer?", press **Build an app** and register your app.
3. Enter the app name, website, the redirect URLs (up to 5) and the scopes your app needs.
4. Copy the **client id** (`sspa_app_...`) and **client secret** (`sspa_secret_...`). The secret is shown only once. You can create a new one later.

Redirect URLs must use `https`. `http` is allowed only for `localhost` while you develop. The app name can't contain "SimpleSpa".

### Approval

A new app is **pending**. While pending it can only connect to your own business, and your business needs the API add-on for that. You can then build and test it end to end. When you're ready, SimpleSpa reviews the app and approves it. Then any business can connect it.

Once approved, the app's name and scopes are locked. Contact SimpleSpa support to change them.

## 2. Send the business to the consent screen

Create a random `code_verifier` and its S256 `code_challenge`, plus a random `state`. Then send the user to:

```
https://my.simplespa.com/api/v2/oauth/authorize.php
  ?response_type=code
  &client_id=sspa_app_...
  &redirect_uri=https://yourapp.com/simplespa/callback
  &scope=appointments:read clients:read
  &state=RANDOM_STATE
  &code_challenge=BASE64URL_SHA256_OF_VERIFIER
  &code_challenge_method=S256
```

`state`, `code_challenge` and `code_challenge_method=S256` are required. The `redirect_uri` must exactly match one you registered.

The user signs in if needed. Only an account owner (Admin role) can connect an app. They see your app's name, the permissions it asks for and their locations, and choose which locations to share.

When they click **Connect**, SimpleSpa redirects to your `redirect_uri` with `?code=...&state=...`. Check that `state` matches. If they cancel, you get `?error=access_denied&state=...`.

The code is valid for 10 minutes and can be used once.

## 3. Exchange the code for tokens

```bash
curl https://my.simplespa.com/api/v2/oauth/token \
  -u "sspa_app_...:sspa_secret_..." \
  -d grant_type=authorization_code \
  -d code=THE_CODE \
  -d redirect_uri=https://yourapp.com/simplespa/callback \
  -d code_verifier=YOUR_VERIFIER
```

You can also send `client_id` and `client_secret` in the body instead of Basic auth.

```json
{
  "access_token": "sspa_oat_...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "sspa_ort_...",
  "scope": "appointments:read clients:read",
  "connection_id": "con_..."
}
```

Use the access token like an API key: `Authorization: Bearer sspa_oat_...`. It lasts 1 hour. `GET /me` shows the business, your app and the `connection_id`.

## 4. Refresh the token

```bash
curl https://my.simplespa.com/api/v2/oauth/token \
  -u "sspa_app_...:sspa_secret_..." \
  -d grant_type=refresh_token \
  -d refresh_token=sspa_ort_...
```

Every refresh returns a **new** refresh token. Store it and throw the old one away.

{% hint style="danger" %}
If an old refresh token, or an authorization code, is used a second time, SimpleSpa treats it as stolen and ends the connection. The business must connect your app again.
{% endhint %}

## 5. Disconnect

To end a connection from your side, revoke the refresh token (RFC 7009). The answer is always `200`.

```bash
curl https://my.simplespa.com/api/v2/oauth/revoke \
  -u "sspa_app_...:sspa_secret_..." \
  -d token=sspa_ort_...
```

A business can also disconnect your app at any time in **Settings > Apps & API > Connected apps**. After that your tokens stop working and calls return `401`.

## Webhooks

Webhooks you register with a partner token belong to the connection, not to a single token, so they keep working when your token refreshes. They stop when the connection ends.

## Limits and errors

* Rate limits apply per connection (per business your app is connected to).
* The token endpoint returns standard OAuth errors such as `invalid_grant`, `invalid_client` and `invalid_request`.
* A business that is still on a free trial gets `403 plan_required`.
* While your app is pending, your own business gets `403 api_not_enabled` without the API add-on.
* Calls outside the scopes the business approved return `403`.

## Testing

While your app is pending you can connect it to your own business if it has the API add-on. To try writes without changing real data, also see [Test keys](test-keys.md).
