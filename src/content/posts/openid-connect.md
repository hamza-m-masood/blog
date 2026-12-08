---
title: "Part 7 - OpenID Connect"
published: 2026-09-20
draft: false
description:
  "Why an Access Token can never tell you who the user is, how the ID Token
  is requested and validated, and how nonce, aud, azp and the UserInfo
  sub-check stop replay and token substitution."
tags: ["OAuth", "Security", "Authentication"]
series: "OAuth Simplified"
---

## Introduction

OAuth 2.0 is a **delegation protocol**. It is used to gather the consent of
a resource owner (user) and perform an action on a secure system (Protected
Resource). Because of this functionality, many engineers would confuse
OAuth 2.0 as an authentication protocol. This is totally false.

:::warning

OAuth 2.0 is not an authentication protocol!

:::

In this blog post we will discuss how you can introduce user authentication
on top of an already working OAuth 2.0 setup. By the end, you will know how
the ID Token is requested and validated within the Client. Also, how to
defend against various attacks such as the replay and token substitution
attack.

Let's dive in!

## Why OAuth 2.0 is Not An Authentication Protocol

Confusing OAuth 2.0 with supporting authentication is understandable. OAuth
2.0 embeds many authentication events inside, and OAuth 2.0 itself can be
embedded in an authentication protocol.

:::confusedDuck

What exactly is authentication?

:::

Authentication tells a system two things:

- Who the user is.
- Whether the user is currently present and using the application.

An authentication protocol would most likely tell you a number of things
about the user, such as the unique identifier of the logged-in user, the
first name, last name, email address. OAuth 2.0 does not tell you any of
that. Neither does OAuth 2.0 guarantee that the user is currently present
and using the application, or who the user is. All OAuth 2.0 is designed to
do is obtain an Access Token for use where the user is not able to
interactively authorize the application.

For example, let's say you are logged into Strava and you are also logged
into Facebook. Although Strava can make Facebook posts on your behalf using
OAuth 2.0, you are not actively facilitating the connection between Strava
and Facebook. This is where the power of OAuth 2.0 lies.

:::confusedDuck

What if I want to login to my Strava running app through Facebook?

:::

:::me

This is not possible with OAuth 2.0 alone.

:::

Signing into Strava with your Facebook account would require authentication
which OAuth 2.0 inherently does not support. Here is what the login screen
would look like:

![Option to sign in with Facebook on Strava.](../images/sign-in-with-facebook.png "Option to sign in with Facebook on Strava.")

It should be now apparent that this will not be possible with any of the
OAuth flows we just discussed. As mentioned above, in order for us to
implement the "sign in with Facebook" login method on Strava, we would need
to know who the user is, and if the user is currently present, and using
the application.

The rest of this blog post will discuss how this "Sign In With Facebook"
button can be implemented by adding extra features on top of OAuth 2.0. We
are now taking advantage of the extensible nature of OAuth!

:::dabMe

Let's find out how this would work!

:::

## Figuring Out An Authentication Protocol

:::me

Let's work from first principles and build our way up to an authentication
protocol that we are fully able to trust and work seamlessly with OAuth
2.0.

:::

First of all, we need a _user_ that has the Facebook email and password of
an existing Facebook account.

Next, we need a trusted place to store and validate user credentials. In
this case, the user's Facebook email and password. Let's say we have a
server which will store multiple Facebook emails and passwords for various
users. This server will simply validate credentials when a request with a
Facebook email and password comes in. Let's call this server an Identity
Provider (IdP).

So now we have a _user_ with a Facebook email and password. We also have an
Identity Provider which can store the user's credentials and validate them
at login. The final piece we need for this authentication protocol is the
application the user wants to access. In our running example, that
application is Strava, and we will simply call it the Relying Party. A
Relying Party simply wants to authenticate a user through an external
Identity Provider.

:::readingDuck

We have the user, Identity Provider, and a Relying Party for our
authentication protocol. It would be nice if we could walk through a simple
authentication flow so these elements become more concrete.

:::

Here is what a simple authentication flow would look like:

1. User sends an authentication request to the Identity Provider with their
   credentials to access the Relying Party.
2. Identity Provider successfully validates the credentials.
3. Identity Provider redirects the user back to the Relying Party.

:::armsCrossedDuck

What's the point of having the Identity Provider anyway? Can't the Relying
Party handle its own user credentials?

:::

:::me{align="right"}

Yes, if you have only one application, it would make sense. But what if you
now have multiple applications? Let's say you have Instagram and Snapchat
alongside Facebook. It's better to have a central place to manage
credentials in this case. You will have one place to control users across
multiple applications.

:::

We now have the ability to sign in users and redirect them to the Relying
Party.

:::eyesDuck{align="left"}

Okaaay, it's nice that we have a simple authentication protocol but this
has nothing to do with OAuth 2.0.

:::

:::starEyesMe{align="right"}

Patience! We are just about to get to the juicy part of the blog!

:::

## Extending OAuth 2.0 for User Authentication

Let's see how we can match our authentication protocol elements with
elements of OAuth 2.0.

Here are the elements of OAuth 2.0 that should be very familiar at this
point:

- Resource Owner
- Authorization Server
- Client
- Protected Resource

Here are the elements of our authentication protocol we discussed in the
last section:

- User
- Identity Provider
- Relying Party

The Resource Owner from OAuth matches quite nicely with the user in our
authentication protocol. Same goes for the Authorization Server and the
Identity Provider.

The same can't be said for the Relying Party in our authentication
protocol. The Relying Party could either be matched with the OAuth Client
or the OAuth Protected Resource:

- User ➡️ OAuth Resource Owner
- Identity Provider ➡️ OAuth Authorization Server
- Relying Party ➡️ OAuth Protected Resource / OAuth Client

:::cryingDuck

The Relying Party from our authentication protocol doesn't cleanly match a
single element in OAuth 2.0. Which remaining OAuth component should Relying
Party match with? The OAuth Client or the OAuth Protected Resource?

:::

:::me

Let's try both! But first let's clear up the meaning behind the "Login With
Facebook" button.

:::

Let's go back to our Strava/Facebook example for a moment and only focus on
the OAuth components for now:

- User: you
- Client: Strava
- Protected Resource: Facebook API
- Authorization Server: Facebook's own server that handles all the
  responsibilities of an
  [Authorization Server](/posts/oauth-authorization-server)

Notice the difference between the Protected Resource and the Authorization
Server. They are both owned by Facebook, but the Protected Resource is
simply a Facebook API to make posts. Facebook also has its own
Authorization Server that can dispense Access Tokens. They are two
different OAuth entities.

If the user clicks on "Login with Facebook", the Facebook Authorization
Server needs to be extended to support this functionality, NOT the Facebook
API (Protected Resource). This is why the Identity Provider matches the
Authorization Server. After pressing the button, the request goes straight
to the Facebook Identity Provider, which can be an extension of the
Facebook Authorization Server.

That leaves us with two candidates for the Relying Party:

| Relying Party is…      | After login, the Identity Provider redirects the user to… |
| ---------------------- | --------------------------------------------------------- |
| the Protected Resource | the Facebook API                                          |
| the OAuth Client       | Strava                                                    |

### Where Does The Relying Party Fit?

First, let's match the Relying Party with the Protected Resource. Our
authentication protocol says the Identity Provider redirects the user to
the Relying Party after a successful login:

1. User goes to the Strava website.
2. User clicks on the "Login with Facebook" button
3. User is redirected to the Facebook Identity Provider
4. User logs in successfully
5. User is redirected to the Relying Party, which in this case is the
   Facebook API!

:::gaspDuck

That's not what we want!!

:::

The user should have been redirected back to Strava, not the Facebook API.
The Facebook API doesn't even have a UI to show the user. It's just an API
to make a Facebook post on the user's behalf.

This also breaks the OAuth protocol. The user is now communicating directly
with the Protected Resource. A user should only ever communicate directly
with the Client or the Authorization Server (the Identity Provider), never
the Protected Resource. In our example, there is no need for the user to
interact with the Facebook API in order for Strava to make a Facebook post
on their behalf.

:::sickDuck

What a mess! Let's try the other candidate.

:::

Now let's match the Relying Party with the OAuth Client instead:

1. User goes to the Strava website.
2. User clicks on the "Login with Facebook" button
3. User is redirected to the Facebook Identity Provider
4. User logs in successfully
5. User is redirected to the Relying Party, which in this case is Strava!

The user has successfully logged into Strava using their Facebook
credentials, and the Protected Resource was never involved.

![Current OAuth architecture that supports our authentication protocol](../images/oidc-foundation.png "Current OAuth architecture that supports our authentication protocol")

:::proudDuck

That's great! The user can finally login successfully. We successfully
built an authentication protocol on top of OAuth 2.0!

:::

That is the mapping we will use from here on: the **Relying Party is the
OAuth Client**, and the **Identity Provider is the Authorization Server**.
The Protected Resource has no part to play in authentication.

:::readingDuck{align="left"}

According to the authentication definition, the Relying Party (OAuth
Client) should know who the user is.

:::

Great point! This is currently not possible in the architecture that we
designed so far. Let's see how we can extend our architecture to provide
user information to the Relying Party.

## The ID Token

In order to give the Relying Party some user information, the Authorization
Server/Identity Provider can send an ID Token along with the Access Token.
The ID Token will be parsed by the OAuth Client/Relying Party in order to
find information about the user, and the Access Token is passed on as-is to
the Protected Resource. Here is the flow:

![Introducing the ID Token](../images/id-token.png "Introducing the ID Token")

:::note

The ID Token is solely meant for the Client. The ID Token is for the Client
to parse. The Client has no business parsing the Access Token. The Access
Token is simply forwarded to the Protected Resource.

:::

The ID Token is a JWT token. It can include a number of claims about the
user, such as the username, email, location etc.

Here is the updated OAuth 2.0 flow extended with user authentication,
including the ID Token:

1. User goes to the Strava website.
2. User clicks on the "Login with Facebook" button
3. User is redirected to the Facebook Identity Provider
4. User logs in successfully. (user has delegated authentication)
5. User is prompted to give Strava authorizations to make Facebook posts on
   the user's behalf. (OAuth authorization delegation)
6. User is redirected to Strava.
7. Strava exchanges its Authorization Code for the ID Token and the Access
   Token on the back channel.
8. Strava receives both tokens.
9. Strava parses the ID Token to show user-specific information on the app.
10. Strava makes a Facebook post on the user's behalf by passing the Access
    Token to the Facebook API.

:::giggleDuck

I really like the extension we made on top of OAuth 2.0 to give it
authentication capabilities. I wish there was a more standardized approach
for everyone to follow.

:::

:::starEyesMe{align="right"}

There is! And the best part is we have been learning this standardized
approach all this time!

:::

:::joyfulDuck{align="left"}

Wow! Let's go through this standardized authentication protocol built on
top of OAuth 2.0!!

:::

## OpenID Connect

The [OpenID Connect](https://openid.net/developers/how-connect-works/)
(OIDC) is an open standard published and controlled by the
[OpenID Foundation](https://openid.net/foundation/). It is an interoperable
authentication framework built on top of OAuth 2.0. It is a secure and
verifiable answer to the question “What is the identity of the person
currently using the browser or mobile app that is connected?”

Lucky for us, the security protocol that we have been developing from first
principles is the OpenID Connect protocol itself! A user authenticates
through an Identity Provider to get access to a Relying Party. The Relying
Party receives an ID Token that has the necessary information about the
user.

OIDC simply gives these roles their official names. The Identity Provider
becomes the **OpenID Provider (OP)**, and the Relying Party becomes the
**Relying Party (RP)**. The Client is still the Client, and the Protected
Resource is still the Protected Resource.

### OpenID Connect Flows

OIDC reuses OAuth's grant types, but adds a `response_type` that decides
what the authorization endpoint returns. There are three flows:

- **Authorization Code Flow** (`response_type=code`): the Client receives
  an Authorization Code, then exchanges it at the token endpoint for both
  tokens. The ID Token arrives over the back channel. This is the
  recommended flow, and it should be used with
  [PKCE](/posts/oauth-authorization-server#pkce).
- **Implicit Flow** (`response_type=id_token` or `id_token token`): tokens
  are returned straight from the authorization endpoint. It is a legacy
  flow and is no longer recommended, because the tokens end up in the
  browser's URL bar and history.
- **Hybrid Flow** (`response_type=code id_token`, `code token`,
  `code id_token token`): the ID Token comes from the front channel while
  an Authorization Code is redeemed on the back channel. It is useful when
  the Client needs user claims immediately, before the token exchange has
  completed.

We will stick to the Authorization Code Flow, just like we did in
[Part 4](/posts/oauth-authorization-server) and
[Part 5](/posts/oauth-grant-types).

:::tip

Every OIDC request MUST include the `openid` scope. No `openid`, no ID
Token — the request is just a plain OAuth authorization request.

:::

### Discovery and Signing Keys

Before it can do anything, a Client needs to know where the OP's endpoints
live and which keys it signs ID Tokens with. Rather than hard-coding all of
that, an OIDC Client fetches the OP's discovery document from
`/.well-known/openid-configuration`:

```json
{
  "issuer": "https://auth-server",
  "authorization_endpoint": "https://auth-server/authorize",
  "token_endpoint": "https://auth-server/token",
  "userinfo_endpoint": "https://auth-server/userinfo",
  "jwks_uri": "https://auth-server/.well-known/jwks.json",
  "scopes_supported": ["openid", "profile", "email", "phone", "address"],
  "id_token_signing_alg_values_supported": ["RS256"]
}
```

The `jwks_uri` points to a **JWK Set** — the OP's public signing keys. The
Client fetches these keys and uses the `kid` (key ID) from the ID Token's
header to pick the right one. This is the same mechanism we covered in the
[Access Token post](/posts/oauth-access-token#asymmetric-signatures-with-rs256):
the OP signs with its private key, and the Client verifies with the
matching public key. It also means the OP can rotate its keys without
redeploying every Client.

### The ID Token Claims

Just as we discussed, the OIDC spec defines standardized claims for an ID
Token:

| Claim       | Level       | Meaning                                                                                                                                             |
| ----------- | ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| `iss`       | REQUIRED    | Which OpenID Provider is making this statement.                                                                                                     |
| `sub`       | REQUIRED    | Who authenticated. The identifier for the user at this issuer.                                                                                      |
| `aud`       | REQUIRED    | **Who this statement is for.** Must contain Strava's `client_id`.                                                                                   |
| `exp`       | REQUIRED    | When the statement stops being accepted.                                                                                                            |
| `iat`       | REQUIRED    | When it was issued.                                                                                                                                 |
| `auth_time` | Conditional | When the user actually authenticated. Required if `max_age` was requested.                                                                          |
| `nonce`     | Conditional | Required in the token if it was sent in the request.                                                                                                |
| `azp`       | Conditional | The party the token was issued to. Required when `aud` is a single value different from the authorized party, or when there are multiple audiences. |
| `at_hash`   | Conditional | Hash of the Access Token. Present when the Access Token is returned from the authorization endpoint (Implicit and Hybrid flows).                    |
| `c_hash`    | Conditional | Hash of the Authorization Code. Present in the Hybrid flow.                                                                                         |
| `acr`/`amr` | OPTIONAL    | How strongly, and by what method, they authenticated.                                                                                               |

For a full list see
[section 2 in the spec](https://openid.net/specs/openid-connect-core-1_0.html#IDToken).

The spec also states that the ID Token must be a signed JWT token. We
already went through JWT tokens and token signing in the
[last blog](/posts/oauth-access-token).

Two claims deserve a closer look, because they are the ones Client
developers most often forget to check:

- `nonce` binds the ID Token to the specific login attempt the Client
  started.
- `aud` and `azp` tie the ID Token to a specific Client.

We will come back to both when we validate the token.

### Requesting The ID Token

Enough theory — here is the actual exchange for a login. The Client starts
the Authorization Code Flow by sending the user to the Authorization Server
(the OP) with the `openid` scope, a `nonce`, and a `state`:

```http
GET /authorize?response_type=code&client_id=strava&redirect_uri=https%3A%2F%2Fstrava.example.com%2Fcallback&scope=openid%20profile%20email&state=af0ifjsldkj&nonce=n-0S6_WzA2Mj&code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM&code_challenge_method=S256 HTTP/1.1
Host: authorization-server:9001
```

- `scope=openid` marks this as an OIDC request. `profile` and `email`
  additionally ask for user claims.
- `state` protects the callback against
  [CSRF](/posts/oauth-client#the-state-parameter).
- `nonce` is the freshly generated random value that we will check later.
- `code_challenge` is the [PKCE](/posts/oauth-authorization-server#pkce)
  proof.

The user authenticates and consents, and the OP redirects them back with an
Authorization Code and the original `state`:

```http
GET /callback?code=SplxlOBeZQQYbYS6WxSbIA&state=af0ifjsldkj HTTP/1.1
Host: strava.example.com
```

The Client checks that `state` matches, then redeems the code on the back
channel:

```http
POST /token HTTP/1.1
Host: authorization-server:9001
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&
code=SplxlOBeZQQYbYS6WxSbIA&
redirect_uri=https%3A%2F%2Fstrava.example.com%2Fcallback&
client_id=strava&
code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

The token endpoint responds with both the Access Token and the ID Token:

```json wrap
{
  "access_token": "WSaB2y2L-9_2JP-RMSbyPqlH",
  "token_type": "Bearer",
  "expires_in": 3600,
  "id_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6ImF1dGhzZXJ2ZXIifQ.eyJpc3MiOiJodHRwczovL2F1dGgtc2VydmVyIiwic3ViIjoiaGFtemEiLCJhdWQiOiJzdHJhdmEiLCJhenAiOiJzdHJhdmEiLCJleHAiOjE3OTAwMDM2MDAsImlhdCI6MTc5MDAwMDAwMCwiYXV0aF90aW1lIjoxNzkwMDAwMDAwLCJub25jZSI6Im4tMFM2X1d6QTJNaiJ9.jYPxc7MssKOULkumKjGJfk7HasOtp_hXPN-svN6bAc_GMr-dTdU9wsf-mdzM1dHEIkwQNU4vBapHvx8M3-RNz4UdOpBteastST6YK0DdEn6j5cMTYWfGHYRLmdfNNWz_oGiHQ5m7HDdKEm3AUVtoqptFA0v5j_8ZsSpX1O3QC2x5sxPHoY9FjTzFZTY4_5y1a1sKAmBlcvmYULQ73oNOg6wkUacaVDy2D0YOlnJJ537uhXxjRgn9ho0FUyRSYeO-OId_PeHwpui2-3S0xNsIzLkTZ_JHxpH6xA0CJoYeqZec1eAhKclZSP0-9w-IVW0muG54_gKEYJaB-NnVZ5unnA"
}
```

Decoded, the ID Token payload looks like this:

```json
{
  "iss": "https://auth-server",
  "sub": "hamza",
  "aud": "strava",
  "azp": "strava",
  "exp": 1790003600,
  "iat": 1790000000,
  "auth_time": 1790000000,
  "nonce": "n-0S6_WzA2Mj"
}
```

Notice the `nonce` comes back exactly as it was sent, and `aud`/`azp` hold
Strava's `client_id`. We will verify both of them in a moment.

:::magnifyingglassme

Let's take a deeper look at the Client and how it verifies the ID Token
from the Identity Provider.

:::

## Validating The ID Token

When the ID Token reaches the Client, the Client should not accept it at
face value. Just like the Access Token for the Protected Resource, a series
of checks must pass before the ID Token is trusted. But the order matters:
verify the signature first, because every other check is meaningless if the
token could have been forged.

The Client should make sure that:

1. The ID Token is a well-formed JWT with three base64url-encoded parts.
2. The signature is valid, checked against the OP's public key.
3. The `iss` claim is the OP you expect.
4. The `aud` claim contains your `client_id`, and `azp` (if present)
   matches.
5. The `exp`, `iat` and `auth_time` values are valid.
6. The `nonce` claim matches the value you sent.
7. Any `at_hash`/`c_hash` matches the Access Token or Authorization Code.

The first and fifth checks are the same checks any JWT consumer makes. The
others are where OIDC earns its security, so let's look at each one.

### Verify The Signature First

The ID Token is a signed JWT, which means it is a JWS. The Client verifies
the signature with the public key it fetched from the OP's `jwks_uri`,
picking the key whose `kid` matches the ID Token's header. If the signature
does not verify, the token is rejected and nothing else is checked.

The Client must also pin the algorithms it will accept (from
`id_token_signing_alg_values_supported`), and reject `alg: none` and
anything else. Never let the token's own header decide how it will be
verified.

:::suspiciousDuck

Can't I just decode the token and read the claims? It's only base64!

:::

:::me

No! base64url is encoding, not encryption. Anyone can read the claims, and
anyone can write new ones. Without signature verification, `sub` could say
anything.

:::

### Verify The Issuer

The `iss` claim must exactly equal the issuer you expect — the `issuer`
value from the discovery document. This confirms the token came from the OP
you trust, and not from an attacker's server with a similar-looking name.

### Verify The Audience

The `aud` claim must contain this Client's `client_id`. This is what stops
**token substitution**: if an ID Token minted for another Client is
replayed into this one, the `aud` check rejects it. If the `azp` claim is
present, it must equal this Client's `client_id` as well.

:::attackerDuck

I have a valid ID Token that an OP issued for Client A. Let me replay it at
Client B — the signature is genuine, so Client B will accept it, right?

:::

:::me

Wrong. That token's `aud` names Client A, and Client B is checking for its
own `client_id`. The token gets rejected, and I never see Client A's user.

:::

When the ID Token is handed to the Client directly by the authorization
endpoint (the Implicit or Hybrid flows), the Client should also check
`at_hash` and `c_hash`. These are hashes of the Access Token and the
Authorization Code, so checking them binds the three artifacts together and
blocks an attacker from swapping one for another.

### Verify The Time Claims

The `exp` claim must be in the future, and `iat` should not be in the
future either (allow for a little clock skew). If the request used
`max_age`, then `auth_time` must be recent enough to satisfy it. Rejecting
stale tokens prevents an old but otherwise valid ID Token from being
accepted long after it was issued.

### Verify The nonce

Here is the attack the signature, issuer and audience checks do **not**
catch. An ID Token is valid for its whole lifetime. If an attacker captures
a real one — from a shared computer, a malicious browser extension, or a
leaky log — they can replay it into their own session, and every check so
far will pass. This is an **ID Token replay attack**, and the `nonce` is
what defeats it.

Before redirecting the user, the Client generates a fresh, unpredictable
`nonce`, stores it against the user's session, and sends it in the
authorization request. The OP echoes it back as a claim in the ID Token. On
the way back, the Client compares the two. If the `nonce` is missing or
does not match, the login is rejected:

:::attackerDuck

I captured Farah's ID Token from yesterday's login. If I inject it into my
own session, the Client will think I'm Farah!

:::

:::me

Not after a `nonce` check. Your captured token carries yesterday's `nonce`,
but the Client is expecting the fresh one it just generated for my session.
The values won't match, and the login fails.

:::

A `nonce` is only present in the ID Token if the Client sent one. If you
send a `nonce`, you MUST verify it.

### Putting It Into Code

Here is what the check looks like in Go, using
[`github.com/golang-jwt/jwt/v5`](https://github.com/golang-jwt/jwt) and
[`github.com/MicahParks/keyfunc/v3`](https://github.com/MicahParks/keyfunc):

```go
// Fetch the OP's signing keys from its jwks_uri.
keys, err := keyfunc.NewDefault([]string{
    "https://auth-server/.well-known/jwks.json",
})
if err != nil {
    return err
}

// Parse verifies the signature, issuer, audience and expiry.
token, err := jwt.Parse(rawIDToken, keys.Keyfunc,
    jwt.WithIssuer("https://auth-server"),
    jwt.WithAudience("strava"),
    jwt.WithExpirationRequired(),
)
if err != nil {
    return err
}

claims := token.Claims.(jwt.MapClaims)

// Bind the ID Token to the login attempt we started in the browser.
if nonce, _ := claims["nonce"].(string); nonce != sessionNonce {
    return errors.New("nonce mismatch")
}

// `sub` is the stable, locally-unique user identifier.
userID, _ := claims["sub"].(string)
```

A couple of things to notice:

- `jwt.Parse` rejects an unsigned token, and it only accepts the algorithms
  the library is configured to allow.
- The `nonce` is checked by hand, because it is a value from the user's
  session that the library knows nothing about.
- The Client should key the user off `sub`, never `email`, because email
  addresses can change or be reassigned.

### The UserInfo Endpoint

The IdP can control the amount of user information given to the Client. The
IdP can also provide a UserInfo endpoint. As proof that the Client is able
to request this information, the Client sends a request to the UserInfo
endpoint with the Access Token that it first received with the ID Token.
Here is an example call:

```http
GET /userinfo HTTP/1.1
Host: authorization-server:9001
Authorization: Bearer 987tghjkiu6trfghjuytrghj
```

Here is what the response might look like from the IdP:

```json
{
  "sub": "hamza",
  "name": "Hamza Masood",
  "preferred_username": "hamza",
  "email": "hamza@example.com",
  "email_verified": true,
  "picture": "https://example.com/hamza.jpg"
}
```

:::confusedDuck

You said that the IdP can control the amount of user information that can
be given to the Client. How is that possible when the Client just sends an
Access Token?

:::

The Access Token is tied to the scopes that were requested. We talked about
authorization scopes [previously](/posts/oauth-protected-resource#scope).
OIDC defines a group of standard scopes for requesting user information,
such as `profile`, `email`, `phone`, and `address`. All of these must be
requested together with the `openid` scope, which is what marks the request
as an OpenID Connect authentication request in the first place.

#### The "sub" Claim Check

The ID Token is not always the whole story. If the Client needs more
information than the ID Token carries, it can call the UserInfo endpoint,
as we just saw. That response has a `sub` claim too, and it MUST match the
`sub` in the ID Token. If the two disagree, the Client should reject the
response — otherwise a malicious or misconfigured OP could hand back a
different user's profile.

The `sub` is the only claim in the UserInfo response you can trust to bind
the response to the user you just authenticated. Everything else (name,
email, picture) could be anything.

## OpenID Connect Pitfalls

Extending the OAuth protocol to introduce authentication can be very
powerful, but implemented incorrectly can lead to devastating consequences.
Let's look at some ways in which OIDC can be implemented incorrectly.

### Access Token as Proof of Authentication

It might be tempting to assume that the user is logged in correctly on
receipt of an Access Token.

This can only really be true when the user initially logs in. If the Access
Token expires and is retrieved from a Refresh Token, then this statement
breaks down. The Client is not able to derive anything about the user's
authentication status from the Access Token.

It is possible to bake the user information into the Access Token, but the
Access Token might outlive the authentication session of the user, and this
user information in the Access Token would get forwarded to the Protected
Resource, which has no need for this user information. Also, there is
currently no standardized method for adding user information to the Access
Token, so every Authorization Server would have its own format.

### Lack of Audience Restrictions

Let's say there are credentials for 100 users in the Identity Provider, and
each user logs into their Strava account, and subsequently Strava makes a
Facebook post on the user's behalf. How can the Identity Provider make sure
that the ID Token is handed to the correct Client, and the Access Token is
always directed to the correct Protected Resource?

If an ID Token meant for Client #3 is sent to Client #50 instead, then
Client #50 would receive user information that was not meant for it.

The ID Token is only meant for the Client and the Access Token is only
meant for the Protected Resource. For example, a Protected Resource should
never receive an ID Token.

This problem can be mitigated by providing Client identifiers in the ID
Token, and Protected Resource identifiers in the Access Token. This is
known as defining the audience, and it is exactly the `aud`/`azp` check we
performed earlier.

### Trusting The "alg" Header

A Client that lets the token's own header decide how to verify it is a
Client that can be fooled. The classic attacks are `alg: none` (some early
libraries happily accepted unsigned tokens) and algorithm confusion (using
the OP's RSA public key as if it were an HMAC secret). The fix is the same
in both cases: the Client pins the algorithms it accepts, based on
`id_token_signing_alg_values_supported` from the discovery document, and
rejects everything else before it even looks at the signature.

## Conclusion

:::me

And that's OpenID Connect! Authentication now rides on top of the OAuth 2.0
you already knew.

:::

OAuth 2.0 is a delegation protocol, and that is all it will ever be. We
built authentication on top of it by adding an ID Token, a signed JWT that
tells the Relying Party who the user is.

Along the way we settled the Relying Party's identity - it is the OAuth
Client - and walked the Authorization Code Flow that requests and returns
the ID Token. Then we learned how a Client earns the right to trust it:

- Verify the signature against the OP's public key from `jwks_uri`.
- Check `iss`, reject a mismatched issuer.
- Check `aud` and `azp`, which stop token substitution.
- Check `exp`/`iat`/`auth_time`, which reject stale tokens.
- Check `nonce`, which stops replay.
- Check that the UserInfo `sub` matches the ID Token's `sub`.

That is the whole security story of OIDC. Everything else is plumbing.

:::bothThumbsUpDuck

Well done! That was a lot of information. See you in the next post!

:::

If you want to revisit any of the information, start from
[Part 1](/posts/introduction-to-oauth) and work forward.

## Further Reading

- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
  — especially section 2 (ID Token), section 3.1.3.7 (validation) and
  section 16 (security considerations).
- [OpenID Connect FAQ](https://openid.net/faq/)
- [OAuth 2.0 Security Best Current Practice (RFC 9700)](https://datatracker.ietf.org/doc/html/rfc9700)
- [OAuth 2.0 Authorization Server Metadata (RFC 8414)](https://datatracker.ietf.org/doc/html/rfc8414)
- [JSON Web Token (RFC 7519)](https://www.rfc-editor.org/rfc/rfc7519)
