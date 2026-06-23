# Consent examples (illustrative — NOT authoritative)

> **Read this first.** These are **illustrative patterns**, not a specification. They are
> **version-bound** and **will drift** as versions and errata change. The **OpenAPI specs in
> `api-specs` are the only source of truth** — see
> [`../sources-of-truth/api-specs.md`](../sources-of-truth/api-specs.md). Before you rely on any
> field or permission code below, **validate it against the spec for the version the target LFI is
> actually live on** (look that version up in
> [`../ecosystem/participant-directory.md`](../ecosystem/participant-directory.md)). If an
> example and the spec disagree, the spec wins. Never quote an example as if it were normative.

These shapes are distilled from **anonymised production AIS consents** (real TPP/aggregator
traffic), with all identifiers, certificates, webhook hosts, IPs, and trade names removed. They
exist to show *how real TPPs tend to shape consents*, not to define what is valid.

## Why examples are subordinate to specs (a concrete warning)

Production consent stores observed in mid-2026 were still predominantly **v1.2**, and those v1.2
consents use permission codes that **do not exist in v2.1**, e.g. `ReadTransactionsCredits`,
`ReadTransactionsDebits`, and `ReadRefundAccount`. A v1.2 example copied verbatim into a v2.1
request would be **invalid**. This is exactly why the example is the servant and the spec is the
master: always resolve permission codes and structure from the live spec for the LFI's version.

## What real AIS consents tend to look like

Patterns seen across production (AIS = `cbuae-account-access-consents`, the large majority of all
consents):

- **Most consents are minimal**: a single `ReadAccountsBasic`, `Purpose: AccountAggregation`,
  `UserType: Retail`. Account aggregation is by far the most common purpose.
- **Aggregators that pull full data** request a **broad bundle** in one consent — accounts +
  balances + transactions + party/identity — rather than a minimal set.
- **`OnBehalfOf`** is commonly present: the TPP is acting on behalf of a merchant/end-client.
- **`AccountType`** (e.g. `["Retail"]`) is sometimes used to scope the consent to a segment.
- **`Subscription.Webhook`** is often included so the LFI/Hub notifies the TPP of consent events.
- The consent object itself carries **no customer PII** (no Emirates ID, no account numbers) — it
  only declares *permissions*. The actual data is returned later by the resource APIs, gated by
  those permissions.

## How the consent is sent

The consent is created by sending `authorization_details` (RFC 9396 Rich Authorization Request) in
a **PAR** call to the **API Hub** authorization server, observed at:

```text
POST https://as1.{lfiCode}.apihub.openfinance.ae/par
```

`authorization_details` is a JSON **array** (`minItems: 1`). For AIS the entry's `type` is
`urn:openfinanceuae:account-access-consent:v{MAJOR.MINOR}` and `consent` holds the permissions and
parameters. Include an `x-fapi-interaction-id` (UUIDv4) on the call. The Hub stores the consent;
the PSU then authenticates **at the LFI** to authorise it. (Strict mediation — never call the LFI
directly. See `SKILL.md`.)

---

## Example 1 — Minimal AIS consent (the common case)

The dominant production shape: read the list of accounts, for aggregation. Permission codes shown
are valid in **v2.1** (`AEBankDataSharingConsentPermissionCodes`).

```json
[
  {
    "type": "urn:openfinanceuae:account-access-consent:v2.1",
    "consent": {
      "ConsentId": "11111111-1111-4111-8111-111111111111",
      "Permissions": ["ReadAccountsBasic"],
      "ExpirationDateTime": "2027-01-01T00:00:00+04:00",
      "OpenFinanceBilling": { "UserType": "Retail", "Purpose": "AccountAggregation" }
    }
  }
]
```

## Example 2 — Comprehensive aggregation consent (balances + transactions + identity)

Modelled on a real aggregator's "pull everything" consent, **re-expressed with v2.1 permission
codes** (the original was v1.2 and included the now-removed `ReadTransactionsCredits` /
`ReadTransactionsDebits` codes — dropped here; confirm the exact set against the v2.1 AIS spec).
Includes the `OnBehalfOf`, `AccountType`, and `Subscription.Webhook` elements real TPPs use.

```json
[
  {
    "type": "urn:openfinanceuae:account-access-consent:v2.1",
    "consent": {
      "ConsentId": "22222222-2222-4222-8222-222222222222",
      "Permissions": [
        "ReadAccountsBasic",
        "ReadAccountsDetail",
        "ReadBalances",
        "ReadTransactionsBasic",
        "ReadTransactionsDetail",
        "ReadParty",
        "ReadPartyUser",
        "ReadPartyUserIdentity"
      ],
      "ExpirationDateTime": "2027-01-06T00:00:00+04:00",
      "AccountType": ["Retail"],
      "OnBehalfOf": {
        "TradingName": "Example Aggregator",
        "LegalName": "Example Aggregator Ltd",
        "IdentifierType": "Other",
        "Identifier": ""
      },
      "OpenFinanceBilling": { "UserType": "Retail", "Purpose": "AccountAggregation" }
    },
    "subscription": {
      "Webhook": { "Url": "https://webhook.example.com/events", "IsActive": true }
    }
  }
]
```

## Example 3 — Focused: balance + Emirates ID

The minimal set to read a balance and the customer's Emirates ID (see the reasoning in the main
flow: `ReadBalances` for the balance, `ReadAccountsBasic` to enumerate accounts, and
`ReadPartyUserIdentity` for the Emirates ID identity claim). Confirm the Emirates-ID → permission
mapping against the *Customer Data → Permissions and Data Clusters* page before certifying.

```json
[
  {
    "type": "urn:openfinanceuae:account-access-consent:v2.1",
    "consent": {
      "ConsentId": "33333333-3333-4333-8333-333333333333",
      "Permissions": ["ReadAccountsBasic", "ReadBalances", "ReadPartyUserIdentity"],
      "ExpirationDateTime": "2026-12-23T00:00:00+04:00",
      "OpenFinanceBilling": { "UserType": "Retail", "Purpose": "Verification" }
    }
  }
]
```

`OpenFinanceBilling.Purpose` enum (v2.1): `AccountAggregation`, `RiskAssessment`, `TaxFiling`,
`Onboarding`, `Verification`, `QuoteComparison`, `BudgetingAnalysis`, `FinancialAdvice`,
`AuditReconciliation`. `UserType`: `Retail` | `SME` | `Corporate`. Both are required within
`OpenFinanceBilling`; the `consent` object also requires `ConsentId`, `Permissions`, and
`ExpirationDateTime`. **Re-verify all of this against the live spec** — these defaults age.
