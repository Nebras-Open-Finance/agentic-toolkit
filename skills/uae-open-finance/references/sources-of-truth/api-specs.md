# api-specs — the canonical OpenAPI (source of truth)

**This is the single source of truth for the UAE Open Finance ecosystem.** The OpenAPI YAML in the
`api-specs` repo wins over everything — documentation, Postman, the examples in this skill, and any
snapshot. When a question needs a precise field, path, status code, enum, or schema, resolve it
here. Never invent spec detail; if unsure, fetch and read the YAML.

Repo root: `https://github.com/Nebras-Open-Finance/api-specs`

## Layout

`dist/` is the published surface:

```text
dist/
├── standards/        # APIs the API Hub exposes TO TPPs (TPP-facing)
│   ├── v2.1/                     # base version — YAML files directly inside
│   └── v2.1-errataN/             # targeted corrections; supersede base file-by-file
├── api-hub/          # APIs the API Hub exposes TO LFIs (consent manager, Headless Heimdall)
│   └── v2.1.x/                   # corrected in place; third segment uplifts (v2.1.4 → v2.1.5)
└── ozone-connect/    # APIs LFIs MUST implement for the Hub to call
    └── v2.1.x/                   # corrected in place; no errata folders
```

**Naming convention:** spec files are named `uae-<domain>-openapi.yaml`. Examples observed in
`dist/standards/v2.1/`:

- `uae-account-information-openapi.yaml` — Data Sharing / Account Information (AIS)
- `uae-atm-openapi.yaml` — ATM locator

The full set spans these functional domains (filenames follow the same pattern; **list the tree to
confirm exact names for a given version** — they change across versions/errata):

- Data sharing / account information (AIS)
- Service initiation / payments (PIS)
- Confirmation of payee (CoP)
- Products & leads
- ATMs
- Consent
- Token
- Registration
- Trust framework
- Webhooks

Governance folders (not part of the published API surface, useful for "why did this change"
questions):

- `supporting/breaking-changes/standards/vX.Y-errataN/<spec-basename>/breaking-changes.yaml` —
  knowingly-accepted breaking changes within an errata (oasdiff rule, endpoints, sign-off,
  rationale).
- `supporting/future-updates/{standards,ozone-connect}/vN.0/<spec-basename>/future-updates.yaml` —
  design changes deferred to the next major. Forward-looking backlog, not enforced.

**Branches:** `main` is published/authoritative. Other branches are drafts of future content (e.g.
a forthcoming `v2.2`) and are not authoritative until Nebras announces ecosystem review.

**Viewing a spec nicely:** paste the raw YAML URL into the Redocly viewer
(`https://redocly.github.io/redoc/`).

## Fetching

**Raw file contents:**

```text
https://raw.githubusercontent.com/Nebras-Open-Finance/api-specs/main/<path>
```

Example:

```text
https://raw.githubusercontent.com/Nebras-Open-Finance/api-specs/main/dist/standards/v2.1/uae-account-information-openapi.yaml
```

**Listing exactly what files exist** (filenames, errata folders, and versions DO change — always
confirm rather than guessing a filename):

```text
https://api.github.com/repos/Nebras-Open-Finance/api-specs/git/trees/main?recursive=1
```

The response is JSON with a `tree` array of `{ path, type }`; filter `type == "blob"` and the
`dist/standards/<version>/` prefix to enumerate the specs for a version. (The same raw-URL and
tree-listing mechanics work for the other repos — swap the repo name.)

If a fetch fails because network access is disabled, say so explicitly, answer from the skill
snapshot (flagged as possibly stale), and give the user the repo path so they can confirm upstream.

## Errata resolution

For `standards/` (TPP-facing) specs, resolve the effective file before quoting any field:

1. Determine the version line the user cares about (default `v2.1`).
2. List the tree and collect every `dist/standards/v2.1*` folder: the base `v2.1/` plus any
   `v2.1-errata1/`, `v2.1-errata2/`, …
3. For the spec file in question, the **highest-numbered errata that contains that file wins**; if
   no errata contains it, fall back to the base `v2.1/` file. Resolution is **per file** — an errata
   folder may correct only some specs.

For `api-hub/` and `ozone-connect/`, there are no errata folders: take the file in the
`vMAJOR.MINOR.x/` folder directly (the `info.version` third segment and the `info.description`
changelog tell you what changed and when).

## Related

- Prose explanations and onboarding guidance: [`community-standards.md`](community-standards.md)
  (derived from these specs — defer to the YAML for any concrete API detail).
- Which LFIs/versions are live in production:
  [`../ecosystem/participant-directory.md`](../ecosystem/participant-directory.md).
- Testing tool (Postman collections): [`../ecosystem/postman.md`](../ecosystem/postman.md).
