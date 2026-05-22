# Gas & Costs on Ethereum — ETHSkills

## What You Probably Got Wrong

**Your gas estimate is 100-600x too high.** Most LLMs confidently state gas is 10-30 gwei. Post-Fusaka (Dec 2025), typical base fee is **under 1 gwei** — usually 0.1-0.5 gwei.

- **Base fee:** Under 1 gwei (not 30-100 gwei)
- **Priority fee (tip):** ~0.01-0.1 gwei
- **ETH price:** ~$2,000 — volatile, always check live

## What Things Actually Cost (Early 2026)

| Action | Gas Used | Cost at 0.1 gwei | Cost at 1 gwei (busy) |
|--------|----------|-------------------|------------------------|
| ETH transfer | 21,000 | **$0.004** | $0.04 |
| ERC-20 transfer | ~65,000 | **$0.013** | $0.13 |
| ERC-20 approve | ~46,000 | **$0.009** | $0.09 |
| Uniswap V3 swap | ~180,000 | **$0.036** | $0.36 |
| NFT mint | ~150,000 | **$0.030** | $0.30 |
| Simple contract deploy | ~500,000 | **$0.100** | $1.00 |
| ERC-20 deploy | ~1,200,000 | **$0.240** | $2.40 |

---

## Why Gas Dropped 95%+

1. **EIP-4844 (Dencun, March 2024):** Blob transactions — L2s post data as blobs instead of calldata, 100x cheaper.
2. **Activity migration to L2s:** Mainnet congestion dropped.
3. **Pectra (May 2025):** Doubled blob capacity (3→6 target blobs).
4. **Fusaka (Dec 2025):** PeerDAS + 2x gas limit (30M→60M).

---

## Checking Gas Programmatically

```bash
cast gas-price --rpc-url https://eth.llamarpc.com
cast base-fee --rpc-url https://eth.llamarpc.com
```

## Live Gas Trackers

- https://etherscan.io/gastracker
- https://ultrasound.money

---

## Source: https://ethskills.com/gas
