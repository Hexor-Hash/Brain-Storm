# Brain-Storm Smart Contracts

Soroban smart contracts powering the Brain-Storm education platform on the Stellar network.

## Contract Index

| Contract | Purpose | Source |
|---|---|---|
| [Analytics](./analytics/README.md) | On-chain progress tracking | `analytics/src/lib.rs` |
| [Token (BST)](./token/README.md) | Reward token with vesting & staking | `token/src/lib.rs` |
| [Certificate](./certificate/README.md) | Soulbound credential NFTs | `certificate/src/lib.rs` |
| [Governance](./governance/README.md) | Proposal & voting system | `governance/src/lib.rs` |
| [Shared / RBAC](./shared/README.md) | Role-based access control | `shared/src/lib.rs` |
| [Badges](./badges/README.md) | Achievement badges | `badges/src/lib.rs` |
| [Reputation](./reputation/README.md) | Reputation scoring with decay | `reputation/src/lib.rs` |
| [NFT](./nft/README.md) | Course NFTs with royalties | `nft/src/lib.rs` |
| [Scholarship Fund](./scholarship_fund/README.md) | Community scholarship pool | `scholarship_fund/src/lib.rs` |
| [Grants](./grants/README.md) | Milestone-based grant disbursement | `grants/src/lib.rs` |
| [Liquidity Pool](./liquidity_pool/README.md) | BST/XLM AMM pool | `liquidity_pool/src/lib.rs` |
| [Buyback](./buyback/README.md) | Automated BST buyback | `buyback/src/lib.rs` |
| [Royalty Distribution](./royalty_distribution/README.md) | Course revenue splitting | `royalty_distribution/src/lib.rs` |
| [Credential Metadata](./credential_metadata/README.md) | Off-chain metadata anchoring | `credential_metadata/src/lib.rs` |
| [Token Restrictions](./token_restrictions/README.md) | Transfer whitelist/blacklist | `token_restrictions/src/lib.rs` |

## Quick Start

```bash
# Build all contracts
rustup target add wasm32-unknown-unknown
./scripts/build.sh

# Run all tests
cargo test --workspace

# Deploy a contract to testnet
./scripts/deploy.sh testnet analytics
```

## Architecture

See [docs/contract-interfaces.md](../docs/contract-interfaces.md) for the full contract reference and [docs/contracts.md](../docs/contracts.md) for the interaction guide.

```
                ┌──────────────────────────────────────────────┐
                │              Brain-Storm Platform             │
                │  Next.js Frontend  ◄──►  NestJS Backend      │
                └──────────────────┬───────────────────────────┘
                                   │ stellar-sdk
                    ┌──────────────▼──────────────────────────┐
                    │           Soroban Contracts              │
                    │                                          │
                    │  ┌──────────┐  ┌──────────┐  ┌───────┐  │
                    │  │Analytics │  │Certificate│  │Token  │  │
                    │  └────┬─────┘  └─────┬─────┘  └───┬───┘  │
                    │       │              │             │      │
                    │  ┌────▼─────────────▼─────────────▼───┐  │
                    │  │         Shared / RBAC               │  │
                    │  └────────────────────────────────────┘  │
                    │                                          │
                    │  ┌──────────┐  ┌────────┐  ┌─────────┐  │
                    │  │Governance│  │Badges  │  │Reputation│  │
                    │  └──────────┘  └────────┘  └─────────┘  │
                    │                                          │
                    │  ┌──────────┐  ┌────────┐  ┌─────────┐  │
                    │  │  Grants  │  │  NFT   │  │Liquidity │  │
                    │  └──────────┘  └────────┘  │  Pool   │  │
                    │                             └─────────┘  │
                    └──────────────────────────────────────────┘
```

## Common Patterns

All contracts share these conventions:

- **Initialization**: `initialize(admin: Address)` — one-time, panics on double-call.
- **Admin rotation**: `set_admin(new_admin)` gated by current admin's `require_auth()`.
- **Auth**: Every mutating function calls `address.require_auth()` before reading storage.
- **Events**: Published via `env.events().publish(topics, data)`.
- **Storage**: Instance storage for admin/config; persistent storage for user data with TTL extension.

## Security Notes

- Admin keys should use a hardware wallet or Stellar multisig account.
- Certificates and badges are soulbound — `transfer` always panics.
- The Token contract has a reentrancy guard (`Locked` key).
- `overflow-checks = true` is set in all contract `Cargo.toml` release profiles.

See [Security Considerations](../docs/contract-interfaces.md#security-considerations) for the full guide.
