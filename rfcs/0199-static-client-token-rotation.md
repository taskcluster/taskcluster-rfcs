# RFC 0199 - Rotate static client access tokens without downtime
* Comments: [#199](https://github.com/taskcluster/taskcluster-rfcs/pull/199)
* Proposed by: @petemoore

# Summary

Let a static client in `STATIC_CLIENTS` carry additional accepted access tokens, so its
token can be replaced without an outage. Only the auth service changes: no client
library, API or database change.

## Motivation

A client has exactly one access token, and auth checks every Hawk request, bewit and
temporary-credential certificate against it. Replacing a service's token fails
everything signed with the old one at once:

- the service's own API calls, until every service pod has restarted onto the new token;
- every temporary credential the service issued. Queue signs task credentials (until
  `takenUntil`), artifact upload credentials (up to 24 h) and download credentials
  (1 h); worker-manager signs worker credentials (96 h by default, up to 30 days);
  web-server signs UI login credentials (15 min). Rotating queue's token today fails
  every running task's `reclaimTask`, `createArtifact` and `reportCompleted`.

Auth's own rolling restart adds a second failure: `syncStaticClients` rewrites the token
in the database without publishing `clientUpdated`, so other auth pods keep the old token
for up to 20 minutes, and an old-config pod that restarts mid-rollout writes it back.

Taskcluster already supports overlapping secrets elsewhere: space-separated
`github.webhook_secret`, websocktunnel's `_A`/`_B` secrets, and `db_crypto_keys`.

# Details

## Configuration

Each `STATIC_CLIENTS` entry gains an optional `additionalAccessTokens` list, validated
like `accessToken` (22–66 characters, no duplicates, none equal to `accessToken`).
`accessToken` is still what `syncStaticClients` writes to the database.

## Verification

For a certificate's issuer, or a permanent credential's client ID, that is a `static/`
client, auth's signature validator accepts `accessToken` and every
`additionalAccessTokens` entry *from its own configuration* instead of the database's
token. `disabled`, `expires` and scopes still come from the database. Every auth pod then
validates the same set once it has the configuration, regardless of what other pods wrote
to the database, which also fixes the flip-flop for ordinary single-token changes. A
`static/` client in the database but not in this pod's configuration falls back to the
database token, as today.

A static client's token signs two kinds of request, and both accept every token in the
set. They differ only in how auth finds the token that was used:

- **Derived ("temporary") credentials**, which carry a certificate, including named ones
  via `issuer`. The issuer creates them offline, without telling auth: the certificate is
  signed with the issuer's token, and the request's Hawk key is HMAC(token, seed) of that
  same token. Auth compares each accepted token's HMAC with `certificate.signature` in
  constant time. The match tells it which token the issuer used, so it derives the key
  from that token and runs Hawk once. Retrying Hawk with another token would be wasted
  work, because a key derived from any other token can't match.
- **Registered ("permanent") credentials**, with no certificate: Hawk headers and bewits
  signed with the token itself. Here only the Hawk MAC can tell the tokens apart, and
  `hawk` takes one key per call, so on `Bad mac` only, auth retries
  `hawk.server.authenticate` / `hawk.uri.authenticate` with the next accepted token. Auth passes no `nonceFunc`, so retries share no state; each retry
  repeats credential loading and scope expansion. Report the error of the attempt whose
  MAC matched (e.g. `Stale timestamp`), else `Bad mac`, so messages and failure metrics
  keep their meaning.
- Log and count each success that used an additional token, labelled by the static
  client ID. This shows when the old token goes quiet, but an idle holder emits nothing,
  so the time bound below is the guarantee, not the metric.

Clients without additional tokens take exactly the current path.

## Rotation procedure

0. Deploy an auth version with this feature and complete its rollout. Earlier versions
   ignore the unknown field, so step 1 on them would revoke the old token immediately.
1. Auth: `accessToken: NEW`, `additionalAccessTokens: [OLD]`. Complete the rollout.
2. The client's holder (for a service: every Deployment, and any CronJob run in progress)
   switches to `NEW`.
3. Wait, from the moment the last holder of `OLD` stopped signing, for the longest
   lifetime of anything it signed with `OLD`, plus auth's 5-minute expiry grace:
   - queue: 24 h (artifact uploads)
   - worker-manager: the largest `reregistrationTimeout` stored on any live worker (up to
     30 days)
   - web-server: 15 min
   - other services: none, as they issue no credentials
   - root and deployment-defined `static/*` clients: up to 31 days for certificates;
     bewits signed directly with a static token have no upper bound
4. Auth: remove `OLD`. Complete the rollout.

To roll back after step 2, swap the two fields (`accessToken: OLD`,
`additionalAccessTokens: [NEW]`) rather than restoring the pre-step-1 configuration.
Document all of this in `ui/docs/manual/deploying/static-clients.mdx`, which describes no
rotation today.

## Compatibility

No changes to clients (Node, Go, Python, Rust, web, shell), the wire format, the API or
the database. The field is optional; existing configurations behave as before, apart from
static clients now being validated from configuration.

## Security

Additional tokens are deployment configuration like `accessToken`, and apply only to
`static/` clients, which the API cannot modify. They extend no credential: certificate
expiry and the 31-day cap still apply. While `OLD` is accepted, anyone holding it can mint
new certificates, so a suspected leak calls for a hard cut with no
`additionalAccessTokens`; removing `OLD` then invalidates everything it signed. A failed
check costs one attempt per accepted token, and its timing reveals only that a client has
additional tokens.

## Alternatives considered

- **Make static tokens resettable through the API**, like registered clients'
  `resetAccessToken`, which propagates immediately via `clientUpdated`. This is still a
  hard cut: it replaces the only token, so the service's pods and everything signed with
  the old token fail until they catch up, and the new token still has to reach the
  service's configuration and `STATIC_CLIENTS`, or the next auth start reverts it. It
  would also lose a deliberate property: static clients (including `*`-scoped ones such
  as root and queue) can only be changed by someone with access to the deployment's
  configuration, never by an API caller holding a leaked credential. This proposal keeps
  that property: additional tokens are deployment configuration too.
- **Database column for additional tokens.** Needs a migration and new versions of
  `get_client(s)` and `update_client_2`; configuration reaches the same result without.
- **Key-ID hint from clients.** Saves one attempt per request at the cost of changing six
  client implementations.
- **A second client ID per service.** The `static/taskcluster/*` set is fixed by
  `static-scopes.json`, and client IDs appear in scopes, issuer fields and audit logs.

## Open questions

- Worker credentials can live 30 days. Is that wait acceptable, or should the procedure
  force workers to re-register? Workers re-register with their current credentials, so
  that must finish before step 4.

# Implementation

* Tracker: (none yet)
* Implemented in: (none yet)
