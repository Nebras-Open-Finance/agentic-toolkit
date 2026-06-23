# UAE Open Finance Agentic Toolkit

Reusable [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview), prompts, and context packs for building AI agents that work with the UAE Open Finance ecosystem (**AlTareq**).

---

> ## ⚠️ Repository Disclaimer and Usage Notice
>
> This repository has been developed by **Nebras Open Finance LLC** (“Nebras”) to support participants within the Open Finance ecosystem by providing access to tools, materials, and reference resources. The content made available, including any tools, skills, or supporting components, is provided for informational and facilitative purposes only to promote ecosystem development, collaboration, and innovation. Users should note that these tools may be used in conjunction with automated systems and Artificial Intelligence (AI) agents, and any outputs, responses, or results generated are indicative in nature and are not reviewed, validated, or formally approved by Nebras. Nebras does not guarantee the accuracy, completeness, or reliability of such outputs and shall not be held responsible for any decisions, actions, or outcomes arising from reliance on them; accordingly, all outputs should be independently reviewed and verified before use.

---

## Skills

Each folder under [skills/](skills/) is a self-contained Agent Skill — a SKILL.md plus any supporting references/.

| Skill | What it does |
| --- | --- |
| [uae-open-finance](skills/uae-open-finance/) | Authoritative knowledge of the UAE Open Finance architecture, actors, invariants, consent lifecycle, security model, and source-of-truth repositories — plus the live production participant directory (which LFIs/banks and API services are live) — so an agent answers precisely without drifting into generic UK/EU open-banking assumptions. |

## Using a skill

Skills are consumed by skill-aware agents such as [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) and the [Claude Agent SDK](https://docs.claude.com/en/api/agent-sdk/overview). To try one locally with Claude Code, copy the skill folder into your .claude/skills/ directory:

```bash
cp -r skills/uae-open-finance ~/.claude/skills/
```

The agent loads the skill's description and invokes it automatically when a task matches.

Inside a skill, `SKILL.md` is the always-loaded core — architecture, invariants, terminology, and pointers to the source of truth — kept deliberately compact. Everything else lives under `references/`, loaded on demand and organised by authority:

- **`references/sources-of-truth/`** — the canonical material that outranks everything else: the OpenAPI specs (`api-specs`) and the documentation/guidance site (`community-standards`).
- **`references/ecosystem/`** — operational reality: which LFIs and services are live in production, FAPI/mTLS security and environment URLs, and Postman as a testing tool.
- **`references/consents/`** — illustrative, version-bound examples; lowest authority, always re-validated against the specs.

## License

This repository is published under the [MIT License](LICENSE) and is freely available for the UAE Open Finance ecosystem and the wider community to read, reference, and build against.

## Contributing

Issues and pull requests are welcome from LFIs, TPPs, vendors, and the wider community. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidance on reporting issues, proposing new endpoints, and submitting corrections.
