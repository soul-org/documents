# Deployment runbook

How to deploy SOUL's three parts: the contracts (be-contracts), the web app (fe-platform) and the analytics API (be-analytics-api). It describes the code on each repo's `main` branch as of 16 December 2026. For what is ready and what isn't, see the [MVP readiness assessment](https://github.com/soul-org/mr-soul/blob/main/docs/MVP_READINESS.md).

> **Status: a Fuji contract deploy is blocked today.**
> `Lottery.sol` on `main` uses Chainlink VRF v2. Chainlink shut VRF v2 down on 30 November 2026 ([Chainlink's migration guide](https://docs.chain.link/vrf/v2-5/migration-from-v2)), so a v2 lottery can't get a random winner. Don't deploy the lottery to Fuji until the VRF v2.5 migration (be-contracts #25) and the audit fixes (be-contracts #22 to #26) are merged.
>
> The web app doesn't call the contracts yet. Its Deposit and Withdraw buttons only open a form (fe-platform #5, #7, #8).

Never put a private key, seed phrase or API key in this repo, a script, a ticket or chat. This runbook names environment variables only.

## Prerequisites

- **Foundry:** be-contracts CI installs the nightly build. Pinning a version is tracked in be-contracts #19.
- **Node.js 22:** for the web app and the API.
- **gcloud CLI:** signed in to the GCP project that runs `soul-analytics-api`.
- **Vercel:** access to the project that hosts the web app.
- **A Fuji deployer wallet:** holding test AVAX and test LINK.
  - Import it once into a Foundry keystore: `cast wallet import <name> --interactive`. Then pass `--account <name>` on each command.
  - The VRF subscription steps in the scripts on `main` still read `PRIVATE_KEY` (`vm.envUint("PRIVATE_KEY")`). Moving them to the keystore needs a change in be-contracts.
  - Until then, set `PRIVATE_KEY` only in the shell session that deploys, and never in a file that's committed.

## Gates

Check every gate for the commit you deploy. Stop at the first one that fails.

| Gate | How to check |
| --- | --- |
| Contracts CI is green | The `run-ci` job (`forge snapshot --check`, `forge test`) passes on the commit. |
| Audit P0/P1 findings are fixed | be-contracts #22 to #26 are closed with merged fixes. |
| VRF v2.5 | be-contracts #25 is merged: the lottery inherits `VRFConsumerBaseV2Plus` and the subscription id is a `uint256`. |
| Subscription id is set | `HelperConfig` holds a real VRF v2.5 subscription id for Fuji (be-contracts #18). |
| Draw settings are deliberate | `entranceFee` and `interval` in `HelperConfig` are the values you want (see below). |

### The subscription id gate

On `main`, `HelperConfig.getAvalancheEthConfig()` sets `subscriptionId = 0` and then reverts with `HelperConfig: Fuji subscription ID must be set. Do not create a new subscription.`

Keep that revert. `DeployLottery` creates and funds a new subscription whenever the id is 0. On Fuji that would spend LINK on a subscription nobody manages. The fix is to set the team's existing v2.5 subscription id, never to remove the check.

### Draw settings

The Fuji config on `main` uses `entranceFee: 0.01 ether` (0.01 AVAX minimum deposit) and `interval: 30`, which means a draw is possible every 30 seconds. Both are test values, so agree on the real ones before a deploy that anyone outside the team will use.

## 1. Contracts (be-contracts)

### Dry run on a local chain

Run the deploy on Anvil first, following only this runbook. On a local chain, `HelperConfig` deploys a mock VRF coordinator and a mock LINK token and uses Anvil's built-in test account, so no real keys or funds are involved.

```shell
forge install
forge test
anvil   # in a second terminal
forge script script/DeployLottery.s.sol:DeployLottery \
  --rpc-url http://127.0.0.1:8545 --broadcast \
  --sender 0xf39Fd6e51aad88F6F4ce6aB8827279cffFb92266 --unlocked
```

`DeployLottery` creates and funds a mock subscription, deploys `Lottery` and adds it as a VRF consumer. Check the run log for the lottery address.

### Fuji deploy

Only after every gate passes:

```shell
forge script script/DeployLottery.s.sol:DeployLottery \
  --chain-id 43113 --rpc-url $AVALANCHE_FUJI_RPC_URL \
  --etherscan-api-key $VERIFY_API_KEY --verifier-url $VERIFY_URL \
  --broadcast --verify -vvvv --account <name>
```

`--account` signs the lottery deploy itself. The consumer step inside the script signs with `PRIVATE_KEY`. Both must be the same wallet, and that wallet must own the VRF subscription.

`DeployLottery` adds the new lottery as a consumer on the VRF subscription itself. Then:

1. **Register the upkeep.** `Lottery` implements Chainlink Automation's `checkUpkeep` and `performUpkeep`. Register it as a custom-logic upkeep in the Chainlink Automation app and fund it with LINK. A script for this is planned in be-contracts #32; none exists on `main`.
2. **Fund the first prize.** A draw only runs when the prize balance is above zero. Send it with `fundPrize()`:

   ```shell
   cast send $LOTTERY_ADDRESS "fundPrize()" --value 0.1ether \
     --rpc-url $AVALANCHE_FUJI_RPC_URL --account <name>
   ```

3. **Record the deployment.** The addresses are in `broadcast/DeployLottery.s.sol/43113/run-latest.json`. Update the address table in the be-contracts README. A checked-in `deployments/43113.json` is planned with the combined deploy script (be-contracts #33).

`DeployStaking.s.sol` and `DeployPoolToken.s.sol` also exist, but staking isn't connected to the lottery yet (be-contracts #17), so the MVP doesn't need them.

## 2. Web app (fe-platform)

The app is React with Vite, TypeScript, Tailwind and wagmi/viem. It isn't Next.js.

```shell
npm ci
npm run build   # runs tsc, then vite build; output goes to dist/
```

The README uses `bun` and the repo also has `package-lock.json`, so either works.

- **Networks:** `src/config.ts` lists Avalanche Fuji and Polygon Amoy and uses wagmi's default public RPCs.
- **Contract addresses:** none yet. When the contract wiring lands (fe-platform #5, #7, #8), the lottery address should come from a build-time variable with the `VITE_` prefix, such as `VITE_LOTTERY_ADDRESS`. Set it in the Vercel project's environment variables for each environment, then redeploy.
- **Vercel:** this repo has no `vercel.json`, so build settings live in the Vercel project. Check there whether production deploys follow pushes to `main`.
- **CI:** fe-platform CI runs Biome only. It doesn't build the app, so run `npm run build` before you merge.
- **Smoke test after each deploy:** open the site, connect a wallet on Fuji, then deposit and withdraw a small amount. The last two need the contract wiring above.

## 3. Analytics API (be-analytics-api)

`cloudbuild.yml` builds the Docker image `gcr.io/$PROJECT_ID/soul-analytics-api`, pushes it, and deploys it to the Cloud Run service `soul-analytics-api` in `australia-southeast1`.

- **Automatic deploys:** the trigger that runs this lives in Cloud Build, not in the repo. Check Cloud Build > Triggers for which branch it watches.
- **Manual deploy** from the repo root:

  ```shell
  gcloud builds submit --config cloudbuild.yml
  ```

- **Configuration:** Cloud Run sets `PORT`. No secrets are needed today. If be-analytics-api PR #7 (live AVAX data) is merged, `AVAX_P_CHAIN_RPC_URL`, `AVAX_VALIDATOR_NODE_ID`, `STAKING_CACHE_TTL_MS` and `UPSTREAM_TIMEOUT_MS` become available. All of them are optional and listed in its `.env.example`. Any future secret belongs in Secret Manager, mounted as an environment variable, and never in the repo.
- **Check after a deploy:** once be-analytics-api #2 is merged, `GET /health` should return `200` with `{"status":"ok"}`. Then check that `GET /api/stake` returns both tokens.

## 4. Rollback and emergencies

**API:** send traffic back to the last good Cloud Run revision.

```shell
gcloud run revisions list --service soul-analytics-api --region australia-southeast1
gcloud run services update-traffic soul-analytics-api --region australia-southeast1 --to-revisions <REVISION>=100
```

**Web app:** use Vercel's Instant Rollback, or promote the previous production deployment.

**Contracts:** `Lottery` on `main` has no pause and no admin controls.
- **No pause:** a pause procedure is planned in be-contracts #31.
- **Stuck draw:** if a VRF request is never answered, the lottery stays in `CALCULATING`, and depositors can't withdraw until it returns to `OPEN`. A draw timeout and reset is planned in be-contracts #26.
- **Pausing the upkeep:** this stops new draws but doesn't unstick a draw that's already waiting.
- **Rolling back:** you can't change a deployed lottery. Deploy a new one and point the web app at it. Depositors withdraw from the old contract themselves while it's `OPEN`.

## Related

- [Monitoring and alerting plan](monitoring.md): alerts go to #bot-status in Slack; set them up before the first Fuji deploy
- [Current stack and how it differs from the 2024 diagrams](../architecture/current-stack.md)
- [MVP readiness assessment (5 Nov 2026)](https://github.com/soul-org/mr-soul/blob/main/docs/MVP_READINESS.md)
