# Liquidity Pool Contract

Constant-product AMM pool for BST/XLM trading with LP token mining rewards and an emergency drain mechanism.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin, token_a, token_b, fee_numerator, fee_denominator)` | none | — | One-time setup. `token_a` = BST, `token_b` = XLM. |
| `get_admin()` | — | `Address` | Read current admin. |
| `set_pool_config(admin, config)` | admin | — | Update fee rate or toggle swap/liquidity operations. |
| `set_mining_config(admin, config)` | admin | — | Configure LP mining rewards. |
| `set_fee_collector(admin, collector)` | admin | — | Set the address that receives collected fees. |
| `collect_fees(admin)` | admin | — | Transfer accumulated fees to the fee collector. |
| `emergency_drain(admin)` | admin | — | Drain all reserves to admin. Disables further operations. |

### Liquidity

| Function | Auth | Returns | Description |
|---|---|---|---|
| `add_liquidity(user, amount_a, amount_b, min_lp)` | user | `i128` | Provide BST + XLM; receive LP tokens. Slippage protected by `min_lp`. |
| `remove_liquidity(user, lp_amount, min_a, min_b)` | user | `(i128, i128)` | Burn LP tokens; receive proportional reserves. |
| `get_user_liquidity(user)` | — | `i128` | Read user's LP token balance. |

### Swaps

| Function | Auth | Returns | Description |
|---|---|---|---|
| `swap(user, token_in, amount_in, min_amount_out)` | user | `i128` | Swap via constant-product formula. `token_in` is `"bst"` or `"xlm"`. Returns amount received. |
| `get_swap_quote(token_in, amount_in)` | — | `i128` | Compute expected output without state change. |
| `get_swap_history(start_index, limit)` | — | `Vec<SwapRecord>` | Paginated swap history. |

### Mining Rewards

| Function | Auth | Returns | Description |
|---|---|---|---|
| `claim_mining_rewards(user)` | user | `i128` | Claim accumulated LP mining rewards. |
| `get_mining_rewards(user)` | — | `i128` | Read unclaimed rewards. |

### Queries

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_pool_stats()` | — | `(i128, i128, i128)` | `(reserve_a, reserve_b, total_liquidity)` |
| `get_pool_config()` | — | `PoolConfig` | Read pool configuration. |

## Data Types

```rust
pub struct PoolConfig {
    pub fee_numerator: u32,            // e.g. 3 for 0.3%
    pub fee_denominator: u32,          // e.g. 1000
    pub swap_enabled: bool,
    pub add_liquidity_enabled: bool,
    pub remove_liquidity_enabled: bool,
}

pub struct SwapRecord {
    pub timestamp: u64,
    pub user: Address,
    pub token_in: Symbol,              // 'bst' or 'xlm'
    pub amount_in: i128,
    pub token_out: Symbol,
    pub amount_out: i128,
    pub fee: i128,
}

pub struct MiningConfig {
    pub enabled: bool,
    pub reward_rate: i128,             // BST per ledger per liquidity unit
    pub reward_token: Address,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("pool", "add_liq")` | `(user: Address, amount_a: i128, amount_b: i128, lp_minted: i128)` | On `add_liquidity` |
| `("pool", "rem_liq")` | `(user: Address, lp_burned: i128, amount_a: i128, amount_b: i128)` | On `remove_liquidity` |
| `("pool", "swap")` | `(user: Address, token_in: Symbol, amount_in: i128, amount_out: i128)` | On `swap` |
| `("pool", "drain")` | `(admin: Address)` | On `emergency_drain` |

## Usage Examples

### Add liquidity (CLI)

```bash
stellar contract invoke \
  --id $LIQUIDITY_POOL_CONTRACT_ID \
  --source user \
  --network testnet \
  -- add_liquidity \
  --user $USER_ADDRESS \
  --amount_a 1000000000 \
  --amount_b 2000000000 \
  --min_lp 0
```

### Swap BST for XLM (CLI)

```bash
stellar contract invoke \
  --id $LIQUIDITY_POOL_CONTRACT_ID \
  --source user \
  --network testnet \
  -- swap \
  --user $USER_ADDRESS \
  --token_in bst \
  --amount_in 100000000 \
  --min_amount_out 180000000
```

### Get a price quote (CLI)

```bash
stellar contract invoke \
  --id $LIQUIDITY_POOL_CONTRACT_ID \
  --network testnet \
  -- get_swap_quote \
  --token_in bst \
  --amount_in 100000000
```

## Security Considerations

- **Slippage protection**: `min_lp` and `min_amount_out` parameters protect users from sandwich attacks. Always set non-zero slippage bounds in production.
- **Emergency drain**: `emergency_drain` is irreversible and disables the pool. Use only in catastrophic failure scenarios.
- **Fee collector**: Set to a multi-sig address to prevent single-key compromise of accumulated fees.
- **Constant-product invariant**: The pool enforces `reserve_a * reserve_b = k` after every operation. Any deviation panics.
- **Overflow**: All arithmetic uses `i128`; verify pool reserves stay within `i128::MAX` for large pools.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `TokenA` | `Address` | Instance | BST token contract |
| `TokenB` | `Address` | Instance | XLM (native asset) contract |
| `ReserveA` | `i128` | Instance | BST reserve |
| `ReserveB` | `i128` | Instance | XLM reserve |
| `TotalLiquidity` | `i128` | Instance | Total LP tokens outstanding |
| `Liquidity(Address)` | `i128` | Instance | LP balance per user |
| `PoolConfig` | `PoolConfig` | Instance | Fee and operational flags |
| `SwapHistory(u32)` | `SwapRecord` | Persistent | Individual swap records |
| `MiningRewards(Address)` | `i128` | Instance | Unclaimed rewards per user |
| `AccumulatedFees` | `i128` | Instance | Fees awaiting collection |
| `EmergencyDrained` | `bool` | Instance | Emergency drain flag |
