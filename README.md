# Nebius AI Builder Hackathon — Project Workspace

A zero-cost-first workspace for developing a project for the Nebius AI Builder Hackathon.

> **Project concept: pending.** This repository is intentionally a neutral starter foundation. The product name, use case, architecture, model choice, and integrations will be finalized after the project concept is selected.

## Current status

- [x] Public GitHub repository created
- [x] Starter documentation and project structure
- [ ] Nebius Builder Program application approved
- [ ] Confirm actual Nebius and partner credit balances
- [ ] Select and document the project concept
- [ ] Confirm the minimum viable architecture
- [ ] Implement and test the application
- [ ] Deploy a persistent try-out URL
- [ ] Record a public demo video (maximum 3 minutes)
- [ ] Complete hackathon submission

## Constraints and principles

- Development environment: iPad browser + GitHub Codespaces.
- Budget: **$0 out-of-pocket**.
- Do not launch paid compute, enable pay-as-you-go services, or add a payment method.
- Do not consume model or partner credits until the project concept and test plan are agreed.
- Keep secrets out of Git; use environment variables and a local, ignored `.env` file.
- Use Nebius Token Factory or Nebius AI Cloud meaningfully to satisfy the hackathon's mandatory Nebius-product requirement.
- Partner technologies (NVIDIA, Tavily, Composio) are optional; include them only when they materially support the selected project and their access/cost conditions are verified.

## Repository layout

```text
.
├── docs/
│   ├── BUILD_PLAN.md
│   └── ARCHITECTURE.md
├── src/
│   └── README.md
├── tests/
│   └── README.md
├── .env.example
├── .gitignore
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

The source and test directories are placeholders until the project concept and implementation language are chosen.

## Setup

1. Open this repository in GitHub Codespaces.
2. Review `docs/BUILD_PLAN.md` and `docs/ARCHITECTURE.md`.
3. Wait for the Builder Program decision and verify actual credit balances.
4. Once the concept is selected, add the appropriate runtime, dependencies, and setup instructions here.
5. Copy `.env.example` to `.env` only when the required credentials are available. Never commit `.env`.

No paid infrastructure is required to prepare this repository.

## Hackathon submission readiness

The final submission will need a working project, public source repository, OSI-approved license, setup/run instructions, a try-out URL, and a public demo video of no more than three minutes. The final README will be updated to describe the actual implementation and the specific Nebius product used.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE).
