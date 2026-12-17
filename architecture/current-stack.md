# Current stack

This describes what's on each repo's `main` branch as of 16 December 2026, and where it differs from the 2024 diagrams in `diagrams/`.

| Repo | What it is | Where it runs |
| --- | --- | --- |
| [mr-soul](https://github.com/soul-org/mr-soul) | Monorepo that ties the others together as git submodules | Nowhere (source only) |
| [be-contracts](https://github.com/soul-org/be-contracts) | Solidity contracts built with Foundry: `Lottery`, `Staking`, `PoolToken`, `AnalyticsAPICaller` and CCIP messenger and token transfer contracts | Avalanche Fuji testnet (chain 43113) |
| [fe-platform](https://github.com/soul-org/fe-platform) | Web app: React, Vite, TypeScript, Tailwind, wagmi/viem | Vercel |
| [be-analytics-api](https://github.com/soul-org/be-analytics-api) | Node 22, Express and TypeScript API serving validator data at `/api/stake` | Google Cloud Run `soul-analytics-api`, `australia-southeast1`, built by Cloud Build |
| documents (this repo) | Product docs, diagrams and runbooks | GitHub |

## Where it differs from the 2024 diagrams

- **Frontend framework:** the README and the 2024 material say Next.js. The app is React with Vite.
- **One chain for the MVP:** the MVP is a single Avalanche Fuji pool. The Polygon pool and cross-chain staking over Chainlink CCIP (`SOULCrossChainCCIPStaking.png`) are out of MVP scope. The web app still lists Polygon Amoy as a network, but no Polygon contracts are part of the MVP.
- **Prize source:** the diagrams show staking yield paying for prizes. Staking isn't connected to the lottery yet (be-contracts #17). Until it is, the team funds each prize with `Lottery.fundPrize()`.
- **Randomness:** the lottery on `main` uses Chainlink VRF v2, which Chainlink shut down on 30 November 2026. Moving to VRF v2.5 is be-contracts #25, and no Fuji draw can run until it lands.
- **Draws:** Chainlink Automation calls `performUpkeep` when the draw interval has passed and the lottery has at least one entry and a prize. The winner is paid in the same transaction, with no claim step. A pull-style `claimPrize` is planned in be-contracts #23.
- **Odds:** each call to `enterLottery` adds one entry, whatever the amount, so odds are per deposit rather than by the amount deposited. Weighting by principal is planned in be-contracts #29.
- **Validator data through Chainlink Functions:** `AnalyticsAPICaller` exists, but the be-contracts README lists its Functions subscription on Sepolia, and its broadcast logs are for Sepolia (11155111) and Polygon Amoy (80002), not Fuji. The lottery doesn't use it.
- **Web app wiring:** the app connects a wallet and shows the pool page. Deposit and Withdraw don't send transactions yet, and figures such as the win chance and APR are placeholders (fe-platform #5, #7, #8).

See the [deployment runbook](../runbooks/deployment.md) for how each part is deployed.
