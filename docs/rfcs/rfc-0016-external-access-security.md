# RFC 0016 - External Access Security

| Field         | Value                                       |
|---------------|---------------------------------------------|
| Number        | 0016                                        |
| Title         | External Access Security                    |
| Status        | Draft                                       |
| Type          | Standards Track                             |
| Layer / Plane | Cross-cutting / L7 / Control                |
| Author        | Agent-OS maintainers                        |
| Created       | 2026-04-25                                  |
| Updated       | 2026-04-25                                  |
| Supersedes    | -                                           |
| Superseded-by | -                                           |
| Requires      | RFC 0008, RFC 0009, RFC 0010, RFC 0012, RFC 0013 |
| Companion     | RFC 0017                                    |

## Abstract

This RFC defines the security contract for every external path into
Agent-OS: HTTP APIs, dashboards, webhooks, chat bots, SSH/operator CLI
bridges, browser sessions, and public model endpoints. It applies deployed
internet security mechanisms: TLS, OAuth/OIDC or equivalent identity,
short-lived tokens, scoped API keys for machines, webhook signatures, CSRF
protection, CORS allowlists, rate limits, replay protection, input
validation, and audit.

## Status of this memo

Draft. It is intentionally prescriptive for internet-facing systems and
compatible with local single-user deployments.

## 1. Introduction

### 1.1 Motivation

Agent systems are attractive ingress targets because a single accepted command
can start tool use, model calls, memory reads, code changes, or control-plane
operations. External access security must treat ingress as a conversion from
untrusted network input to signed, provenance-tagged internal transactions.

### 1.2 Scope

In scope:

- Public HTTP APIs and dashboards
- Chat and webhook ingress
- CLI commands that cross a user or host boundary
- Authentication and authorization
- Replay protection, request signing, rate limits, and abuse controls
- Browser-specific controls such as CSRF and CORS
- Secret and credential handling at ingress

### 1.3 Non-goals

Out of scope:

- Internal file-drop transaction integrity. See RFC 0017.
- Sandbox enforcement. See RFC 0013.
- Product-specific account management UX.

### 1.4 Terminology

**Ingress** means any input crossing from outside the Agent-OS trust boundary
into an Agent-OS component. **Public ingress** means internet-accessible
ingress. **Operator ingress** means human administrative access.

## 2. Requirements

- **REQ-1 (MUST):** Public ingress MUST use TLS. Plain HTTP MAY be used only
  on loopback or private development networks.
- **REQ-2 (MUST):** Public ingress MUST authenticate every non-public
  operation. Network location alone MUST NOT imply trust.
- **REQ-3 (MUST):** Authorization MUST be checked per operation and per
  object, not only per route.
- **REQ-4 (MUST):** Authentication tokens MUST be short-lived and audience
  scoped. JWT validation MUST pin accepted algorithms and validate issuer,
  audience, expiry, and not-before claims.
- **REQ-5 (MUST):** API keys MUST identify machine clients only. API keys
  MUST NOT be used as user authentication.
- **REQ-6 (MUST):** Webhooks MUST verify provider signatures or HTTP message
  signatures and MUST enforce timestamp freshness to prevent replay.
- **REQ-7 (MUST):** Browser state-changing routes MUST enforce CSRF
  protection unless they use bearer-token APIs without ambient cookies.
- **REQ-8 (MUST):** CORS MUST use explicit origin allowlists. Wildcard CORS
  MUST NOT be used with credentials.
- **REQ-9 (MUST):** Ingress MUST enforce rate limits and resource quotas for
  login, webhook, model, tool, and command endpoints.
- **REQ-10 (MUST):** Ingress MUST validate content type, size, encoding, and
  schema before creating internal messages.
- **REQ-11 (MUST):** Ingress MUST translate accepted input into an RFC 0012
  envelope with `provenance` set to `human`, `tool`, `webhook`, or `system`.
- **REQ-12 (MUST):** Ingress MUST call the RFC 0013 PEP before dispatching
  commands to agents, tools, memory, or control-plane operations.
- **REQ-13 (MUST):** Secrets and tokens MUST NOT appear in URLs, logs,
  prompts, events, Discord messages, or file-drop bodies.
- **REQ-14 (MUST):** Failed authentication, denied authorization, replay
  rejection, rate-limit rejection, and webhook signature failure MUST emit
  RFC 0010 security events.
- **REQ-15 (SHOULD):** User-facing authentication SHOULD use OAuth 2.0/OIDC
  with current security best practices or an equivalent managed identity
  provider.
- **REQ-16 (SHOULD):** Administrative access SHOULD require MFA and
  re-authentication for sensitive operations.
- **REQ-17 (SHOULD):** Public deployments SHOULD terminate TLS and enforce
  request limits at a mature reverse proxy or API gateway.
- **REQ-18 (MAY):** Local single-user deployments MAY rely on OS user
  identity and SSH, provided services bind to loopback or private interfaces
  and do not expose privileged endpoints publicly.
- **REQ-19 (MUST):** Dashboard and HTTP control surfaces MUST bind to
  loopback by default.
- **REQ-20 (MUST):** Startup validation MUST fail for a non-loopback bind
  unless authentication, authorization, TLS or trusted proxy config, rate
  limits, CORS policy, and audit config are explicitly declared.
- **REQ-21 (MUST):** Public ingress MUST be opt-in per surface or route with
  an explicit `public: true` or equivalent setting.
- **REQ-22 (MUST):** Trusted reverse proxy headers MUST be accepted only from
  configured proxy addresses. Untrusted `X-Forwarded-*` headers MUST be
  ignored.

## 3. Design

### 3.1 Ingress classes

| Class | Examples | Minimum security |
|-------|----------|------------------|
| `public_read` | public status page | TLS, rate limits, no secrets |
| `user_command` | chat command, dashboard action | authenticated user, per-command authorization |
| `operator_admin` | `agentctl apply`, pause/resume | MFA or local OS auth, policy check, audit |
| `webhook` | Discord, GitHub, payment hooks | signature, timestamp, replay cache |
| `machine_api` | CI, integration client | scoped key or OAuth client credentials |
| `model_endpoint` | remote inference API | auth, quota, payload limits, no prompt logging |

Every ingress surface MUST declare its exposure class:

| Exposure | Meaning | Default |
|----------|---------|---------|
| `local` | loopback or same-user CLI only | allowed |
| `lan` | private network only | explicit opt-in |
| `public` | internet reachable | explicit per-route opt-in |
| `cross_org` | third-party or partner traffic | explicit per-endpoint opt-in |

Moving from a lower exposure class to a higher one is a security-relevant
config change and MUST be audited.

### 3.2 Authentication profiles

| Profile | Use | Required mechanism |
|---------|-----|--------------------|
| `local_os` | single-user laptop or local runtime host | OS user plus file permissions or SSH |
| `oauth_user` | browser/dashboard/API user | OAuth 2.0/OIDC, short sessions |
| `machine_key` | service integration | random high-entropy key, hashed at rest, scoped |
| `webhook_sig` | provider callbacks | HMAC or HTTP message signature |
| `mtls_workload` | service-to-service ingress | mutual TLS or workload identity |

### 3.3 Authorization model

Authorization input is:

```json
{
  "subject": {"kind": "user", "id": "alice"},
  "authn": {"method": "oauth_user", "mfa": true},
  "action": "control.config.apply",
  "object": {"kind": "config", "id": "layers/L5-genome.yaml"},
  "request": {"ip_class": "public", "surface": "dashboard"}
}
```

The PEP MUST deny unless policy allows the exact action and object. Object
IDs supplied by the client are untrusted and MUST be checked against server
side ownership or policy.

### 3.4 Webhook verification

Webhook receivers MUST:

1. Read the raw request body before parsing.
2. Verify the provider signature or RFC 9421 HTTP message signature.
3. Verify timestamp freshness. Default maximum skew is 300 seconds.
4. Check a replay cache keyed by signature or event id.
5. Parse and validate schema.
6. Create an RFC 0012 envelope with `provenance: webhook`.
7. Dispatch only after RFC 0013 policy approval.

### 3.5 Browser controls

Dashboards using cookie sessions MUST set:

- `HttpOnly`
- `Secure` when not on loopback
- `SameSite=Lax` or stricter
- CSRF token on state-changing requests

Dashboards MUST NOT expose raw secret values. Secret fields are write-only
from the UI perspective.

### 3.6 Rate limits and quotas

Ingress MUST support independent limits for:

- authentication attempts
- webhook events per provider
- commands per subject
- model requests by subject and task class
- request body size
- concurrent long-running actions

Rate-limit decisions SHOULD be keyed by subject first, then client id, then
source network. IP-only limits are insufficient for authenticated APIs.

### 3.7 Event mapping

| Event op | When |
|----------|------|
| `authn_success` | successful authentication |
| `authn_fail` | failed authentication |
| `authz_deny` | authorization denied |
| `ingress_accept` | request accepted and enveloped |
| `webhook_replay_reject` | replay cache hit |
| `webhook_signature_fail` | invalid signature |
| `rate_limit` | request rejected by quota |

Events MUST include the surface and subject but MUST NOT include secrets,
tokens, raw prompts, or full webhook payloads.

## 4. Compatibility

Local single-host deployments can comply at Level 0 by binding services to
loopback/private LAN, using SSH for operator access, and creating RFC 0012
envelopes for accepted external messages. Any internet-facing deployment MUST
implement authentication, authorization, rate limits, and webhook verification
before exposure.

## 5. References

- [NIST SP 800-207, Zero Trust Architecture](https://csrc.nist.gov/pubs/sp/800/207/final)
- [RFC 9700, OAuth 2.0 Security Best Current Practice](https://www.rfc-editor.org/rfc/rfc9700)
- [RFC 8725, JSON Web Token Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html)
- [RFC 9421, HTTP Message Signatures](https://www.ietf.org/rfc/rfc9421)
- [OWASP API Security Top 10 2023](https://owasp.org/API-Security/editions/2023/en/0x11-t10/)
- [OWASP API2:2023 Broken Authentication](https://owasp.org/API-Security/editions/2023/en/0xa2-broken-authentication/)
- [OWASP Top 10 for Large Language Model Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
