# Buyback Contract

Automated BST token buyback mechanism. Purchases BST from the DEX when the price falls below a configured threshold, supporting price stability.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin, token_contract, oracle_contract, dex_contract)` | none | — | One-time setup. Links token, oracle, and DEX contracts. |
| `get_admin()` | — | `Address` | Read current admin. |
| `set_buyback_config(admin, config)` | admin | — | Update buyback parameters. |
| `deposit_reserve(admin, amount)` | admin | — | Fund the buyback reserve with XLM. |
| `withdraw_reserve(admin, amount)` | admin | — | Withdraw unused XLM from the reserve. |

### Buyback Operations

| Function | Auth | Returns | Description |
|---|---|---|---|
| `trigger_buyback(caller)` | caller | `i128` | Execute a buyback if conditions are met. Returns BST amount purchased. |
| `get_buyback_config()` | — | `BuybackConfig` | Read current configuration. |
| `get_buyback_analytics()` | — | `BuybackAnalytics` | Aggregate buyback statistics. |
| `get_buyback_history(start_index, limit)` | — | `Vec<BuybackRecord>` | Paginated buyback history. |
| `get_reserve_balance()` | — | `i128` | Read current XLM reserve. |
| `get_total_buyback_amount()` | — | `i128` | Total BST bought back to date. |

## Data Types

```rust
pub struct BuybackConfig {
    pub enabled: bool,
    pub price_threshold: i128,     // trigger when BST price <= this value
    pub max_buyback_amount: i128,  // max BST to buy per operation
    pub min_reserve_balance: i128, // reserve floor before buying
    pub buyback_interval: u32,     // minimum ledgers between buybacks
    pub dex_pool_id: BytesN<32>,   // target DEX pool
}

pub struct BuybackRecord {
    pub timestamp: u64,
    pub ledger: u32,
    pub bst_price: i128,
    pub amount_bought: i128,
    pub xlm_spent: i128,
    pub trigger_reason: Symbol,
}

pub struct BuybackAnalytics {
    pub total_buybacks: u32,
    pub total_bst_bought: i128,
    pub total_xlm_spent: i128,
    pub average_price: i128,
    pub last_buyback_timestamp: u64,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("buyback", "exec")` | `(bst_price: i128, amount_bought: i128, xlm_spent: i128)` | On successful `trigger_buyback` |
| `("buyback", "config")` | `(admin: Address)` | On `set_buyback_config` |

## Usage Examples

### Configure buyback (CLI)

```bash
stellar contract invoke \
  --id $BUYBACK_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- set_buyback_config \
  --admin $ADMIN_ADDRESS \
  --enabled true \
  --price_threshold 5000000 \
  --max_buyback_amount 10000000000 \
  --min_reserve_balance 1000000000 \
  --buyback_interval 1000
```

### Trigger a buyback (CLI)

```bash
stellar contract invoke \
  --id $BUYBACK_CONTRACT_ID \
  --source keeper \
  --network testnet \
  -- trigger_buyback \
  --caller $KEEPER_ADDRESS
```

### Check analytics (CLI)

```bash
stellar contract invoke \
  --id $BUYBACK_CONTRACT_ID \
  --network testnet \
  -- get_buyback_analytics
```

## Security Considerations

- **Interval guard**: `trigger_buyback` panics if called before `buyback_interval` ledgers have passed since the last buyback, preventing reserve drain by rapid successive calls.
- **Reserve floor**: The contract checks `min_reserve_balance` before executing; it will not drain the reserve to zero.
- **Price oracle**: Price is fetched from the linked oracle contract. Ensure the oracle uses a time-weighted average to resist manipulation.
- **Enable flag**: Set `enabled = false` to disable all buybacks without removing configuration.
- **Admin key**: `deposit_reserve` and `withdraw_reserve` are admin-only to prevent unauthorized fund movements.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `TokenContract` | `Address` | Instance | BST token contract |
| `OracleContract` | `Address` | Instance | Price oracle |
| `DexContract` | `Address` | Instance | DEX contract for purchases |
| `BuybackConfig` | `BuybackConfig` | Instance | Buyback parameters |
| `BuybackHistory(u32)` | `BuybackRecord` | Persistent | Historical buyback records |
| `TotalBuybackAmount` | `i128` | Instance | Cumulative BST purchased |
| `BuybackReserve` | `i128` | Instance | Available XLM for buybacks |
| `LastBuybackLedger` | `u32` | Instance | Ledger of last buyback |
