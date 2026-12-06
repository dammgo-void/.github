# dammgo void — Organization Profile Repository (`.github`)

> [!ABSTRACT]
> This repository (`dammgo-void/.github`) serves as the administrative and identity root for the **dammgo void** organization on GitHub ([github.com/dammgo-void](https://github.com/dammgo-void)).

In accordance with GitHub's organization profile convention, this repository separates two distinct surfaces:

- **`profile/README.md`**: The public organization profile rendered on the homepage of [github.com/dammgo-void](https://github.com/dammgo-void).
- **`README.md`** *(this file)*: The technical repository documentation for researchers, auditors, and autonomous agents inspecting the `.github` infrastructure.

---

## 01. Repository Topology

```text
dammgo-void/.github (local: dammgo-void-github-profile/)
├── profile/
│   ├── assets/
│   │   └── logo.svg          # Vector organization wordmark (monochrome hollow-ring #E2E8F0 accent)
│   └── README.md             # Public organization profile rendered on GitHub
├── .fcg/                     # Fractal Cognitive Governance (ZTAA topology)
│   ├── routing.json          # Domain routing and parent constraints (dammgo-void)
│   └── contracts/            # Signed agent contracts
├── CHANGELOG.md              # Release and structural change history
├── README.md                 # Technical repository overview (this file)
└── .gitignore
```

## 02. Identity & Design Standards

- **Clinical Monochrome Sobriety:** Public surfaces follow the *Engineering Longevity* standard—clean, structured Markdown with a monochrome silver/hollow-ring motif (`#E2E8F0`) symbolizing epistemological quarantine.
- **Vector-First Brand Mark:** `profile/assets/logo.svg` uses standalone outlined `<path>` geometry with zero external font dependencies.
- **Local-First Quarantine:** Raw case archives and refutation logs remain strictly local-first; public surfaces expose only methodological identity and mature specifications.

## 03. Governance (FCG / ZTAA)

This repository includes an `.fcg/` matrix conforming to **Fractal Cognitive Governance (FCG v1.0)**:

- **Logical Identity:** `domain_id: "dammgo-void-github-profile"`, `domain_type: "project"`, with `requires_parent: "dammgo-void"` defined in [`.fcg/routing.json`](./.fcg/routing.json).
- **Zero-Trust Agentic Architecture (ZTAA):** Structural mutations and compliance checks are mediated by scoped subordinate contracts (`fcg_topologist_01` and `fcg_compliance_auditor_01`).

---

*dammgo-void | Anthropological & Skeptical Fringe Research*
