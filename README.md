# squashpay-demo

This repository exists to run [Squashpay](https://github.com/satanrayshe/squashpay) against the real GitHub API and the Stellar testnet.

Issues here carry testnet bounties locked in an escrow contract. When a pull request is merged into `main`, the workflow in [`.github/workflows/squashpay.yml`](.github/workflows/squashpay.yml) checks the merge against GitHub's own records and, if everything holds, proposes the payout from the maintainer's treasury. The payout goes through after a veto window.

Where to look:

- **Closed pull requests** carry the bot's comments: a receipt with the transaction when a bounty was paid, or the list of failed checks when it was not.
- **Issues** show the claim: a `/claim G...` comment and the bot's reply.
- **Actions** has the run behind every comment. Each run uploads its decisions as an artifact.
- The [ledger](https://satanrayshe.github.io/squashpay/) lists every bounty with its state on-chain.

The issues titled "Session ..." were opened by a scripted session that plays the maintainer and the contributor. The cases, the answer key that was committed before the session ran, and the results are indexed in [traces/INDEX.md](https://github.com/satanrayshe/squashpay/blob/main/traces/INDEX.md).

The tokens are testnet tokens and have no value.

## Trying the workflow on a fork

Fork this repository, add the `SQUASHPAY_CI_SECRET` secret and the `SQUASHPAY_TREASURY` variable from your own treasury, and push to `main`. The setup commands are in the [Squashpay README](https://github.com/satanrayshe/squashpay#use-it-in-your-repository).

The Squashpay action installs Node 22 for its own steps; your project can use any version.
