# Contract Upgrade Guide

Step-by-step guide for upgrading Brain-Storm Soroban smart contracts in-place using Soroban's `update_current_contract_wasm` mechanism.

## Table of Contents

1. [Overview](#overview)
2. [Prerequisites](#prerequisites)
3. [Quick Upgrade (Shared contract only)](#quick-upgrade-shared-contract-only)
4. [Governance-Gated Upgrade](#governance-gated-upgrade)
5. [Storage Migration](#storage-migration)
6. [Per-Contract Upgrade Notes](#per-contract-upgrade-notes)
7. [Verification Steps](#verification-steps)
8. [Rollback Procedure](#rollback-procedure)
9. [Upgrade History Template](#upgrade-history-template)

---

## Overview

Soroban contracts are upgraded by:
1. Compiling a new WASM binary.
2. Uploading the WASM to the Stellar network (creates an on-chain WASM entry).
3. Calling a contract function that invokes `env.deployer().update_current_contract_wasm(new_hash)`.

The contract **address** never changes. Storage is **preserved** across upgrades. Only the executable code is replaced.

Brain-Storm has two upgrade paths:

| Path | Contracts | Authority |
|---|---|---|
| **Admin direct** | `shared` | Admin key alone |
| **Governance-gated** | All others | Community vote + admin approval + timelock |

---

## Prerequisites

```bash
# Stellar CLI v21.5.0+
stellar --version

# Rust wasm target
rustup target add wasm32-unknown-unknown

# Environment variables
export STELLAR_NETWORK=testnet
export ADMIN_SECRET_KEY=S...
export ADMIN_ADDRESS=G...
export GOVERNANCE_CONTRACT_ID=C...
```

---

## Quick Upgrade (Shared contract only)

Use this for the `shared` contract when a governance vote is not required (e.g., bug fixes pre-mainnet).

```bash
# 1. Build the new WASM
cargo build --release --target wasm32-unknown-unknown \
  -p brain-storm-shared

# 2. Upload WASM to the network; capture the hash
NEW_HASH=$(stellar contract upload \
  --wasm target/wasm32-unknown-unknown/release/brain_storm_shared.wasm \
  --source $ADMIN_SECRET_KEY \
  --network $STELLAR_NETWORK)

echo "New WASM hash: $NEW_HASH"

# 3. Call upgrade on the shared contract
stellar contract invoke \
  --id $SHARED_CONTRACT_ID \
  --source $ADMIN_SECRET_KEY \
  --network $STELLAR_NETWORK \
  -- upgrade \
  --admin $ADMIN_ADDRESS \
  --new_wasm_hash $NEW_HASH
```

---

## Governance-Gated Upgrade

Required for all production contract upgrades on mainnet.

### Step 1 — Build and upload WASM

```bash
# Build target contract (e.g., token)
cargo build --release --target wasm32-unknown-unknown \
  -p brain-storm-token

# Upload; note the hash
NEW_HASH=$(stellar contract upload \
  --wasm target/wasm32-unknown-unknown/release/brain_storm_token.wasm \
  --source $ADMIN_SECRET_KEY \
  --network $STELLAR_NETWORK)
```

### Step 2 — Submit upgrade proposal

```bash
# Current ledger: check with stellar ledger info
CURRENT_LEDGER=$(stellar ledger info --network $STELLAR_NETWORK | jq .sequence)

# Vote for 7 days (~120960 ledgers at 5s/ledger)
VOTING_END=$((CURRENT_LEDGER + 120960))

# Timelock 24 hours after voting ends (~17280 ledgers)
TIMELOCK=$((VOTING_END + 17280))

stellar contract invoke \
  --id $GOVERNANCE_CONTRACT_ID \
  --source $ADMIN_SECRET_KEY \
  --network $STELLAR_NETWORK \
  -- propose_upgrade \
  --proposer $ADMIN_ADDRESS \
  --contract_address $TOKEN_CONTRACT_ID \
  --new_wasm_hash $NEW_HASH \
  --description "Token: fix vesting cliff calculation edge case (see audit-2026-06.pdf)" \
  --voting_end_ledger $VOTING_END \
  --timelock_ledger $TIMELOCK
```

### Step 3 — Community voting

Token holders vote during the voting window:

```bash
# Vote in favor
stellar contract invoke \
  --id $GOVERNANCE_CONTRACT_ID \
  --source $VOTER_SECRET_KEY \
  --network $STELLAR_NETWORK \
  -- vote_upgrade \
  --voter $VOTER_ADDRESS \
  --upgrade_id $UPGRADE_ID \
  --support true
```

### Step 4 — Admin approval (after quorum)

```bash
stellar contract invoke \
  --id $GOVERNANCE_CONTRACT_ID \
  --source $ADMIN_SECRET_KEY \
  --network $STELLAR_NETWORK \
  -- approve_upgrade \
  --upgrade_id $UPGRADE_ID
```

### Step 5 — Execute (after timelock)

```bash
# Wait until current_ledger > timelock_ledger, then execute
stellar contract invoke \
  --id $GOVERNANCE_CONTRACT_ID \
  --network $STELLAR_NETWORK \
  -- execute_upgrade \
  --upgrade_id $UPGRADE_ID
```

---

## Storage Migration

If the new WASM introduces **new storage keys**, you must initialize them after the upgrade. Existing keys are unaffected.

### Pattern: lazy initialization

```rust
// In the new contract's any mutating function, lazily initialize new keys:
pub fn some_function(env: Env, ...) {
    // Migrate: initialize new key if it doesn't exist yet
    if !env.storage().instance().has(&DataKey::NewConfig) {
        env.storage().instance().set(&DataKey::NewConfig, &DefaultConfig::default());
    }
    // ... rest of function
}
```

### Pattern: explicit migration function

```rust
// Add a one-time migration function, callable once after upgrade
pub fn migrate_v2(env: Env, admin: Address) {
    admin.require_auth();
    let stored_admin: Address = env.storage().instance().get(&DataKey::Admin).unwrap();
    assert!(admin == stored_admin);
    assert!(
        !env.storage().instance().has(&DataKey::MigrationDone),
        "Already migrated"
    );
    // initialize new storage structures...
    env.storage().instance().set(&DataKey::MigrationDone, &true);
}
```

Call `migrate_v2` immediately after `execute_upgrade`:

```bash
stellar contract invoke \
  --id $CONTRACT_ID \
  --source $ADMIN_SECRET_KEY \
  --network $STELLAR_NETWORK \
  -- migrate_v2 \
  --admin $ADMIN_ADDRESS
```

---

## Per-Contract Upgrade Notes

### Analytics

- New aggregate keys (`DailyStats`, `WeeklyStats`, etc.) are initialized lazily on first access.
- `StudentCourses` and `CourseStudents` secondary indexes do not need migration — they rebuild as `record_progress` is called.

### Token

- `VestingV2` keys coexist with legacy `Vesting` keys. No migration needed; both are read independently.
- `BurnStats` defaults to `{total_burned: 0, burn_count: 0}` if missing.

### Certificate

- `CertificateMetadata` keys are optional — missing metadata is returned as `None`, no migration needed.

### Governance

- Existing proposals and votes survive upgrade unchanged.
- If `TimelockExpiry` is a new key in your upgrade, initialize it with 0 for existing upgrade proposals.

### Liquidity Pool

- If `MiningConfig` is added in an upgrade, initialize via a new `set_mining_config` call after upgrade.
- `EmergencyDrained` defaults to `false` if missing.

---

## Verification Steps

After every upgrade:

```bash
# 1. Confirm WASM hash matches your build artifact
stellar contract info \
  --id $CONTRACT_ID \
  --network $STELLAR_NETWORK

# 2. Smoke test key read functions
stellar contract invoke \
  --id $CONTRACT_ID \
  --network $STELLAR_NETWORK \
  -- get_admin

# 3. Run integration tests against testnet
cargo test --test integration_tests -- --network testnet

# 4. Check events were emitted correctly in Stellar Explorer
# https://stellar.expert/explorer/testnet/contract/$CONTRACT_ID
```

---

## Rollback Procedure

Soroban has no native rollback. To revert to a previous version:

1. Retrieve the previous WASM hash from the upgrade event log or your CI artifact store.
2. Submit a new governance upgrade proposal using the old hash as `new_wasm_hash`.
3. Follow the standard Governance-Gated Upgrade process.

Keep a `WASM_HISTORY.md` in your deployment repo:

```markdown
| Date       | Contract  | Old Hash | New Hash | Change Summary |
|------------|-----------|----------|----------|----------------|
| 2026-06-01 | token     | abc123   | def456   | Add VestingV2  |
```

---

## Upgrade History Template

Create `scripts/UPGRADE_HISTORY.md` and record every production upgrade:

```markdown
# Contract Upgrade History

## 2026-06-02 — Token Contract v1.1.0

- **Contract**: Token (BST)
- **Network**: testnet
- **Old WASM hash**: `<hash>`
- **New WASM hash**: `<hash>`
- **Governance proposal ID**: 1
- **Timelock expired**: ledger 700000
- **Changes**: Added VestingScheduleV2 with step vesting support
- **Migration**: None required (lazy init)
- **Auditor**: Internal review
- **Executed by**: `GADMIN...`
```
