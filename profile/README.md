# Sorolens

We build open-source tools for teams running Soroban contracts on Stellar. Use them to monitor contracts in production, check event changes before a release, and investigate discrepancies in token balances.

## Choose a project

| What do you need to do? | Start here |
| --- | --- |
| Track events, invocation health and storage expiry | [Sorolens](https://github.com/sorolens/sorolens) includes the indexer, REST API, dashboard and on-chain watchdog. |
| Query contract history from a JavaScript or TypeScript app | The [TypeScript SDK](https://github.com/sorolens/sorolens/tree/main/packages/typescript-sdk) includes a typed client, polling and an offline mock for tests. |
| Inspect contract data from a terminal | [Sorolens CLI](https://github.com/sorolens/sorolens/tree/main/cli) lets you query the API from the command line. |
| Find out which event readers an upgrade could break | [Soroban Event Replay](https://github.com/sorolens/soroban-event-replay) checks the fields each reader uses against Rust SDK snapshots or Stellar Testnet captures. |
| Check that a transfer matches the balance changes on both sides | [Stellar Balance Witness](https://github.com/sorolens/stellar-balance-witness) compares token events with account and trustline changes in transaction metadata. |

## How monitoring works

The Sorolens indexer reads Soroban events through Stellar RPC and stores them in PostgreSQL. The dashboard, SDK and CLI query that history through the REST API. Contracts can also report health checks to the on-chain watchdog so operators can review those signals alongside contract activity.

## Try two checks offline

Both tools below run independently with Python 3.10 or later. Each includes sample data and an optional read-only Stellar Testnet integration. You can run the examples without a wallet or API key.

- **[Replay an event change](https://github.com/sorolens/soroban-event-replay#readme).** In the sample upgrade, `data.note` changes from a symbol to a string. The report shows why label search breaks while the activity timeline still works.
- **[Reconcile a transfer](https://github.com/sorolens/stellar-balance-witness#readme).** Start with a [recorded Testnet transfer](https://github.com/sorolens/stellar-balance-witness/blob/main/examples/testnet.json), then try the synthetic example where two accounts are each off by one unit. The total still balances.

## Get involved

Browse [open Sorolens issues](https://github.com/sorolens/sorolens/issues), read the contribution guide in your chosen repository, or join us on [Discord](https://discord.gg/D9jATUezYX) or [Telegram](https://t.me/sorolens_community). Each project lists its own license.
