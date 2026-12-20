<div align="center">

<img src="https://explorer.arithmos.fun/arithmos-logo.png" alt="Arithmos" width="96" />

# Arithmos

**The post-quantum EVM Layer 1.**
Building toward PQAI-safe consensus and execution layers.
AI-powered development tools, mathematical computation for DeFi, and post-quantum asset security.

<p>
  <a href="https://arithmos.fun"><img src="https://img.shields.io/badge/Layer_1-EVM-0b1220?style=flat-square" alt="EVM Layer 1" /></a>
  <a href="https://docs.arithmos.fun"><img src="https://img.shields.io/badge/Security-Post--Quantum-0b1220?style=flat-square" alt="Post-Quantum" /></a>
  <a href="https://rpc.arithmos.fun"><img src="https://img.shields.io/badge/Mainnet-Live-2ea44f?style=flat-square" alt="Mainnet live" /></a>
  <a href="https://explorer.arithmos.fun"><img src="https://img.shields.io/badge/Chain_ID-7777002-0b1220?style=flat-square" alt="Chain ID 7777002" /></a>
  <a href="https://explorer.arithmos.fun"><img src="https://img.shields.io/badge/Token-ARITHM-0b1220?style=flat-square" alt="ARITHM" /></a>
  <a href="https://validators.arithmos.fun"><img src="https://img.shields.io/badge/Consensus-QBFT-0b1220?style=flat-square" alt="QBFT consensus" /></a>
  <a href="https://ai.arithmos.fun"><img src="https://img.shields.io/badge/AI-Aristotle--powered-0b1220?style=flat-square" alt="Aristotle-powered AI" /></a>
  <a href="https://developers.arithmos.fun"><img src="https://img.shields.io/badge/Bridge-Multi--chain-0b1220?style=flat-square" alt="Multi-chain bridge" /></a>
  <a href="https://x.com/arithmosfun"><img src="https://img.shields.io/badge/X-@arithmosfun-000000?style=flat-square&logo=x&logoColor=white" alt="X @arithmosfun" /></a>
  <a href="https://t.me/arithmosfun"><img src="https://img.shields.io/badge/Telegram-arithmosfun-26A5E4?style=flat-square&logo=telegram&logoColor=white" alt="Telegram arithmosfun" /></a>
</p>

**[Launch app](https://app.arithmos.fun)** · [Website](https://arithmos.fun) · [AI](https://ai.arithmos.fun) · [Markets](https://markets.arithmos.fun) · [Docs](https://docs.arithmos.fun) · [Developers](https://developers.arithmos.fun) · [Explorer](https://explorer.arithmos.fun) · [Validators](https://validators.arithmos.fun) · [Changelog](https://github.com/arithmos-labs/changelog) · [X](https://x.com/arithmosfun) · [Telegram](https://t.me/arithmosfun)

</div>

---

<div align="center">
  <img src="https://raw.githubusercontent.com/arithmos-labs/.github/bb88b2b57ce794c469b88ce8d06a706666f36672/profile/arithmos-teaser.gif" alt="Arithmos: App, AI, Network, ArithmLedger, post-quantum security, Explorer, Validators and Developers" width="100%" />
</div>

## Ecosystem at a glance

```mermaid
flowchart TB
    subgraph Users["Users and builders"]
        W["Wallets<br/>(MetaMask, Rabby, ...)"]
        D["Developers"]
    end

    subgraph Apps["Arithmos products"]
        APP["app.arithmos.fun<br/>Arithmos app"]
        WEB["arithmos.fun<br/>Website and manifesto"]
        AI["ai.arithmos.fun<br/>Arithmos AI"]
        MK["markets.arithmos.fun<br/>ArithmLedger / Markets"]
        DOCS["docs + developers<br/>Documentation"]
    end

    subgraph Net["Arithmos Network (Chain ID 7777002)"]
        RPC["rpc.arithmos.fun<br/>Public JSON-RPC gateway"]
        VAL["QBFT validators"]
        EXP["explorer.arithmos.fun"]
        VW["validators.arithmos.fun"]
    end

    subgraph Src["Source chains"]
        RH["Robinhood Chain<br/>(first live source)"]
        OC["Your chain<br/>(build via developers)"]
    end

    W --> RPC
    D --> DOCS
    D --> RPC
    WEB --> APP
    APP --> AI
    APP --> MK
    MK --> RPC
    MK <-->|"Shield / Unshield<br/>2-of-3 attestors"| RH
    D -.->|"source-chain kit"| OC
    OC -.->|"Shield / Unshield"| MK
    RPC --> VAL
    EXP --> RPC
    VW --> RPC
```

## Products

| Product | What it does | Status | Link |
| --- | --- | --- | --- |
| **Arithmos App** | One app for Arithmos AI, EVM and DeFi workspaces, and post-quantum withdrawal authorization | Live | [app.arithmos.fun](https://app.arithmos.fun) |
| **Arithmos Network** | Post-quantum EVM Layer 1 with a public, credential-free RPC, building toward PQAI-safe consensus and execution layers | Live | [rpc.arithmos.fun](https://rpc.arithmos.fun) |
| **Arithmos AI** | Aristotle-powered reasoning for proofs, math and code | Live | [ai.arithmos.fun](https://ai.arithmos.fun) |
| **ArithmLedger** | Bring assets from any source chain to Arithmos (Shield / Unshield). Robinhood Chain is live first; developers can connect their own chains | Live | [markets.arithmos.fun](https://markets.arithmos.fun) |
| **Mathematical Computation** | Verifiable math tooling for DeFi | Live | [arithmos.fun](https://arithmos.fun) |
| **Post-Quantum Security** | Scoped post-quantum protection for user actions and assets | Live | [docs.arithmos.fun](https://docs.arithmos.fun) |
| **Explorer** | Blocks, transactions, addresses and market tokens | Live | [explorer.arithmos.fun](https://explorer.arithmos.fun) |
| **Validator Workspace** | Validator registration, network status, rewards and the operator guide | Live | [validators.arithmos.fun](https://validators.arithmos.fun) |
| ArithmYield | | Coming soon | |
| ArithmLiquidity | | Coming soon | |
| ArithmTrade | | Coming soon | |
| ArithmStrategies | | Coming soon | |

---

## Arithmos Network

| | |
| --- | --- |
| Network name | Arithmos |
| Chain ID | `7777002` (`0x76aaea`) |
| Currency | ARITHMOS (`ARITHM`), 18 decimals |
| RPC | `https://rpc.arithmos.fun` |
| Explorer | `https://explorer.arithmos.fun` |
| Consensus | Besu QBFT |
| Post-quantum roadmap | Post-quantum validator signing will follow the post-quantum work for QBFT in Hyperledger Besu |

```mermaid
flowchart LR
    U["Wallet / dApp"] -->|"HTTPS JSON-RPC"| GW["RPC gateway<br/>rpc.arithmos.fun"]
    GW -->|"method allowlist<br/>rate limits<br/>log range caps"| VS["4 QBFT validators<br/>(Hyperledger Besu)<br/>quorum 3 of 4"]
    VS <-->|"P2P"| FN["Full nodes"]
    EX["Explorer<br/>explorer.arithmos.fun"] --> GW
    VW["Validator Workspace<br/>validators.arithmos.fun"] --> GW
```

The public gateway only forwards read methods plus signed raw transactions. Admin and validator-management methods are blocked, and private keys never touch the RPC.

**Add to a wallet:** use the values above, or run:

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

### Arithmos Testnet and the testnet bridge

| | |
| --- | --- |
| Chain ID | `7777001` |
| Currency | Test ARITHM (`tARITHM`), free from [faucet.arithmos.fun](https://faucet.arithmos.fun) |
| RPC | `https://testnet-rpc.arithmos.fun` |
| Explorer | `https://testnet-explorer.arithmos.fun` |
| Testnet bridge | [testnet-bridge.arithmos.fun](https://testnet-bridge.arithmos.fun): a testnet Ledger with no wallet needed. Claim tETH, tUSD and tARITHM, send them between Ledgers and bridge them to Ethereum's Hegotá devnet-0 (Chain ID `705632405`) and back. Every action is signed with an ML-DSA-87 key. |

| Contract | Chain | Address |
| --- | --- | --- |
| Bridge | Arithmos Testnet | `0xa1b96770ff265Fc98D8ecee71C865aA73F60CA76` |
| Bridge | Hegotá devnet-0 | `0xBa2F638d2614E3BC26253605E3C43994458cD33D` |
| tUSD | Hegotá devnet-0 | `0xB23dc6C7b0c80870EB342505b6Aa92fe7b1082Ab` |
| tARITHM (ERC-20) | Hegotá devnet-0 | `0xD0A2a57b8c7F30B90922aB5956bD013E7130c88B` |
| tETH (ERC-20) | Arithmos Testnet | `0x2dE00BD78f1b9c3E8B501FafEAbF44FD86f2b716` |
| tUSD (ERC-20) | Arithmos Testnet | `0x189745bA4a89496c6D17aC61033ce9c2fe4cF111` |

Testnet coins have no value. Hegotá devnets are temporary, so the bridge is deployed again when devnet-0 shuts down.

---

## Arithmos AI

**Arithmos AI. Aristotle-powered reasoning.** One form: write a prompt, upload a file, or pick a file from GitHub. The AI works out the task type and routes it.

```mermaid
flowchart TD
    IN["Prompt, file upload,<br/>or GitHub file"] --> CL{"Task type and<br/>supported source?"}
    CL -->|"Supported (incl. Solidity first)"| AR["Aristotle"]
    CL -->|"Not supported by Aristotle"| AG["Arithmos Agent"]
    AR --> RES["Result"]
    AG --> RES
    AG -.->|"Proposed fix"| DIFF["Full diff + file list"]
    DIFF -->|"Explicit approval"| PR["New branch, one commit,<br/>Draft PR"]
```

- Sign in with GitHub (OAuth + PKCE). Repository access is granted separately through the GitHub App.
- Code changes are never written to the default branch: you see the full diff first, then approve, and a Draft PR is opened. Workflows are never modified and nothing is auto-merged.
- Arithmos is independent and is not an official product of Harmonic or Aristotle.

---

## ArithmLedger / Markets

ArithmLedger is a chain-agnostic bridge layer: assets on a **source chain** are locked in a source vault and mirrored 1:1 as 18-decimal tokens on Arithmos, then returned the same way. Each market is identified by its exact source token contract.

**Robinhood Chain (4663) is the first live source chain.** Any team can bring its own chain: [developers.arithmos.fun](https://developers.arithmos.fun) covers source-chain setup, Shield, Unshield, the contracts, attestors, and deployment.

| Robinhood Chain (4663) | Address |
| --- | --- |
| Market vault (V3, ownerless) | [`0x8888da0d17469eD2e4498Cc4415224E669Bc8888`](https://robinhoodchain.blockscout.com/address/0x8888da0d17469eD2e4498Cc4415224E669Bc8888) |
| Source and full contract list | [arithmos-bridge](https://github.com/arithmos-labs/arithmos-bridge#robinhood-chain-4663) |

V3 is live. V1 (Robinhood Chain only) and V2 (the mainnet test release, which kept an owner and an emergency sweep) are retired; V3 has no owner, no pause and no upgrade. [Why each version was retired](https://github.com/arithmos-labs/arithmos-bridge#robinhood-chain-4663).

```mermaid
sequenceDiagram
    autonumber
    participant U as User (EOA)
    participant RV as Source vault<br/>(source chain)
    participant AT as Attestors (2-of-3)
    participant RL as Relayer
    participant GW as MarketBridgeGateway<br/>(Arithmos)
    participant UV as UserVault<br/>(Arithmos)

    U->>RV: Shield (deposit market token)
    AT->>RV: Verify final deposit event
    AT-->>RL: Signed attestations
    RL->>GW: Submit proof (relayer pays Arithmos gas)
    GW->>UV: Mint mirror token (net of 1% fee)
    U->>GW: Unshield (return request)
    AT->>GW: Verify final return event
    RL->>RV: Release source token to user
    Note over RV,UV: Live today with Robinhood Chain as the source chain
```

- **Build your own bridge:** deploy a source vault on your chain, run independent attestors, and register markets. Start at [developers.arithmos.fun](https://developers.arithmos.fun).
- **Live on Robinhood Chain:** PonsFamily tokens and an allowlist of Robinhood tokenized stocks, plus WETH and USDG (tokens with fewer than 18 decimals use a 1:1 decimal wrapper).
- 1% source-side bridge fee: 0.20% creator, 0.50% eligible backers, 0.30% Foundation. UserVault-to-UserVault transfers on Arithmos have no bridge fee.
- **Add Backing** creates a backing position with a minimum seven-day lock.

---

## Links

| | |
| --- | --- |
| Launch app | https://app.arithmos.fun |
| Website | https://arithmos.fun |
| Arithmos AI | https://ai.arithmos.fun |
| Markets / ArithmLedger | https://markets.arithmos.fun |
| Documentation | https://docs.arithmos.fun |
| Developers | https://developers.arithmos.fun |
| Explorer | https://explorer.arithmos.fun |
| Validator Workspace | https://validators.arithmos.fun |
| RPC | https://rpc.arithmos.fun |
| Testnet faucet | https://faucet.arithmos.fun |
| Testnet bridge | https://testnet-bridge.arithmos.fun |
| Changelog | https://github.com/arithmos-labs/changelog ([Atom feed](https://github.com/arithmos-labs/changelog/releases.atom)) |
| X | https://x.com/arithmosfun |
| Telegram | https://t.me/arithmosfun |

<sub>Arithmos is independent. It is not affiliated with, endorsed by, or operated by Harmonic, Aristotle or Robinhood.</sub>
