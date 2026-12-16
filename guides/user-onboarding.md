# Using SOUL: a guide for new users

SOUL is a prize savings app. You deposit AVAX, and every so often one depositor wins a prize. Your deposit stays yours, and you can take it back out.

> **Before you start: SOUL is a test version.**
> - **Test network only.** It runs on Avalanche's Fuji test network with test AVAX, which has no real value. Never send real AVAX.
> - **Not ready to use end to end yet.** In the app, you can connect a wallet and open the pool page. The Deposit and Withdraw buttons don't send anything yet, and draws are waiting on an upgrade to the random number service. This guide explains how each step works and will get screenshots once those pieces are live.
> - **Not audited.** The contracts haven't passed their security review yet.

## 1. Get a wallet

You need a browser wallet that works with Avalanche, such as MetaMask or Core. Install it as a browser extension and create a wallet.

Write your recovery phrase on paper and keep it private. Nobody from SOUL will ever ask for it.

## 2. Add the Fuji test network

Fuji is Avalanche's test network, chain ID 43113. Core can switch to it in its settings by turning on testnet mode. In MetaMask, add Avalanche Fuji as a network and switch to it before you connect.

## 3. Get free test AVAX

Avalanche gives out test AVAX through its faucet. Follow [Avalanche's guide to getting test funds](https://build.avax.network/docs/dapps/smart-contract-dev/get-test-funds) and send it to your wallet address on Fuji.

Keep a little extra on top of what you plan to deposit, because every transaction costs a small fee.

## 4. Connect your wallet

Open SOUL and look at the top right. You'll see a button for each wallet the app finds in your browser. Pick yours and approve the connection in the wallet. Your shortened address then appears with a **Disconnect** button next to it.

## 5. Deposit

On the **Pools** page, choose **Deposit**, enter an amount and confirm the transaction in your wallet.

- **Minimum:** each deposit has a minimum, set to 0.01 AVAX in the test version.
- **One entry per deposit:** each deposit gives you one entry in the next draw, whatever the amount. Two deposits give you two entries.
- **Deposits add up:** everything you deposit is tracked as your balance in the pool.

## 6. The draw

Draws happen automatically on a timer. A draw runs once the time is up, at least one person has entered, and there is a prize to give.

- **How the winner is picked:** Chainlink's verifiable random number service chooses one entry at random, and nobody on the SOUL team can steer it.
- **How you're paid:** if you win, the whole prize is sent straight to your wallet in the same step. You don't need to claim it.
- **After each draw:** the list of entries starts fresh. To be in the next draw, make a new deposit. Your earlier deposits are still yours and can still be withdrawn.

## 7. Withdraw

On the **Pools** page, choose **Withdraw** and confirm in your wallet. This returns everything you've deposited, in one go.

You can't withdraw while a draw is being worked out. Normally that takes a few minutes, but a stuck draw can block withdrawals for good. See "Can I lose my deposit?" below.

## Questions

**Can I lose my deposit?**
The pool is built so that only you can withdraw your own deposits, and the prize comes from a separate prize fund. The contracts haven't passed a security review yet, though, so treat this as a test with test money only.

There's also a serious known gap: withdrawals are switched off while a draw is being worked out, and a draw can get stuck and never finish. If that happens, every deposit in the pool stays locked, with no way to get it out, until a fix to the contract is released. With the current version of the contract this is likely, so don't deposit anything you need back.

**If I withdraw, am I still in the draw?**
Yes. Withdrawing returns your deposit but doesn't remove your entries from the current draw, so you can still win it. From the next draw on, you're only entered if you deposit again.

**Where does the prize come from?**
The plan is for prizes to come from staking rewards earned on the pool's deposits. That part isn't connected yet, so for now the SOUL team adds each prize by hand.

**How are winners picked?**
By Chainlink's verifiable random number service, which the pool's contract calls on each draw. Anyone can check on the blockchain that the result wasn't tampered with.

**When is the draw?**
On a fixed timer set when the pool is launched. The test version uses a short timer for testing. The real schedule, such as daily, will be announced before launch.

**What do "Your Win Chance" and "Prize Yield" on the pool page mean?**
They're placeholders for now and don't reflect real numbers yet.

## How this compares with the 2024 diagrams

The [user workflow diagram](../diagrams/SOULUserWorkFlow.png) still shows the idea: deposit, wait for a draw, win or keep saving, withdraw. Two things differ today:

- **Staking:** the diagrams show deposits being staked with validators to earn the prize. That isn't connected yet.
- **Other networks:** the [sequence](../diagrams/SOULSequenceDiagram.png) and cross-chain diagrams include Polygon and cross-chain staking. The first version is a single pool on Avalanche Fuji.

Running SOUL yourself? That's covered in the deployment runbook, not here.
