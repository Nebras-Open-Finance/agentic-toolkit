# community-standards — documentation & implementer guidance

The developer & implementer **documentation site** (Vite + Vue 3, prerendered). This is the
primary place for **prose explanations, onboarding steps, and how the pieces fit together** — the
guidance layer that sits on top of the specs.

> **Experimental — not the official source of truth.** For any concrete API detail (fields, paths,
> enums) defer to [`api-specs.md`](api-specs.md). This site prototypes content before it moves
> upstream.

Repo root: `https://github.com/Nebras-Open-Finance/community-standards`

## Key technical areas

Pages live under `src/pages/`:

- **TPP Standards** — `src/pages/tech/tpp-standards/`
  - Version-agnostic: trust framework, security (FAPI auth, mTLS, DPoP, PAR, tokens, headers),
    registration, sandbox, production.
  - Per-version (`v2.1/`): getting started + Postman, consent (create/authorise/exercise/revoke,
    lifecycle, consent management interface), banking APIs (data sharing, confirmation of payee,
    service initiation, products & leads, ATMs), webhooks.
- **LFI Integration Guide** — `src/pages/tech/lfi-api-hub/`
  - Version-agnostic: getting started (org/admin sign-up, C3 application, certificates), admin
    portal, connectivity, consent manager, Headless Heimdall reference UI, trust framework,
    production (testing, certification, live-proving).
  - Per-version (`v2.1/`): API Hub (consent manager, Headless Heimdall — APIs the Hub exposes TO the
    LFI), Ozone Connect (APIs the LFI implements — banking, consent events, health check), consent
    journey, consent management interface.
- **API Specifications index** — `src/pages/tech/api-specs/v2.1/` (grouped TPP / API Hub /
  Ozone Connect). Specs themselves are fetched at build time from the `api-specs` repo, not stored
  here.
- **Release Notes & Errata** — `src/pages/tech/release-notes-and-erratas/`
- **Metrics & Monitoring** — `src/pages/metrics.vue` (ecosystem dashboard).

## Permissions & Data Clusters

The *Customer Data → "Permissions and Data Clusters"* page is the authoritative human-readable
mapping of **which permission unlocks which data fields** (e.g. which `ReadParty*` permission
returns the Emirates ID). Consult it when answering "what permission do I need for field X".

## Authoritative wording

`CLAUDE.md` at the repo root is the authoritative statement of architecture, invariants, and
terminology — the core of this skill is distilled from it. Fetch it if you need the exact normative
wording:

```text
https://raw.githubusercontent.com/Nebras-Open-Finance/community-standards/main/CLAUDE.md
```

## Internal links

Internal site links are `vue-router` route paths mirroring the file layout (e.g.
`/tech/tpp-standards/v2.1/banking/data-sharing/api-guide/`). A directory `index.vue` →
trailing-slash route; sibling `foo.vue` → `/foo`.
