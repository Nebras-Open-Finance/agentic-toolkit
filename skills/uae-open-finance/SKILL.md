---
name: uae-open-finance
description: >-
  Authoritative knowledge for the UAE Open Finance ecosystem (AlTareq), operated by Nebras on
  the Ozone-powered API Hub. Use for ANY UAE Open Finance question: TPP (Third-Party Provider)
  integration, LFI (Licensed Financial Institution) implementation via Ozone Connect, the API
  Hub, consent creation/authorisation/revocation, FAPI/OIDC security (mTLS, DPoP, PAR, tokens,
  request signing), the trust framework, registration, sandbox vs production, the OpenAPI specs
  (data sharing/AIS, payments/service initiation, confirmation of payee, products & leads, ATMs,
  webhooks), Postman collections, versioning and errata, or the request/consent lifecycle. Also
  use for the live production participant directory — which LFIs/banks are live, which API services
  and versions each exposes, account-type segments (retail/corporate/SME), and supported payment
  types. Trigger whenever the user mentions "Open Finance", "Nebras", "AlTareq", "API Hub", "Ozone
  Connect", "TPP", "LFI", consent flows in a UAE banking context, asks "what/which services or
  banks are live / in production / available to connect to", or asks how to build/test/certify
  against these APIs — even if they don't name the skill. Prefer this over generic open-banking
  knowledge, because the UAE model differs from UK/EU in important ways.
---

# UAE Open Finance (AlTareq)

This skill encodes the architecture, invariants, terminology, and source-of-truth locations
for the UAE Open Finance ecosystem so you answer precisely and never drift into generic
open-banking assumptions. The UAE model is **centralised**: it differs from UK Open Banking
and EU PSD2 in ways that matter (see invariants below).

## Snapshot vs live data

This skill carries a **knowledge snapshot** (last verified against the upstream repos in
**June 2026**, current published version **v2.1**). The snapshot is correct for architecture,
roles, terminology, flows, environment URLs, and security model — these are stable.

**Exact endpoint paths, request/response fields, and schemas live in the OpenAPI specs and
change via errata and version bumps.** When a question needs a precise field, status code,
path, or enum value — or when the user is on a version other than v2.1 — **fetch the live
spec** (see "Fetching live source" below) rather than relying on memory. State plainly when
you are answering from the snapshot vs from a freshly fetched spec.

## Sources of truth (read these first)

Two canonical sources, both under the GitHub org `Nebras-Open-Finance`, in priority order. These
outrank everything else in this skill — when anything conflicts, they win.

1. **`api-specs` — THE source of truth.** The OpenAPI YAML wins over everything: documentation,
   Postman, the examples in this skill, and any snapshot. Resolve every precise field, path, status
   code, enum, or schema here. Details — layout, file-naming, errata resolution, and how to
   fetch/list specs — in **`references/sources-of-truth/api-specs.md`**.
2. **`community-standards` — documentation & guidance.** Prose explanations, onboarding, the
   consent/security narrative, and the *Permissions & Data Clusters* mapping. *Experimental — defer
   to `api-specs` for any concrete API detail.* Page map in
   **`references/sources-of-truth/community-standards.md`**.

Everything below these is **secondary** and must defer to them.

### Reference library (by priority)

- **`references/sources-of-truth/`** — canonical. `api-specs.md` (the OpenAPI source of truth),
  `community-standards.md` (documentation/guidance).
- **`references/ecosystem/`** — operational reality of the live ecosystem. `participant-directory.md`
  (which LFIs/services are live in production), `security-and-environments.md` (FAPI/mTLS, env URLs,
  certificates), `postman.md` (a **testing tool**, not a source of truth).
- **`references/consents/`** — `examples.md`: *illustrative, version-bound* consent shapes. Lowest
  authority; always re-validate against the spec.

## Live participant directory (what's live in production)

For **"what is live / in production"** questions — which LFIs/banks a TPP can connect to, which API
services (AIS, payments, CoP, products, ATMs) and **versions** each exposes, which **account-type
segment** (retail/corporate/SME) a server serves, and which **payment types** it supports — use the
**public production participant directory**:

```http
GET https://data.directory.openfinance.ae/participants
```

This is the **authoritative, live source of production availability** (no auth required). The
OpenAPI specs define what an API *can* do; this directory tells you who has it **switched on right
now**. Always **fetch it live** and say you did (with the date) rather than quoting the snapshot.

`references/ecosystem/participant-directory.md` documents the response schema (organisation →
`AuthorisationServers[]` → `ApiResources[]`), the `ApiFamilyType` → service mapping, the
`Flags.AccountType` segment, the `payment` `ApiMetadata` payment-type capabilities, how to filter
for "live" (`Status == "Active"` at all three levels), and carries a dated snapshot fallback for
when the network is unavailable. Read it for any availability question.

## System actors (memorize these)

- **PSU** — Payment Service User; the end customer who owns the data/accounts and grants consent.
- **TPP (Third-Party Provider)** — regulated party that consumes Open Finance APIs to build
  products. Consumes APIs **only via the API Hub**, never directly from a bank.
- **LFI (Licensed Financial Institution)** — bank, insurer, exchange house, e-wallet, or finance
  house that holds the data and executes actions. Implements **Ozone Connect** endpoints.
- **API Hub** — the central Nebras platform (operated by Nebras, vendor technology by Ozone API).
  It is simultaneously the **OIDC Authorization Server**, the TPP-facing **Resource Server**, the
  **Open Finance gateway**, and the **consent store / source of truth**. It proxies every request.
- **Nebras** — operator of the ecosystem (a CBUAE spin-off entity). **AlTareq** is the brand/trust
  framework name. **CBUAE** (Central Bank of the UAE) is the regulator.

## Architectural invariants (NEVER violate these in any answer)

These are non-negotiable. If a user proposes an architecture that breaks one, correct them.

1. **Strict mediation** — TPPs NEVER call LFIs directly. ALL traffic flows
   `TPP → API Hub → LFI → API Hub → TPP`.
2. **Centralised consent** — consents are created, stored, and managed ONLY in the API Hub, which
   is the single source of truth. LFIs MUST NOT maintain independent consent state.
3. **Token issuance** — ONLY the API Hub issues access tokens. LFIs NEVER issue tokens.
4. **Authentication vs authorization** — the PSU authenticates **at the LFI**; the **API Hub** is
   the authorization server. Never conflate the two.
5. **Trust model** — LFIs trust the API Hub for token and consent validation and do NOT
   re-validate consent independently.
6. **OpenAPI is the source of truth** — never invent fields, endpoints, schemas, or enums. If
   unsure, fetch the spec; if still unsure, say so. Infer from spec structure, never from
   UK/EU analogues.

The guiding split: **API Hub = control plane; LFI = execution layer.**

## Terminology rule: "Resource Server" vs "Ozone Connect"

Two things can loosely be called a "resource server". Keep them distinct:

- **API Hub resource server** (host pattern `rs1.{lfiCode}.{env}.apihub.openfinance.ae`) — the
  Hub's **TPP-facing** gateway surface. Use "resource server" ONLY here: the `rs1.*` host, the
  OAuth2 Resource Server role of the Hub, or defined spec fields like `ResourceServerUrl` from
  `/discovery`. Prefer the phrase "API Hub resource server" for clarity.
- **Ozone Connect** — the **LFI's own backend** that implements the endpoints the Hub calls. Use
  this term whenever describing what the LFI operates/implements. Do NOT call the LFI backend a
  "resource server". For a specific endpoint, name it (e.g. "your Ozone Connect `POST /payments`
  endpoint"); for several at once, say "your Ozone Connect endpoints".

## Canonical consent lifecycle

1. TPP creates the consent via **PAR** (Pushed Authorization Request).
2. Consent is stored in the **API Hub**.
3. PSU authenticates **at the LFI**.
4. Consent is **authorised**.
5. TPP uses the access token to call APIs.
6. API Hub **validates consent on every request**.
7. Consent may be revoked via the TPP **or** the LFI; revocation MUST be synchronised to the API
   Hub immediately (the Hub remains the source of truth).

For the exact request structure, permission codes, and `authorization_details`, **the AIS /
payments / authorization-endpoints specs in `api-specs` are the source of truth** — resolve them
per the LFI's live version (see `references/ecosystem/participant-directory.md`).
`references/consents/examples.md` holds a few *illustrative, version-bound* consent shapes drawn
from real production traffic; treat them as secondary and always re-validate against the spec.

## Security & standards model

- Aligned with **OIDC** and **FAPI** (Financial-grade API), adapted from UK Open Banking for the
  UAE — including UAE-specific identity (e.g. Emirates ID) and Islamic-finance product support.
- Expect **FAPI-aligned auth**: **mTLS**, **DPoP**, **PAR**, signed requests, JWT-based tokens,
  and required request headers.
- **`x-fapi-interaction-id`** — a per-request **UUIDv4**, echoed by the server, used for
  end-to-end traceability across TPP, LFI, and platform logs. When raising a Nebras support
  ticket, the user should always include this value (and the **Consent ID** where relevant);
  without it, investigation is significantly delayed.

Deeper detail (header tables, environment URL patterns, Postman/mTLS setup, certificate and key
items) is in `references/ecosystem/security-and-environments.md`. Read it for any auth, certificate,
environment-URL, or Postman-setup question.

## Versioning & errata

- Specs use `vMAJOR.MINOR`; the same logical release spans all three categories. Current
  published line is **v2.1**.
- `standards/` (TPP-facing) is corrected via **errata releases** (e.g. `v2.1-errata2`) WITHOUT
  bumping the version. **Where an errata folder exists, its files supersede the base version
  file-by-file** (highest matching errata wins per file).
- `api-hub/` and `ozone-connect/` are corrected **in place**: the third version segment is
  uplifted (e.g. `v2.1.4 → v2.1.5`) with a changelog bullet in `info.description`. No errata
  folders for these two.
- `main` is the published, authoritative branch. Other branches hold drafts of future versions
  (e.g. a forthcoming `v2.2`) and are NOT authoritative until announced.

## Fetching live source

When you need exact, current detail (a field, a status code, an endpoint path, an enum, an
errata, or a non-v2.1 version), fetch from GitHub. Use the raw host for file contents:

```
https://raw.githubusercontent.com/Nebras-Open-Finance/<repo>/main/<path>
```

To discover the exact files present in a version/category (filenames and errata folders DO
change), list the tree via the GitHub API:

```
https://api.github.com/repos/Nebras-Open-Finance/api-specs/git/trees/main?recursive=1
```

`references/sources-of-truth/api-specs.md` gives the directory layout, the spec-file naming
convention, errata resolution, and worked URL examples. Always resolve errata (highest errata wins
per file) before quoting a `standards/` field. If a fetch fails because the network is disabled, say so and answer from the
snapshot, clearly flagged as possibly stale, and point the user to the repo path to confirm.

## Answering style

- Use precise, consistent terminology: "API Hub", "LFI", "TPP", "Ozone Connect", "PSU".
- Keep TPP and LFI responsibilities clearly separated; respect the control-plane/execution-layer
  split.
- For normative requirements use MUST / SHOULD / MAY deliberately.
- For "how do I implement X" questions, give concrete, step-wise guidance grounded in the actual
  flow; reference the specific spec or doc page the user should consult.
- Don't import UK/EU Open Banking specifics (CMA9, app-to-app redirect quirks, PSD2 RTS details)
  as if they apply here — the UAE model is centralised and differs. Note the difference if the
  user assumes otherwise.
- Distinguish snapshot answers from freshly fetched ones, and never invent spec details.

## Common pitfalls to correct

- "The TPP calls the bank's API directly" → No: strictly mediated through the API Hub.
- "The bank issues the token" / "the bank stores the consent" → No: the API Hub does both.
- "The customer logs in at the TPP / at the Hub" → No: the PSU authenticates at the LFI.
- "The LFI's resource server" → Use "Ozone Connect" (the LFI backend); "resource server" is the
  Hub's TPP-facing `rs1.*` surface only.
- Treating UAE exactly like UK Open Banking → centralised hub model; correct the assumption.
