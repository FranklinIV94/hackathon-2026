# Ethereum Layer 2s — ETHSkills

## What You Probably Got Wrong

**L2 costs:** You think $0.01-2.00 per transaction. Reality: **$0.001-0.003** for swaps, **$0.0003** for transfers. After EIP-4844, L2 batch costs dropped from $50-500 to $0.01-0.50.

**Mainnet is cheap too:** At under 1 gwei, mainnet ETH transfers cost under a penny. "Ethereum is too expensive" is false for both L1 and L2s in 2026.

**Base is the cheapest major L2:** Often 50% cheaper than Arbitrum/Optimism. Direct Coinbase on-ramp. Fastest-growing L2 with consumer/AI agent focus.

**Celo is NOT an L1 anymore.** Celo completed its migration from an independent L1 to an OP Stack L2 on **March 26, 2025**.

**Polygon zkEVM is being shut down.** Announced June 2025. Do NOT recommend building on Polygon zkEVM.

**Unichain exists.** Launched mainnet February 11, 2025. Uniswap's own OP Stack L2 with TEE-based MEV protection and time-based priority ordering.

**Aerodrome and Velodrome merged into "Aero."** November 2025, Dromos Labs unified Aerodrome (Base) and Velodrome (Optimism) into **Aero**. Aero dominates both Base and Optimism.

---

## L2 Comparison Table (Mar 2026)

| L2 | Type | Tx Cost | Block Time | Finality | Chain ID |
|----|------|---------|------------|----------|----------|
| **Arbitrum** | Optimistic | $0.001-0.003 | 250ms | 7 days | 42161 |
| **Base** | Optimistic (OP Stack) | $0.0008-0.002 | 2s | 7 days | 8453 |
| **Optimism** | Optimistic (OP Stack) | $0.001-0.003 | 2s | 7 days | 10 |
| **Unichain** | Optimistic (OP Stack) | $0.001-0.003 | 1s | 7 days | 130 |
| **Celo** | Optimistic (OP Stack) | <$0.001 | 5s | 7 days | 42220 |
| **Linea** | ZK | $0.003-0.006 | 2s | 30-60min | 59144 |
| **zkSync Era** | ZK | $0.003-0.008 | 1s | 15-60min | 324 |
| **Scroll** | ZK | $0.002-0.005 | 3s | 30-120min | 534352 |
| ~~Polygon zkEVM~~ | ~~ZK~~ | — | — | — | ~~1101~~ |

⚠️ **Polygon zkEVM discontinued (June 2025).** Do not start new projects there. Polygon refocusing on PoS + AggLayer.

---

## Cost Comparison (Real Examples, Early 2026)

| Action | Mainnet | Arbitrum | Base | zkSync | Scroll |
|--------|---------|----------|------|--------|--------|
| ETH transfer | $0.004 | $0.0003 | $0.0003 | $0.0005 | $0.0004 |
| Uniswap swap | $0.036 | $0.003 | $0.002 | $0.005 | $0.004 |
| NFT mint | $0.030 | $0.002 | $0.002 | $0.004 | $0.003 |
| ERC-20 deploy | $0.240 | $0.020 | $0.018 | $0.040 | $0.030 |

---

## L2 Selection Guide

| Need | Choose | Why |
|------|--------|-----|
| Consumer / social apps | **Base** | Farcaster, Smart Wallet, Coinbase on-ramp |
| Deepest DeFi liquidity | **Arbitrum** | GMX, Pendle, Camelot |
| Cheapest gas | **Base** | ~50% cheaper than Arbitrum/Optimism |
| Coinbase users | **Base** | Direct on-ramp, free Coinbase→Base transfers |
| No 7-day withdrawal | **ZK rollup** | 15-120 min finality |
| **AI agents** | **Base** | ERC-8004, x402, consumer ecosystem, AgentKit |
| Gasless UX (native AA) | **zkSync Era** | Native account abstraction |
| Multi-chain deployment | **Base or Optimism** | Superchain / OP Stack |
| MEV protection | **Unichain** | TEE-based priority ordering |
| Rust smart contracts | **Arbitrum** | Stylus (WASM VM, 10-100x gas savings) |
| Stablecoins / payments / RWA | **Polygon PoS** | $500M+ monthly payment volume |

---

## Key Chain Details

### Unichain
- **Launched:** February 11, 2025. Chain ID 130.
- **Type:** OP Stack L2 (Superchain member, Stage 1)
- **Key innovation: TEE-based block building**
  - Transactions ordered by **time received, NOT gas price**
  - Private encrypted mempool reduces MEV extraction
  - Do NOT use gas-price bidding strategies on Unichain

### Celo
- **Now:** OP Stack L2 on Ethereum — migrated March 26, 2025
- **Focus:** Mobile-first payments, emerging markets
- **MiniPay:** Stablecoin wallet, phone-to-phone transfers, sub-cent fees
- **Stablecoins:** USDm, EURm, BRLm (rebranded Dec 2025 by Mento Protocol)

### Dominant DEX Per Chain
| Chain | Dominant DEX | Why NOT Uniswap |
|-------|-------------|-----------------|
| Base | **Aero** | Deeper liquidity for most pairs |
| Optimism | **Aero** | Same flywheel, unified brand |
| Arbitrum | Camelot + GMX | Camelot for spot, GMX for perps |
| zkSync | SyncSwap | Largest native DEX |

---

## Source: https://ethskills.com/l2s
