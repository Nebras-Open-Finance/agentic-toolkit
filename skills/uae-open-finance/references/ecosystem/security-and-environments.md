# Security, environments & Postman setup

Reference for FAPI/OIDC security, environment URL patterns, certificates, and Postman
configuration. Read this for any auth, mTLS, certificate, environment-URL, traceability, or
Postman-setup question.

## Table of contents

- [1. Security model](#1-security-model)
- [2. Environment URL patterns](#2-environment-urls)
- [3. Certificates & credentials](#3-certificates)
- [4. Postman collection setup](#4-postman-setup)
- [5. Collection variables](#5-collection-variables)
- [6. Traceability — x-fapi-interaction-id](#6-traceability)
- [7. Support](#7-support)

---

## 1. Security model

The ecosystem is aligned with **OpenID Connect (OIDC)** and **FAPI (Financial-grade API)**,
adapted from UK Open Banking for the UAE context (UAE-specific identity such as Emirates ID;
Islamic-finance product support).

Expect, on the TPP-facing surface:

- **mTLS** (mutual TLS) on all trust-framework calls — client transport certificate required.
- **PAR** (Pushed Authorization Request) to initiate consent/authorization.
- **DPoP** (Demonstrating Proof-of-Possession) and/or signed requests, JWT-based tokens.
- Required FAPI request headers, including `x-fapi-interaction-id` (see §6).

Role reminders (do not blur these):

- The **API Hub** is the **OIDC Authorization Server** and issues **all** tokens.
- The **PSU authenticates at the LFI**, not at the Hub and not at the TPP.
- The **API Hub** validates token + consent on **every** request before proxying to the LFI's
  Ozone Connect endpoints.

For the precise security sections (header tables, token endpoints, discovery fields like
`ResourceServerUrl`), consult the TPP Standards "Security" pages in `community-standards` and
the `token`/`consent`/`registration` specs in `api-specs` — fetch live for exact field names.

## 2. Environment URLs

Host patterns (from the Postman collection). `{lfiCode}` / `[LFI CODE]` is the LFI's assigned
code; `auth1.*` is the OIDC/discovery surface and `rs1.*` is the API Hub resource server
(TPP-facing) surface.

**Model Bank (Sandbox)**
- Discovery: `https://auth1.altareq1.sandbox.apihub.openfinance.ae/.well-known/openid-configuration`
- Base URI: `https://rs1.altareq1.sandbox.apihub.openfinance.ae`

**Model Insurer (Sandbox)**
- Discovery: `https://auth1.altareq2.sandbox.apihub.openfinance.ae/.well-known/openid-configuration`
- Base URI: `https://rs1.altareq2.sandbox.apihub.openfinance.ae`

**LFI Pre-Production** (replace `[LFI CODE]`)
- Discovery: `https://auth1.[LFI CODE].preprod.apihub.openfinance.ae/.well-known/openid-configuration`
- Base URI: `https://rs1.[LFI CODE].preprod.apihub.openfinance.ae`

General shape: `https://{auth1|rs1}.{lfiCode}.{sandbox|preprod|prod}.apihub.openfinance.ae`.
(`rs1.{lfiCode}.{env}.apihub.openfinance.ae` is exactly the "API Hub resource server" surface
referred to in the terminology rule — confirm the production host pattern against current docs
before relying on it.)

## 3. Certificates

Before using the collection the application must be registered on the Sandbox or Production
trust framework and provisioned with a **Client Transport** certificate and a **Client Signing**
key. Items the user needs:

| Item | Description |
| --- | --- |
| `ClientId` | Client ID of the registered application |
| `RedirectURI` | Redirect URI registered against the application |
| Transport Certificate | Client transport certificate (`.pem`) — configures mTLS |
| Transport Key | Private key for the transport certificate (`.key`) |
| Signing Key ID | The `kid` of the client signing key |
| Signing Key | Private key for signing (`.key`) |

## 4. Postman setup

1. Install Postman (`https://www.postman.com/downloads/`) and sign in.
2. **Import** → select `banking.postman_collection.json` or `insurance.postman_collection.json`.
3. **Configure mTLS** (Settings → Certificates → Add Certificate):
   - **Host** = the LFI domain you're testing against (no protocol prefix). Patterns:
     - Model Bank (Sandbox): `*.altareq1.sandbox.apihub.openfinance.ae`
     - Model Insurer (Sandbox): `*.altareq2.sandbox.apihub.openfinance.ae`
     - LFI Pre-Production: `*.[LFI CODE].preprod.apihub.openfinance.ae`
   - **Port** = blank (defaults to 443)
   - **CRT file** = Transport Certificate (`.pem`); **KEY file** = Transport Key (`.key`)
   - One certificate entry per host pattern if testing multiple LFIs.
4. **Verify setup** by calling the **TPP Registration** endpoint: a **`204`** confirms mTLS and
   credentials are good. A `400` or SSL handshake error usually means the certificate Host
   pattern doesn't match the LFI domain exactly.

## 5. Collection variables

Set these in the collection/environment before running requests:

| Variable | Description |
| --- | --- |
| `clientId` | Application's client ID |
| `redirectUri` | Registered redirect URI |
| `signingKeyId` | `kid` of the client signing key |
| `signingKey` | Contents of the signing private key (`.key`) |
| `discoveryUri` | Discovery endpoint for the target LFI |
| `baseUri` | Base resource server URI for the target LFI |

## 6. Traceability — x-fapi-interaction-id

Every request carries an **`x-fapi-interaction-id`**: a **UUIDv4**, unique per request, echoed
back by the server in the response header of the same name. It enables end-to-end correlation of
a single call across TPP, LFI, and platform logs. The collection pre-scripts auto-generate a
fresh UUID per request; if constructing requests manually, generate a new UUID per call and
never reuse a previous value.

**When raising a Nebras support ticket, always include:**
- the `x-fapi-interaction-id` from the request (and response if available) — **required** to
  locate the transaction in platform logs; and
- the **Consent ID** where the issue relates to a specific consent or resource request (e.g.
  account-data retrieval, payment initiation).

Without the `x-fapi-interaction-id`, support cannot locate the transaction and investigation is
significantly delayed.

## 7. Support

Trust-framework and onboarding issues go through the Nebras **Service Desk Portal**
(`https://servicedesk.nebrasopenfinance.ae`). Confirm the exact portal URL from the current
`postman` repo README, as service-desk links can change.
