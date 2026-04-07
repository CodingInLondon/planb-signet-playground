# Project Description — Plan B Signet Playground

**Status:** Open for contribution  

---

## One-liner

Plan B Signet Playground is an open, educational Bitcoin test network where anyone can experiment with real Bitcoin protocols — wallets, Lightning, and beyond — without using real money.

---

## The problem we are solving

Learning Bitcoin hands-on is harder than it should be. Mainnet uses real money, which creates anxiety and cost for beginners. Public testnets are unreliable because miners have no economic incentive to keep them running. And even when a test network is available, there is no ready-made environment that bundles the tools a learner actually needs: a faucet to get coins, a tutorial to follow, a wallet to connect, a node to query.

The result is that most people learn Bitcoin purely theoretically — reading without doing. We want to change that.

---

## What this project is

A custom Bitcoin signet — a controlled test network where blocks are signed rather than mined — configured and maintained by the Plan B Network community, with an accompanying toolbox designed to make it as easy as possible for anyone to start experimenting.

The project has two layers:

**Infrastructure** — the network itself, running Bitcoin Core (bitcoind) on a dedicated server, with Lightning nodes (LND) on top, and optionally ARK, RGB, Cashu, and other Bitcoin-layer protocols for those who want to go further.

**Toolbox** — a collection of small tools and resources that make the network accessible: a faucet to receive test coins, onboarding tutorials, simple documentation, a block explorer, and potentially a dedicated testing wallet interface.

---

## What this project is not

- It is not a production product. Nothing here should be used with real funds.
- It is not a new protocol or a competitor to existing Bitcoin infrastructure.
- It is not a finished application. The goal is a working set of MVPs and prototypes, not a polished end product.
- It is not exclusively for developers. Non-technical contributors are equally valued.

---

## Who it is for

**Complete beginners** — people who have heard about Bitcoin and want to send their first transaction, understand what a wallet does, or see a block confirmed, without any financial risk.

**Developers and tinkerers** — people who want to test applications, explore protocols like Lightning or ARK, or understand how Bitcoin infrastructure actually works at a low level.

**Educators** — teachers, course creators, and community members who want a reliable, controllable environment to run structured hands-on sessions around Bitcoin.

---

## Guiding principles

**Simplicity for the end user comes first.** Every tool we build should be usable by a non-technical person following a simple guide. If a developer and a beginner disagree on how something should work, we default to what makes sense to the beginner.

**Learning by doing is the point.** The playground exists to give people something real to interact with. Documentation, tutorials, and interfaces matter as much as the infrastructure underneath.

**Openness and collaboration over completeness.** We would rather ship something small that works than plan something large that never ships. Contributions of any size are welcome. No contribution is too minor.

---

## How we work

**Repository:** [github.com/PlanB-Network/planb-signet-playground](https://github.com/PlanB-Network/planb-signet-playground)

**Communication:** Dedicated channel in the Plan B Network Discord — `#planb-signet-playground`

**Branch structure:**
- `main` — protected, merged by admins only
- `dev` — integration branch, open to pull requests from contributors
- Personal branches — work locally, open a PR to `dev` when ready

**Raising ideas:** Use GitHub Issues to propose features, ask questions, or flag problems. No idea is too small or too rough to post.

**Contribution tracks:**

| Track | Examples |
|---|---|
| Infrastructure | Deploy nodes, configure signing, set up monitoring |
| Toolbox | Build the faucet, write onboarding tutorials, create a block explorer |
| Non-technical | Branding, naming, simple documentation, UI/UX design, use case research |

All tracks are equally important. The project only works if the infrastructure is solid *and* non-technical people can actually use it.

---

## Timeline and scope

The official contribution window runs **until the end of April 2026**, targeting working MVPs and prototypes. After that, the project remains open and will be maintained by the Plan B Network community indefinitely.

The goal for this first phase is not a finished product — it is a working foundation: a live signet, at least one accessible tool (the faucet), basic onboarding documentation, and a clear path for future contributors to build on.

---

