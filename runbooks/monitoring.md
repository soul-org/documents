# SOUL monitoring and alerting plan

Status: **proposed**. Nothing below is wired up yet except where it says so. Thresholds are starting points to tune on Fuji before any mainnet launch.

This plan covers what to watch for the MVP, the threshold that raises an alert, and where the alert goes. Building each hook is follow-up work in the repo that owns it.

## Alert destination

All alerts go to **Slack**, in one private channel that the SOUL team watches. The channel hasn't been created yet; once it is, record its name here (name only). Do not put personal email addresses, phone numbers, webhook URLs or keys in this repo. Webhook URLs and tokens live in Secret Manager or the alerting tool's own settings.

How each source reaches Slack:

- **Cloud Monitoring** (API uptime): add a Slack notification channel in Cloud Monitoring and attach it to the alerting policy.
- **Scheduled contract checks** (draws, upkeep, balances): post through a Slack incoming webhook whose URL is read from Secret Manager at run time.
- **Vercel** (frontend errors): use Vercel's Slack integration, pointed at the same channel.

Severity decides how fast someone looks:

| Severity | Meaning | Response |
|---|---|---|
| High | Users can't get a draw result, a prize, or the API | Look within 1 hour |
| Medium | Something will break soon if left alone | Look the same day |
| Low / Info | Worth knowing, no action needed right away | Review weekly |

## Signals and thresholds

Contract event and function names below come from the open backlog issues and the 20 Nov 2026 audit. Check each one against `be-contracts` `main` before building the hook, because several depend on fixes that have not merged yet.

| Signal | Source | Threshold | Severity |
|---|---|---|---|
| Draw requested but no winner picked | Lottery `RequestedLotteryWinner` with no matching `PickedWinner` | More than 1 hour, or past the draw timeout once be-contracts #26 adds one | High |
| Draw stuck in `CALCULATING` | Lottery state read | Same as above | High |
| Upkeep missed | Lottery `checkUpkeep` returns true but no `performUpkeep` lands | More than 2 draw intervals | High |
| VRF subscription balance low | Chainlink VRF v2.5 subscription balance | Less than the LINK needed for 10 draws | Medium |
| Automation upkeep underfunded or paused | Chainlink Automation registry upkeep info | Below its minimum balance, or paused | Medium |
| Contract paused | `Paused` event (after be-contracts #31) | Any | Info |
| Prize not claimed | `PrizeCredited` with no `PrizeClaimed` (after be-contracts #23) | More than 7 days | Low |
| Analytics API down | Cloud Monitoring uptime check on `GET /health` | 2 consecutive failures | High |
| Frontend errors | Vercel logs or an error tracker | Error rate clearly above the normal baseline | Medium |

Chainlink VRF v2 stopped being serviced on 30 Nov 2026. A Lottery deployment still on a v2 coordinator will never get a winner picked, so the "draw requested but no winner" alert will fire for every draw until it moves to v2.5 (be-contracts #25).

## Hooks to add

1. **API uptime check (cheapest, do first).** be-analytics-api #2 adds `GET /health`. In Cloud Monitoring, create an HTTPS uptime check on the `soul-analytics-api` service URL, path `/health`, every 1 minute, and an alerting policy on 2 consecutive failures to the alert destination. The steps are also in the be-analytics-api README.
2. **Stuck-draw and missed-upkeep check.** A small scheduled job (Cloud Scheduler + Cloud Run job, or a hosted contract monitor such as Tenderly or OpenZeppelin Defender) that reads Lottery state and recent events every 15 minutes and raises the High alerts above. Read-only RPC; no signer and no private key.
3. **Chainlink balances.** The same job reads the VRF v2.5 subscription balance and the Automation upkeep's balance and paused flag, and raises the Medium alerts.
4. **Frontend errors.** Turn on Vercel's error alerts for the `fe-platform` project, or add an error tracker, and route it to the same destination.
5. **Event coverage.** Some flows don't emit events yet (audit finding L-05, be-contracts #30). Add the missing events before relying on event-based alerts for those flows.

## Testing the alerts

Before calling an alert done, trigger it once on Fuji or a local Anvil chain and confirm it reaches the destination. For example: pause the Automation upkeep, stop the API service, or let a draw time out.

## Related

- Deployment runbook: [runbooks/deployment.md](deployment.md). Set up the alerts in this plan before the first Fuji deploy.
- MVP readiness assessment: https://github.com/soul-org/mr-soul/blob/main/docs/MVP_READINESS.md
