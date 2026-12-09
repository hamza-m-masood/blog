---
title: "Part 8 - OIDC in the real world: Camunda and Auth0"
published: 2026-12-30
draft: true
description:
  "Connect Camunda 8 Run to Auth0 as an external OpenID Connect provider,
  then call the API with a user token and with a machine token."
tags: ["OAuth", "OIDC", "Camunda", "Auth0", "Security", "Authentication"]
series: "OAuth Simplified"
toc: true
---

This is an outline draft. Fill each section as the post develops.

## 1. Introduction

- Recap of blogs 1 to 7. One line and one link per part.
- What you will build: log in to Camunda with Auth0, and call the API with
  a machine token.
- Who this post is for. What the reader must know already.
- Prerequisites:
  - c8run version, and the supported Camunda version.
  - An Auth0 account.
  - A browser, `curl` and `jq`.
- Link to the example repository.
- One-paragraph summary of the two goals.

## 2. The flow at a glance

- Architecture diagram: browser, Camunda Orchestration Cluster, Auth0.
- The two flows:
  - Authorization Code Flow with PKCE for users.
  - Client Credentials Flow for machine tokens.
- A short sequence diagram: browser, cluster, Auth0.
- Note: authentication (who you are) and authorization (what you may do)
  are separate concerns.

## 3. Camunda OIDC requirements

- Endpoints Camunda needs:
  - discovery document,
  - authorization endpoint,
  - token endpoint,
  - JWKS endpoint,
  - end-session endpoint (optional),
  - revocation endpoint (optional).
- Required claims:
  - `iss` (issuer).
  - `aud` (audience). Camunda validates it, so it must match.
  - A username claim for user login.
  - A client id claim for machine tokens.
  - A groups claim, if you want group mapping.
- Redirect URI rules:
  - default `{baseUrl}/sso-callback`.
  - `/post-logout` for logout.
- The flow Camunda uses: Authorization Code Flow, not implicit. Mention
  PKCE.
- What the Camunda clients send:
  - client id, client secret, authorization server, audience, scope.
  - The client then fetches a token with the Client Credentials Flow.
- Roles and authorizations:
  - the first user needs the Admin role.
  - a machine client needs authorizations.

## 4. Preparing Auth0

- Create or reuse a tenant.
- Create a Regular Web Application for the Orchestration Cluster.
  - Record the client id and the client secret.
  - Set the allowed callback URL to `http://localhost:8080/sso-callback`.
- Create an API. The API defines the audience.
- Create a Machine to Machine application.
  - Enable its client grant for that API.
- Add an Auth0 Action that writes the custom username claim into user
  tokens.
  - Explain why this step is required. An Auth0 access token has no claim
    that only a user carries.
- Create users and roles. Assign access.
- Record the issuer URI.
  - Explain the trailing slash rule. Auth0 needs it.
- Extra: set the post-logout redirect URL.

## 5. Configuring Camunda (c8run)

- Where the config lives: `application.yaml` or environment variables.
- Enable the `oidc` profile. Turn off the built-in Keycloak and Identity.
- Set each value:
  - the authentication method,
  - client id,
  - client secret,
  - issuer URI,
  - redirect URI,
  - username claim,
  - client id claim,
  - groups claim,
  - audiences,
  - scope.
- Show one complete config block.
- Show the environment-variable form too.
- List every setting in a table.
- Optional settings:
  - RP-initiated logout.
  - The `revocation-endpoint-uri`.

## 6. Running Camunda

- Start c8run.
- Open the UI. Confirm the Auth0 login page appears.
  - Add a screenshot.
- Log in as a user. Then assign the Admin role to that user.
- Show the resolved username claim in the logs or on the roles page.
- Machine token part:
  - request a token with `curl` (Client Credentials Flow),
  - decode it with `jq`,
  - show `azp` or `client_id`, `aud` and `iss`,
  - call the REST API with `Authorization: Bearer`.
- Show the authorization step for the client id.

## 7. Observing the flow (optional appendix)

- Decode the JWT with `jq` and `jwt.io`.
- Use browser DevTools (Network tab) to see the redirect chain.
- Wireshark note: HTTPS hides the tokens. Keep it for the TLS handshake
  only, or skip it. If you keep it, add the TLS key log method.

## 8. Troubleshooting

- Audience mismatch: the token is rejected.
- Redirect URI mismatch.
- Issuer URI trailing slash.
- Missing user claim, because no Auth0 Action exists.
- Login works, but the UI says "not authorized". No Admin role yet.
- The IdP is unreachable from the cluster.

## 9. Conclusion and next steps

- What you proved.
- Point to the next blog. Examples: groups, mapping rules, or multiple
  IdPs.

## 10. Resources

- Camunda OIDC documentation.
- The Camunda JWT token claims reference.
- The Auth0 documentation.

## Notes on accuracy

- Version check: the OIDC settings use the unified
  `camunda.security.authentication.oidc` keys in Camunda 8.8 and later.
  Confirm that your c8run version supports an external OIDC provider.
  Several forum posts report friction on the 8.8.0 alpha builds.
- Claim table for Auth0: Camunda expects the username claim from your
  Action, and the client claim as `azp` (or `client_id` on the RFC 9068
  profile). State this in the post, because readers will copy it.
