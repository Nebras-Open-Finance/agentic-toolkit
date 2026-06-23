# Participant directory — which LFIs & services are live (production)

The **production participant directory** is the authoritative, public list of organisations that
are **live in production** on the UAE Open Finance ecosystem, the authorisation servers each one
runs, and the exact API families/versions each server exposes. Read and use this whenever a user
asks **"what is live?"** — e.g. *"I'm a TPP, which banks can I connect to?"*, *"which LFIs support
payments?"*, *"is confirmation of payee live anywhere?"*, *"what API version is bank X on?"*.

This is the **live source of truth for production availability** — always prefer a fresh fetch
over the snapshot at the bottom of this file.

## Endpoint

```http
GET https://data.directory.openfinance.ae/participants
```

- **Public** — no authentication, no mTLS, no certificate. A plain GET returns JSON.
- Returns a **JSON array of organisations** currently in the production trust framework.
- Production only. (There is a separate sandbox/pre-production trust framework; this directory
  host serves **production** participants. Do not present this list as covering sandbox.)

Fetch it live for any availability question. It changes as LFIs onboard, add servers, or uplift
API versions, so a cached answer goes stale.

## How the data is shaped

Three nested levels matter. Walk them top-down:

```text
organisation                         # a participant (e.g. "Emirates NBD")
└── AuthorisationServers[]           # one live "server" per brand/segment (e.g. retail, corporate)
    └── ApiResources[]               # one entry per API family the server exposes
        └── ApiDiscoveryEndpoints[]  # the concrete endpoint URLs for that family
```

### Organisation (top-level array element)

| Field | Meaning |
| --- | --- |
| `OrganisationName` | Display name (e.g. `ADCB`, `Emirates NBD`). |
| `OrganisationId` | UUID; also used in logo URLs. |
| `Status` | `Active` when the org is live. Filter on `Active`. |
| `Size` | Participant type. `LFI` = Licensed Financial Institution (data/service provider). |
| `LegalEntityName`, `CountryOfRegistration` | Legal identity; country is `AE`. |

> Ignore `OrgDomainClaims` / `OrgDomainRoleClaims` (the `LFI`/`BDSP`/`BSIP`/`ISP` role codes) for
> availability questions — they are trust-framework role bookkeeping, not the service list.

### AuthorisationServer (`AuthorisationServers[]`)

**Each authorisation server is a live LFI service surface** — its own issuer, its own discovery
document, its own API families, and its own supported **account type**. An organisation can run
**several** servers, typically split by customer segment (e.g. a Retail server and a Corporate/SME
server). Treat the *server*, not just the org, as the unit a TPP connects to.

| Field | Meaning |
| --- | --- |
| `CustomerFriendlyName` | Server label (e.g. `HSBC-Server-Retail`, `FAB-BusinessBanking`). |
| `CustomerFriendlyDescription` | Free-text description of what it offers. |
| `Issuer` | The per-LFI OIDC issuer, e.g. `https://auth1.adcbrt.apihub.openfinance.ae`. |
| `OpenIDDiscoveryDocument` | `…/.well-known/openid-configuration` for that issuer. |
| `Status` | `Active` when the server is live. |
| `Flags.AccountType` | **Authoritative customer segment** the server serves — an array, e.g. `["Retail"]`, `["Corporate"]`, `["SME"]`, or `["SME","Corporate"]`. Use this, not the server name, to answer "is there a retail/corporate/SME server for bank X?". |
| `ApiResources[]` | The API families this server exposes (see below). |

The host segment (e.g. `adcbrt`, `hsbcrt`, `fabbusiness`) is the LFI/server code. Production hosts
follow `auth1.{code}.apihub.openfinance.ae` (OIDC) and `rs1.{code}.apihub.openfinance.ae` (API Hub
resource server) — **no environment segment** in production, unlike sandbox (`…sandbox.apihub…`).

### ApiResource (`ApiResources[]`) — the actual "services"

Each entry is **one API family** the server has live.

| Field | Meaning |
| --- | --- |
| `ApiFamilyType` | Which family (see mapping below). |
| `ApiVersion` | Spec version live on this server (e.g. `1.2`, `2.0`, `2.1`). Varies per LFI. |
| `Status` | `Active` when that family is live. Filter on `Active`. |
| `CertificationStatus` | e.g. `Self-Certified`. |
| `FamilyComplete` | Whether every endpoint in the family is published. `false` = partial. |
| `ApiDiscoveryEndpoints[]` | Concrete `ApiEndpoint` URLs (the `rs1.*` paths a TPP would call). |
| `ApiMetadata` | Family-specific capability flags — for `payment`, exactly which **payment types** the server supports; for `account-information`, which **account subtypes**. See below. |

### `ApiFamilyType` → what it is

| `ApiFamilyType` | Service / common name | Spec (in `api-specs`) |
| --- | --- | --- |
| `account-information` | Account Information / Data Sharing (AIS) | `uae-account-information-openapi.yaml` |
| `payment` | Service Initiation / Payments (PIS) | `uae-service-initiation-openapi.yaml` |
| `confirmation` | Confirmation of Payee (CoP) | `uae-confirmation-of-payee-openapi.yaml` |
| `product` | Products & Leads | `uae-products-openapi.yaml` |
| `atm` | ATM locator | `uae-atm-openapi.yaml` |

(Confirm exact spec filenames by listing the `api-specs` tree — see
[`../sources-of-truth/api-specs.md`](../sources-of-truth/api-specs.md).)

### `ApiMetadata` — capabilities within a family

The `ApiMetadata` object on an `ApiResource` declares the **fine-grained capabilities** the server
supports — not just that a family is live, but *what within it*. Use it to answer questions like
"does bank X support variable recurring payments?" or "which account subtypes can I read?".

**Payment family (`payment`)** — each key is a payment type; `Supported: true` (or a nested
`*Supported: true` flag) means the server offers it:

| Payment-type key | Meaning |
| --- | --- |
| `SingleInstantPayment` | One-off immediate payment. |
| `FixedOnDemand` / `VariableOnDemand` | On-demand payments with a fixed vs variable amount. `VariableOnDemand` carries `Open/Single/MultipleBeneficiariesSupported` sub-flags. |
| `FixedDefinedSchedule` / `VariableDefinedSchedule` | A defined list of future-dated payments, fixed vs variable amount. |
| `FixedPeriodicSchedule` / `VariablePeriodicSchedule` | Recurring/standing-order style payments, fixed vs variable amount. |
| `DelegatedAuthentication` | Delegated authentication, with `Open/Single/MultipleBeneficiariesSupported` sub-flags. |
| `DeprecationDate` / `RetirementDate` | Lifecycle dates (often empty). |

**Account-information family (`account-information`)** — `ApiMetadata.AccountSubType` lists the
readable account subtypes, e.g. `["CurrentAccount", "Savings"]`.

> **Metadata is not always populated.** Some servers (in the snapshot, several **v2.1** payment
> servers) expose the `payment` family with an **empty** `ApiMetadata` — the family is live, but
> the supported payment types are not declared in the directory. When that happens, say the family
> is live but the specific payment types aren't published here, and point the user at the LFI's
> discovery document / the `service-initiation` spec rather than inferring the set.

## Determining what is "live"

Treat a service as live only when **all three** statuses are `Active`:

1. organisation `Status == "Active"`, **and**
2. authorisation server `Status == "Active"`, **and**
3. the relevant `ApiResource.Status == "Active"`.

Note the **version per server**, not per org — two servers of the same bank (or two different
banks) can be on different versions. Also note `FamilyComplete: false` (a family that is live but
not fully published) and call it out when relevant.

## Answering common questions (recipe)

1. **Fetch** `GET https://data.directory.openfinance.ae/participants`.
2. For "which banks / what's live", iterate orgs → active servers → active `ApiResources`; report
   per server: org name, server name, `Flags.AccountType` (segment), the family list with versions.
3. For "who supports `<family>`" (e.g. payments), filter servers whose `ApiResources` contains that
   `ApiFamilyType` with `Status == "Active"`. For payment-type specifics (e.g. variable recurring),
   read the `payment` resource's `ApiMetadata`.
4. For "what version is `<bank>` on", read `ApiVersion` on that org's server(s) — mention each
   server separately if they differ.
5. For "is there a retail/corporate/SME option", filter on `Flags.AccountType`.
6. Always state the data is **production** and that you fetched it live (with the date). If the
   fetch fails (network disabled), fall back to the dated snapshot below and flag it as possibly
   stale.

**Keep the architecture straight when advising a TPP:** the directory tells you *which LFIs are
live and what they expose*, but a TPP still integrates **via the API Hub** (strict mediation) using
each LFI's discovery document — it never calls the LFI's `rs1.*`/Ozone Connect backend directly
outside the Hub. See the main [`SKILL.md`](../../SKILL.md) invariants.

## Snapshot fallback — production participants (verified June 2026)

Use only if a live fetch is unavailable; **flag it as possibly stale** and point the user at the
endpoint. As of **June 2026** the directory listed **9 LFIs / 13 authorisation servers**, all
`Active`, all `Self-Certified`. No TPP-only entries appeared. Per server:

| Organisation | Authorisation server | Account type | Live API families (version) | Issuer host |
| --- | --- | --- | --- | --- |
| ADCB | ADCB- LFI | Retail | AIS v2.0, CoP v2.0, PIS v2.0, Products v2.0 | `auth1.adcbrt.apihub.openfinance.ae` |
| ADIB | ADIB | Retail | AIS v1.2, CoP v1.2, PIS v1.2 | `auth1.adibrt.apihub.openfinance.ae` |
| CBD | Commercial Bank of Dubai Retail | Retail | AIS v2.1, CoP v2.1, PIS v2.1, Products v2.1 | `auth1.cbdrt.apihub.openfinance.ae` |
| CBD | Commercial Bank of Dubai Corporate | SME, Corporate | AIS v2.1, CoP v2.1, PIS v2.1, Products v2.1 | `auth1.cbdcorp.apihub.openfinance.ae` |
| DIB | DIB Retail | Retail | AIS v1.2, CoP v1.2, PIS v1.2, Products v1.2 | `auth1.dibrt.apihub.openfinance.ae` |
| Emirates NBD | Emirates NBD PJSC | Retail | AIS v2.1, CoP v2.1, PIS v2.1, Products v2.1 | `auth1.enbdx.apihub.openfinance.ae` |
| Emirates NBD | LIVX | Retail | AIS v2.1, CoP v2.1, PIS v2.1, Products v2.1 | `auth1.livx.apihub.openfinance.ae` |
| FAB | FAB-RetailBanking | Retail | AIS v2.0, CoP v2.0, PIS v2.0, Products v2.0 | `auth1.fabretail.apihub.openfinance.ae` |
| FAB | FAB-BusinessBanking | SME | AIS v2.0 | `auth1.fabbusiness.apihub.openfinance.ae` |
| HSBC | HSBC-Server-Retail | Retail | AIS v2.1, ATM v2.1, CoP v2.1, PIS v2.1, Products v2.1 | `auth1.hsbcrt.apihub.openfinance.ae` |
| HSBC | HSBC-Server-Corporate | Corporate | AIS v2.0, PIS v2.0 | `auth1.hsbcws.apihub.openfinance.ae` |
| Mashreq | Retail Mashreq | Retail | AIS v2.1, CoP v2.1, PIS v2.1, Products v2.1 | `auth1.mashrt.apihub.openfinance.ae` |
| WIO Bank | RETAIL | Retail | AIS v2.0, CoP v2.0, PIS v2.0, Products v2.0 | `auth1.wioretail.apihub.openfinance.ae` |

Snapshot notes (June 2026):

- Versions in production span **v1.2, v2.0, and v2.1** simultaneously — there is no single live
  version; always report per server.
- **Account type** comes from `Flags.AccountType`. 11 servers are **Retail**; the corporate/SME
  segment is **CBD Corporate** (`SME, Corporate`), **HSBC-Server-Corporate** (`Corporate`), and
  **FAB-BusinessBanking** (`SME`).
- **HSBC Retail** is the only server exposing the **ATM** family.
- Corporate/business servers are narrower: **HSBC-Server-Corporate** = AIS + PIS only;
  **FAB-BusinessBanking** = AIS only.
- All five families (AIS, PIS, CoP, Products, ATM) appear at least once; **AIS is the only family
  every server exposes**.
- **Payment-type metadata** is populated on the v1.2/v2.0 servers and ENBD's v2.1 server (full set:
  single instant, fixed/variable on-demand, defined- and periodic-schedule, delegated auth). The
  other v2.1 payment servers (CBD ×2, LIVX, HSBC Retail, Mashreq) had **empty** `ApiMetadata` —
  payment family live, supported types not declared in the directory.
