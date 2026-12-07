---
title: "Part 7 - OpenID Connect"
published: 2026-09-20
draft: false
description:
  "Why an Access Token can never tell you who the user is, what the ID
  Token adds, and how nonce, aud and the UserInfo sub-check stop code
  injection and token substitution."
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
on top of an already working OAuth 2.0 setup.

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
or the OAuth Protected Resource.

Here are the matchings between both protocols:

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

Here are the OAuth components:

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

If the user clicks on "Login with Facebook", this would mean that the
Facebook Authorization Server needs to be extended to support this
functionality. NOT the Facebook API (Protected Resource). This is why the
Identity Provider matches the Authorization Server. I am mentioning this
point so people do not get confused with the "login with Facebook" button.
After pressing this button, the request will go straight to the Facebook
Identity Provider, which can be an extension of the Facebook Authorization
Server. We will see exactly how this is done later on in this blog.

### Relying Party As The OAuth Protected Resource

Let's map out all the elements involved, and walk through a flow of the
user pressing the "Login With Facebook" button on Strava. We will assume
that all OAuth entities have been extended with functionalities to perform
the authentication flow we mentioned in the previous section.

- OAuth Resource Owner (authentication flow user): You
- OAuth Client: Strava
- OAuth Protected Resource (authentication flow Relying Party): Facebook
  API
- OAuth Authorization Server (authentication flow Identity Provider):
  Facebook Authorization Server

1. User goes to the Strava website.
2. User clicks on the "Login with Facebook" button
3. User is redirected to the Facebook Identity Provider
4. User logs in successfully
5. User is redirected to the Relying Party, which in this case is the
   Facebook API!

:::gaspDuck

That's not what we want!!

:::

The user should have been redirected back to Strava. Not the Facebook API.
The Facebook API doesn't even have a UI to show the user. It's just an API
to make a Facebook post on the user's behalf.

:::runningMe

Time to jog your brain! Try to pause here and think exactly what went
wrong. Reread the "Figuring Out an Authentication Protocol" section again.

:::

The root cause of the problem is that our authentication protocol is
designed to redirect the user to the Relying Party after successful login.
In this case, the relying party is the Facebook API.

This problem also breaks the OAuth protocol. The user is now communicating
directly with the Protected Resource (Relying Party). The user should only
directly communicate with either the Client or the Authorization Server
(Identity Provider). Never the Protected Resource. Thinking about our
example: there is no need for the user to interact with the Facebook API in
order for Strava to make a Facebook post on the user's behalf.

:::sickDuck

What a mess! Let's see if we can fix this redirect problem in the next
section.

:::

### Relying Party As The OAuth Client

Let's consider having the Relying Party be the OAuth Client?

:::confusedDuck

If the Relying Party is the OAuth Client then what use is the OAuth
Protected Resource for authentication purposes? Since we would authenticate
only through the client and not touch the OAuth Protected Resource.

:::

Correct! For the purposes of just trying to fit our authentication protocol
on top of OAuth, let's consider the Protected Resource and the
Authorization Server to be one component. That component will be named the
Identity Provider.

Here is the current OAuth architecture that supports our authentication
protocol:

![Current OAuth architecture that supports our authentication protocol](../images/oidc-foundation.png "Current OAuth architecture that supports our authentication protocol")

:::me

Let's run through the same flow as we did in the last section and see if we
hit a blocker.

:::

1. User goes to the Strava website.
2. User clicks on the "Login with Facebook" button
3. User is redirected to the Facebook Identity Provider
4. User logs in successfully
5. User is redirected to the Relying Party, which in this case is Strava!

The user has successfully logged into Strava using their Facebook
credentials.

:::proudDuck

That's great! The user can finally login successfully. We successfully
built an authentication protocol on top of OAuth 2.0!

:::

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
7. Strava can now request the ID Token and the Access Token.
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
principles is the OpenID Connect Protocol itself! A user authenticates
through an Identity Provider to get access to a Relying Party. The Relying
Party receives an ID Token that has the necessary information about the
user.

### OpenID Connect ID Token

Just as we discussed, the OIDC spec defines standardized claims for an ID
Token:

| Claim       | Level       | Meaning                                                                    |
| ----------- | ----------- | -------------------------------------------------------------------------- |
| `iss`       | REQUIRED    | Which OpenID Provider is making this statement.                            |
| `sub`       | REQUIRED    | Who authenticated. The identifier for the user at this issuer.             |
| `aud`       | REQUIRED    | **Who this statement is for.** Must contain Strava's `client_id`.          |
| `exp`       | REQUIRED    | When the statement stops being accepted.                                   |
| `iat`       | REQUIRED    | When it was issued.                                                        |
| `auth_time` | Conditional | When the user actually authenticated. Required if `max_age` was requested. |
| `nonce`     | Conditional | Required in the token if it was sent in the request.                       |
| `acr`/`amr` | OPTIONAL    | How strongly, and by what method, they authenticated.                      |

For a full list see
[section 2 in the spec](https://openid.net/specs/openid-connect-core-1_0.html#IDToken).

The spec also states that the ID Token must be a signed JWT token. We
already went through JWT tokens and token signing in the
[last blog](/posts/oauth-access-token).

As we saw in the previous section, the ID Token is issued alongside the
Access Token. This is because the two tokens have different audiences. The
ID Token is intended for the Client, while the Access Token is intended for
the Protected Resource.

Here is an example response from an Identity Provider that gives both the
ID Token and Access Token:

```json wrap
{
  "access_token": "WSaB2y2L-9_2JP-RMSbyPqlH",
  "token_type": "Bearer",
  "id_token": "eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiJ9.eyJpc3MiOiJodHRwczovL2F1dGgtc2VydmVyIiwic3ViIjoiaGFtemEiLCJhdWQiOiJzdHJhdmEiLCJleHAiOjE3NzQ4NzU2MDAsImlhdCI6MTc3NDg3MjAwMH0.IqT_w_lsJHdt3AbNcmVluOIb-MX2EdvP3oO-EYHO-1RqOkYx3gzLAlDZWpMwQwGM0T4J33nrM7ACoPt_ia8AEhwwVlfG1pkJx1312EcrHyz3-CZyJOo_ltT4zrpfZpvP9FyMdtK6gspZiS99U5m3EPSs15J4IdeRWfaPKNHMSuGliojTP1XlD4Oe-95AHJJGVlpBDKq0XQ57dJ72FsWynHXq5iOQ4r9KOxHjpoPc6pjNQ2dyxR5zyJCZAGtcS0dLtM8PkqXKEwycUpDDsbDL0GeNgc-ntwfP0iFIot1032gqFlz2DL5R1_C4pRoOTWka14i6_9PTET1p6u-vvMjtBQ"
}
```

Notice that the ID Token is signed, which is a requirement for the OIDC
protocol.

:::magnifyingglassme

Let's take a deeper look at the Client and how it verifies the ID Token
from the Identity Provider.

:::

## Validating The ID Token

When the ID Token reaches the client, the client should not accept the ID
Token at face value. Just like the Access Token for the Protected Resource,
some checks should be performed before the ID Token is used:

The client should make sure that:

- The ID Token is a valid JWT token with base64url-encoded parts.
- The Client can validate the signed JWT token against the public key of
  the IdP.
- All the claims in the ID Token can be parsed correctly.
- The ID Token is published by the expected/trusted IdP by checking the
  `iss` claim.
- The ID Token is directed to the client itself by checking the `aud`
  (audience) claim.
- Confirm that the expiration, issued-at, and not-before timestamp values
  are not out of date.

### The UserInfo Endpoint

The IdP can control the amount of user information given to the client. The
IdP can also provide a UserInfo endpoint. As proof that the client is able
to request this information, the client sends a request to the UserInfo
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
be given to the client. How is that possible when the client just sends an
Access Token?

:::

The Access Token is tied to the scopes that were requested. We talked about
authorization scopes [previously](/posts/oauth-protected-resource#scope).
OIDC defines a group of standard scopes for requesting user information,
such as `profile`, `email`, `phone`, and `address`. All of these must be
requested together with the `openid` scope, which is what marks the request
as an OpenID Connect authentication request in the first place.

## OpenID Connect Pitfalls

Extending the OAuth protocol to introduce authentication can be very
powerful, but implemented incorrectly can lead to devastating consequences.
Let's look at some ways in which OIDC can be implemented incorrectly.

### Access Token as Proof of Authentication

It might be tempting to assume that the user is logged in correctly on
receipt of an Access Token.

This can only really be true when the user initially logs in. If the Access
Token expires and is retrieved from a Refresh Token, then this statement
breaks down. The client is not able to derive anything about the user's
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
that the ID Token is handed to the correct client, and the Access Token is
always directed to the correct Protected Resource?

If an ID Token meant for client #3 is sent to client #50 instead, then
client #50 would receive user information that was not meant for it.

The ID Token is only meant for the Client and the Access Token is only
meant for the Protected Resource. For example, a Protected Resource should
never receive an ID Token.

This problem can be mitigated by providing client identifiers in the ID
Token, and Protected Resource identifiers in the Access Token. This is
known as defining the audience.
