<div align="center">

# 🌐 Privacy Pools Ecosystem

**The home for projects building on [Privacy Pools v2](https://privacypools.com).**

Wallets · DeFi · tooling · SDKs · and experimental testnet builds.
Submit yours to get featured on the [ecosystem page](https://privacypools.com/ecosystem).

[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](#-submit-your-project)
[![Docs](https://img.shields.io/badge/docs-privacy--pools--v2-1f6feb.svg)](https://privacy-pools-v2-docs.vercel.app/introduction/what-is-pp-v2.html)
[![License: MIT](https://img.shields.io/badge/license-MIT-black.svg)](./LICENSE)

</div>

---

## ✨ What is this?

A community-curated index of everything built with Privacy Pools. Each project is a single small JSON file in [`projects/`](./projects). Open a pull request to add yours — once it's merged, it shows up in the ecosystem.

## 🚀 Submit your project

One file, one PR:

1. **Add a file** at `projects/<your-project>.json` — copy [`projects/example.json`](./projects/example.json).
2. **Fill it in.** `name`, `url`, `description`, `category`, and `chains` are all you need.
3. **Open a PR** with the template for your category (table below). A maintainer reviews and merges.

> 🐙 New to GitHub? Do it all in the browser: **Add file → Create new file**, name it `projects/your-project.json`, paste the template, then **Propose new file**. GitHub forks the repo and opens the PR for you.

### Pick your category

| Category | Use for | PR template |
|---|---|---|
| 👛 Wallet | Wallets with Privacy Pools support | [`wallet`](../../compare?template=wallet.md) |
| 💸 DeFi | Swaps, lending, yield, OTC | [`defi`](../../compare?template=defi.md) |
| 🕶️ Privacy | Privacy-focused apps | [`privacy`](../../compare?template=privacy.md) |
| 🧰 SDK | SDKs & developer libraries | [`sdk`](../../compare?template=sdk.md) |
| 📊 Analytics | Dashboards, TVL & data | [`analytics`](../../compare?template=analytics.md) |
| 🧾 Payments | Payments, payroll, invoicing | [`payments`](../../compare?template=payments.md) |
| 🛠️ Tools | Utilities & developer tools | [`tools`](../../compare?template=tools.md) |
| ⚙️ Infrastructure | ZK, relayers, proving, nodes | [`infrastructure`](../../compare?template=infrastructure.md) |
| 🧪 Experimental | Testnet / hackathon builds (Vibe Factory) | [`experimental`](../../compare?template=experimental.md) |

## 📦 Project format

```json
{
  "name": "Your Project",
  "url": "https://yourproject.xyz",
  "description": "One or two sentences: what it does and how it uses Privacy Pools.",
  "category": "wallet",
  "chains": ["Ethereum"],
  "status": "live",
  "logoText": "Y",
  "repoUrl": "https://github.com/you/your-project",
  "twitter": "https://x.com/yourproject"
}
```

| Field | Required | Notes |
|---|:---:|---|
| `name` | ✅ | Project name |
| `url` | ✅ | Live app or landing page |
| `description` | ✅ | 1–2 sentences, no marketing fluff |
| `category` | ✅ | `wallet` · `defi` · `privacy` · `sdk` · `analytics` · `payments` · `tools` · `infrastructure` |
| `chains` | ✅ | e.g. `["Ethereum", "Arbitrum"]` |
| `status` | | `live` (default) · `building` · `announced` |
| `logoText` | | 1–2 letters used as a fallback logo |
| `repoUrl` | | Source code, if open |
| `testnetUrl` | | For experimental / testnet builds |
| `twitter` | | X / Twitter profile |
| `experimental` | | `true` lists you under **Vibe Factory** (testnet builds) |

Full schema: [`schema.json`](./schema.json).

## ✅ Review guidelines

- The project must genuinely integrate with or build on Privacy Pools.
- Working links, real copy — no placeholders.
- Keep the description factual and short.
- One project per file; filename in `kebab-case`.

## License

[MIT](./LICENSE). Listings are provided by their authors; inclusion here is not an endorsement or audit.
