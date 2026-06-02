# Smart Contract Security Considerations

Security guide for Brain-Storm Soroban contracts. Read this before deploying to mainnet.

## Table of Contents

1. [Admin Key Management](#admin-key-management)
2. [Authentication Model](#authentication-model)
3. [Reentrancy Protection](#reentrancy-protection)
4. [Integer Arithmetic](#integer-arithmetic)
5. [Storage TTL](#storage-ttl)
6. [Soulbound Tokens](#soulbound-tokens)
7. [Oracle & DEX Risks](#oracle--dex-risks)
8. [Upgrade Security](#upgrade-security)
9. [Emergency Procedures](#emergency-procedures)
10. [Audit Checklist](#audit-checklist)

---

## Admin Key Management

Every contract stores a single `Admin` address in instance storage. This key controls:

- Minting tokens and certificates
- Approving grants, scholarships, and milestone releases
- Configuring buyback, pool, and royalty parameters
- Upgrading contract WASM

**Recommendations:**

- Use a **hardware wallet** (Ledger) for the admin key on testnet and mainnet.
- For production, use a **Stellar multi-sig account** (e.g., 2-of-3 signers) as the admin address.
- Rotate the admin key via `set_admin(new_admin)` if compromise is suspected.
- Store the admin key in a secrets manager (AWS Secrets Manager, HashiCorp Vault) — never in source code or `.env` files committed to git.

```bash
# Rotate admin key
stellar contract invoke \
  --id $CONTRACT_ID \
  --source current-admin \
  --network testnet \
  -- set_admin \
  --new_admin $NEW_ADMIN_ADDRESS
```

---

## Authentication Model

All Soroban contracts use `address.require_auth()` to enforce caller identity. This means:

- The transaction must be signed by the `address` private key, **or**
- The address must have authorized the operation via `AuthorizedInvocation` in the transaction envelope.

**What this prevents:**
- Impersonation — you cannot call `mint(admin, ...)` unless you own the admin key.
- Replay attacks — Soroban nonces prevent transaction replay.

**What this does NOT prevent:**
- Admin key compromise — if the admin private key is leaked, the attacker has full control.
- Malicious front-end — verify contract calls server-side; never trust the client to construct critical transactions.

---

## Reentrancy Protection

The **Token contract** uses a `Locked` storage key as a reentrancy guard:

```rust
fn acquire_lock(env: &Env) {
    let locked: bool = env.storage().instance().get(&DataKey::Locked).unwrap_or(false);
    assert!(!locked, "reentrant call");
    env.storage().instance().set(&DataKey::Locked, &true);
}
```

This guard is applied around `mint`, `burn`, `transfer`, `transfer_from`, and vesting operations.

**Other contracts** do not implement a reentrancy guard because they do not make cross-contract token calls within state-mutating functions. If you extend any contract to call external contracts mid-execution, add a reentrancy guard.

---

## Integer Arithmetic

All contracts compile with `overflow-checks = true` in the release profile:

```toml
[profile.release]
overflow-checks = true
```

This causes integer overflow/underflow to panic at runtime rather than wrap, preventing silent arithmetic bugs.

**Additional checks in code:**
- Token `mint` checks `total_supply + amount <= MAX_SUPPLY` before minting.
- Progress percentages are validated to be `0 ≤ pct ≤ 100`.
- Royalty splits are validated to sum to 100.
- Scholarship approval checks `amount_requested ≤ fund_balance`.

---

## Storage TTL

Soroban persistent storage entries expire after a number of ledgers unless their TTL is extended. The Analytics and Grants contracts use TTL constants:

```rust
const TTL_THRESHOLD: u32 = 100;  // extend when TTL drops below this
const TTL_EXTEND_TO: u32 = 500;  // extend to this many ledgers
```

TTL extension is called automatically inside `record_progress` and grant operations. However:

- **Long-dormant accounts**: If a student does not interact with the Analytics contract for an extended period, their persistent progress records may expire.
- **Backend responsibility**: The backend service should proactively call `extend_ttl` on important records (e.g., active certificates, grant records) via the Stellar CLI or SDK.

```bash
# Manually extend TTL for a persistent entry
stellar contract extend \
  --id $CONTRACT_ID \
  --durability persistent \
  --key "Progress(STUDENT_ADDRESS, COURSE_ID)" \
  --ledgers-to-extend 100000 \
  --network testnet
```

---

## Soulbound Tokens

Certificate and Badge contracts disable `transfer` by always panicking:

```rust
pub fn transfer(_env: Env, _from: Address, _to: Address, _amount: i128) {
    panic!("Certificates are soulbound and non-transferable");
}
```

This prevents:
- Secondary market circumvention of credentials.
- Credential farming (buying credentials from someone who earned them).

**Note**: Burning is allowed in the Badges contract so owners can revoke their own badges.

---

## Oracle & DEX Risks

The **Buyback** contract reads price data from an external oracle contract and executes trades on a DEX contract. Risks:

| Risk | Mitigation |
|---|---|
| Oracle price manipulation | Use a time-weighted average price (TWAP) oracle, not a spot price. |
| Flash loan attack | The `buyback_interval` throttle prevents multiple buybacks in the same ledger. |
| DEX rug / liquidity drain | Set `min_reserve_balance` so the buyback never drains the entire XLM reserve. |
| Oracle contract compromise | The oracle address is stored in admin-controlled storage — rotate it via `set_oracle_contract` if compromised. |

---

## Upgrade Security

Contract upgrades are governed by a two-step process:

1. **Governance vote** — token holders vote on `UpgradeProposalRecord` via the Governance contract.
2. **Admin approval gate** — admin calls `approve_upgrade` after quorum is reached.
3. **Timelock** — execution is blocked until `timelock_ledger` passes, giving stakeholders a challenge window.
4. **WASM replacement** — `execute_upgrade` calls `env.deployer().update_current_contract_wasm(new_wasm_hash)`.

**Pre-upgrade checklist:**

- [ ] New WASM built from a tagged, audited commit.
- [ ] New WASM hash verified against the CI build artifact (sha256).
- [ ] Storage migration logic included in the new WASM if new keys are introduced.
- [ ] Upgrade proposal description includes the diff summary and audit report link.
- [ ] Timelock is set to at least 24 hours of ledger time (≈ 17,280 ledgers at 5s/ledger).

**Rollback:**
Soroban does not natively support rollback. To revert, submit a new upgrade proposal pointing to the previous WASM hash.

---

## Emergency Procedures

### Token Restrictions — Global Freeze

```bash
# Freeze all BST transfers immediately
stellar contract invoke \
  --id $TOKEN_RESTRICTIONS_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- set_emergency_override \
  --admin $ADMIN_ADDRESS \
  --enabled true
```

### Liquidity Pool — Emergency Drain

```bash
# Drain all pool reserves to admin (irreversible)
stellar contract invoke \
  --id $LIQUIDITY_POOL_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- emergency_drain \
  --admin $ADMIN_ADDRESS
```

### Token — Pause Minting

There is no global pause on the Token contract. To stop minting, rotate `admin` to a burn address:

```bash
stellar contract invoke \
  --id $TOKEN_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- set_admin \
  --new_admin GAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAWHF
```

> This is irreversible. Prefer rotating to a multi-sig with a high signing threshold.

---

## Audit Checklist

Before mainnet deployment, verify:

- [ ] All `require_auth()` calls are present on every mutating function.
- [ ] No secrets or private keys are hardcoded in the WASM.
- [ ] Integer overflow checks are enabled (`overflow-checks = true`).
- [ ] `initialize` is idempotent-safe (panics on double-call).
- [ ] Reentrancy guard is in place for any function that calls external contracts.
- [ ] Soulbound transfer restrictions are tested in unit tests.
- [ ] TTL extension is applied to all long-lived persistent entries.
- [ ] Admin key is a hardware wallet or multi-sig account.
- [ ] Upgrade timelock is ≥ 24 hours of ledger time.
- [ ] All events are emitted with correct topics for off-chain indexers.
- [ ] Fuzz tests pass (`cargo test` in `fuzzing` modules).

See also: [Security Guidelines](./security-guidelines.md), [Security Audit](./security-audit.md)
