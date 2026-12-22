<div align="center">

<img src="https://explorer.arithmos.fun/arithmos-logo.png" alt="Arithmos" width="96" />

# Arithmos

**The post-quantum EVM Layer 1.**
Your assets from any supported chain, held behind a post-quantum key on Arithmos.

<p>
  <a href="https://explorer.arithmos.fun"><img src="https://img.shields.io/badge/Mainnet-Live-2ea44f?style=flat-square" alt="Mainnet live" /></a>
  <a href="https://explorer.arithmos.fun"><img src="https://img.shields.io/badge/Chain_ID-7777002-0b1220?style=flat-square" alt="Chain ID 7777002" /></a>
  <a href="https://docs.arithmos.fun"><img src="https://img.shields.io/badge/Ledger_keys-ML--DSA--87-0b1220?style=flat-square" alt="ML-DSA-87 Ledger keys" /></a>
  <a href="https://markets.arithmos.fun"><img src="https://img.shields.io/badge/Source_chains-4_live-0b1220?style=flat-square" alt="4 live source chains" /></a>
  <a href="https://x.com/arithmosfun"><img src="https://img.shields.io/badge/X-@arithmosfun-000000?style=flat-square&logo=x&logoColor=white" alt="X @arithmosfun" /></a>
  <a href="https://t.me/arithmosfun"><img src="https://img.shields.io/badge/Telegram-arithmosfun-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram arithmosfun" /></a>
</p>

**[Launch app](https://app.arithmos.fun)** · [Markets](https://markets.arithmos.fun) · [AI](https://ai.arithmos.fun) · [Docs](https://docs.arithmos.fun) · [Developers](https://developers.arithmos.fun) · [Explorer](https://explorer.arithmos.fun) · [Changelog](https://github.com/arithmos-labs/changelog)

</div>

<div align="center">
  <img src="https://raw.githubusercontent.com/arithmos-labs/.github/bb88b2b57ce794c469b88ce8d06a706666f36672/profile/arithmos-teaser.gif" alt="Arithmos: App, AI, Network, ArithmLedger, post-quantum security, Explorer, Validators and Developers" width="100%" />
</div>

## Post-quantum, layer by layer

Arithmos is a post-quantum EVM chain, built in the order that protects users first.

**Live now: your assets.** Every Ledger action is signed with ML-DSA-87 (NIST FIPS 204) on top of your wallet signature. The key is created in your browser, encrypted with your password, and never leaves your device. Assets you bridge in from any supported chain sit behind that key.

**Live on testnet: consensus.** [Arithmos Besu](https://github.com/arithmos-labs/besu), our fork of Hyperledger Besu, adds ML-DSA-65 (NIST FIPS 204) to QBFT: the proposer seals every block, validators co-sign it, and every consensus message is signed, next to ECDSA. [Arithmos Testnet](https://github.com/arithmos-labs/testnet) has required these seals since block 296,700, so a block without valid post-quantum signatures is rejected. On two validators with the seals on, it has [sustained 338.9 TPS for 10 minutes and peaked at 700 TPS](https://github.com/arithmos-labs/testnet/blob/main/loadtest/RESULTS.md), with every transfer included. How it works: [PQ-SEALS.md](https://github.com/arithmos-labs/besu/blob/pq-seals-v1/docs/arithmos/PQ-SEALS.md).

**Next: mainnet consensus.** Mainnet runs Hyperledger Besu QBFT with ECDSA today and moves to the fork the same way, on the same chain and Chain ID. Balances, markets and positions stay where they are.

How Ledger signing works today, in full: [Action authorization](https://github.com/arithmos-labs/arithmos-bridge/blob/main/docs/ARITHMOS-ACTION-AUTH.md).

## Core products

| Product | What it does | Link |
| --- | --- | --- |
| **Arithmos Network** | EVM Layer 1 (Chain ID `7777002`), Hyperledger Besu with QBFT, public RPC with no sign-up | [explorer.arithmos.fun](https://explorer.arithmos.fun) |
| **ArithmLedger / Markets** | Bridge tokens from Robinhood Chain, Ethereum, Base and BNB Chain into an ML-DSA-87 Ledger on Arithmos. Anyone can activate one of 15 more chains | [markets.arithmos.fun](https://markets.arithmos.fun) |

## Tools

| Tool | What it does | Link |
| --- | --- | --- |
| Arithmos App | One app for AI, EVM and DeFi workspaces | [app.arithmos.fun](https://app.arithmos.fun) |
| Arithmos AI | Aristotle-powered proofs for math and code, with fixes opened as Draft PRs you approve | [ai.arithmos.fun](https://ai.arithmos.fun) |
| Explorer | Blocks, transactions, addresses and market tokens | [explorer.arithmos.fun](https://explorer.arithmos.fun) |
| Validator Workspace | Validator status, rewards and the operator guide | [validators.arithmos.fun](https://validators.arithmos.fun) |
| Testnet bridge | No-wallet, no-gas testnet Ledger with one address on Arithmos Testnet, Ethereum's Hegotá devnet-0 and BNB Smart Chain Testnet. Arithmos Testnet is the hub; on BNB Smart Chain every action is verified on-chain with ML-DSA-65. Source: [testnet/bridge](https://github.com/arithmos-labs/testnet/tree/main/bridge) | [testnet-bridge.arithmos.fun](https://testnet-bridge.arithmos.fun) |

Coming soon: ArithmYield, ArithmLiquidity, ArithmTrade and ArithmStrategies.

## Markets today

**4 live source chains, 16 markets.** Each market is one token on one source chain.

| Chain | Markets |
| --- | --- |
| Robinhood Chain | PONS, NVDA (Robinhood tokenized stock), ETH, USDG |
| Ethereum | MOG, PEPE, ETH, USDC |
| Base | QUADRA, VVV, ETH, USDC |
| BNB Chain | ASTER, 4, BNB, USDT |

Anyone can switch on one of 15 more chains, among them Arbitrum, Polygon, Avalanche, OP Mainnet, HyperEVM, Monad and Ink, by paying a small one-time fee from the Markets app. The vault deploys at the same address it has on every chain, and that chain's markets open for everyone.

```mermaid
flowchart LR
    A["Your wallet<br/>on a source chain"] -->|"Shield"| V["Source vault<br/>0x8888…8888"]
    V -->|"2 of 3 attestors"| L["Your Ledger on Arithmos<br/>ML-DSA-87 key"]
    L -->|"Unshield"| V
```

- 1% bridge fee on the source side: 0.20% to the token creator, 0.50% to eligible backers, 0.30% to the Foundation. Ledger-to-Ledger transfers on Arithmos have no bridge fee.
- Add Backing creates a backing position with a minimum seven-day lock.

## Verify it yourself

| What | Where |
| --- | --- |
| Source vault (V3), the same address on every source chain | `0x8888da0d17469eD2e4498Cc4415224E669Bc8888` on [Robinhood Chain](https://robinhoodchain.blockscout.com/address/0x8888da0d17469eD2e4498Cc4415224E669Bc8888), [Ethereum](https://etherscan.io/address/0x8888da0d17469eD2e4498Cc4415224E669Bc8888), [Base](https://basescan.org/address/0x8888da0d17469eD2e4498Cc4415224E669Bc8888), [BNB Chain](https://bscscan.com/address/0x8888da0d17469eD2e4498Cc4415224E669Bc8888) |
| V3 contracts on Arithmos | Gateway [`0x2430…5382`](https://explorer.arithmos.fun/address/0x243091104cC62ade74f75628dcA0eEf614465382), action verifier [`0xbeA6…CA84`](https://explorer.arithmos.fun/address/0xbeA683D8ae646B3Cad95836ccB7F08E648c2CA84), full list in [arithmos-bridge](https://github.com/arithmos-labs/arithmos-bridge) |
| Contract rules | V3 has no owner, no admin, no pause and no upgrade. Source: [contracts/v3](https://github.com/arithmos-labs/arithmos-bridge/tree/main/contracts/v3) |
| Ledger signing | [Action authorization](https://github.com/arithmos-labs/arithmos-bridge/blob/main/docs/ARITHMOS-ACTION-AUTH.md) |
| Live chain | Latest blocks on the [Explorer](https://explorer.arithmos.fun), validator status on [validators.arithmos.fun](https://validators.arithmos.fun) |
| Every change | [Changelog](https://github.com/arithmos-labs/changelog) |

V3 is tested but has not had an independent audit yet.

## Arithmos Network

| | Mainnet | Testnet |
| --- | --- | --- |
| Chain ID | `7777002` (`0x76aaea`) | `7777001` |
| Currency | ARITHMOS (`ARITHM`), 18 decimals | Test ARITHM (`tARITHM`), from [faucet.arithmos.fun](https://faucet.arithmos.fun) |
| RPC | `https://rpc.arithmos.fun` | `https://testnet-rpc.arithmos.fun` |
| Explorer | `https://explorer.arithmos.fun` | `https://testnet-explorer.arithmos.fun` |
| Consensus | Besu QBFT, 4 validators, quorum 3 of 4 | Besu QBFT |

The public RPC forwards read methods and signed raw transactions only. Admin and validator-management methods are blocked.

<details>
<summary>Add Arithmos to a wallet</summary>

```js
await window.ethereum.request({
  method: "wallet_addEthereumChain",
  params: [{
    chainId: "0x76aaea",
    chainName: "Arithmos",
    nativeCurrency: { name: "ARITHMOS", symbol: "ARITHM", decimals: 18 },
    rpcUrls: ["https://rpc.arithmos.fun"],
    blockExplorerUrls: ["https://explorer.arithmos.fun"],
  }],
});
```

</details>

## Links

[Website](https://arithmos.fun) · [Launch app](https://app.arithmos.fun) · [Markets](https://markets.arithmos.fun) · [AI](https://ai.arithmos.fun) · [Docs](https://docs.arithmos.fun) · [Developers](https://developers.arithmos.fun) · [Explorer](https://explorer.arithmos.fun) · [Validators](https://validators.arithmos.fun) · [Testnet bridge](https://testnet-bridge.arithmos.fun) · [Changelog](https://github.com/arithmos-labs/changelog) ([Atom](https://github.com/arithmos-labs/changelog/releases.atom)) · [X](https://x.com/arithmosfun) · [Telegram](https://t.me/arithmosfun)

<sub>Arithmos is independent. It is not affiliated with, endorsed by, or operated by Harmonic, Aristotle, Robinhood or Consensys.</sub>
