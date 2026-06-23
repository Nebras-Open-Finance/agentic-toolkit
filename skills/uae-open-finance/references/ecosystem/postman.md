# postman — test collections (a testing tool)

A **testing tool**, not a source of truth: Postman collections to exercise TPP and LFI
implementations against the trust framework. The collections are derived from the specs — for any
concrete API detail defer to [`../sources-of-truth/api-specs.md`](../sources-of-truth/api-specs.md).

Repo root: `https://github.com/Nebras-Open-Finance/postman`

Published surface (import either into Postman):

- `banking.postman_collection.json`
- `insurance.postman_collection.json`

```text
https://raw.githubusercontent.com/Nebras-Open-Finance/postman/main/banking.postman_collection.json
```

`supporting/` (not needed by consumers): Newman flow tests (`tests/banking`, `tests/insurance`,
`tests/helpers`), `certs.example/config.example.js`, gitignored `certs/`, and gitignored reference
specs under `open-api-standards/`.

Setup, environment URLs, certificate/key items, collection variables, and the
`x-fapi-interaction-id` rule are detailed in
[`security-and-environments.md`](security-and-environments.md).
