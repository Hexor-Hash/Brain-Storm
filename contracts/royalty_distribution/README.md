# Royalty Distribution Contract

Configurable course revenue splitting between creators, contributors, and the platform. Revenue is accumulated per recipient and withdrawn on demand.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. |
| `get_admin()` | — | `Address` | Read current admin. |

### Split Configuration

| Function | Auth | Returns | Description |
|---|---|---|---|
| `set_royalty_split(admin, course_id, creator_pct, contributor_pct, platform_pct)` | admin | — | Define revenue split for a course. Percentages must sum to 100. |
| `get_royalty_split(course_id)` | — | `Option<RoyaltySplit>` | Read split configuration. |
| `set_royalty_recipient(admin, course_id, slot, recipient)` | admin | — | Assign an address to a split slot (0=creator, 1=contributor, 2=platform). |
| `get_royalty_recipient(course_id, slot)` | — | `Option<Address>` | Read recipient for a slot. |

### Distribution

| Function | Auth | Returns | Description |
|---|---|---|---|
| `distribute_royalty(admin, course_id, amount)` | admin | — | Distribute `amount` BST according to the course split. |
| `withdraw_royalty(recipient)` | recipient | `i128` | Withdraw accumulated balance. Returns amount withdrawn. |
| `get_royalty_balance(recipient)` | — | `i128` | Read accumulated balance for an address. |
| `get_payment_record(payment_id)` | — | `Option<RoyaltyPayment>` | Read a past distribution record. |
| `get_payment_count()` | — | `u64` | Total distributions performed. |

## Data Types

```rust
pub struct RoyaltySplit {
    pub course_id: u64,
    pub creator_percentage: u32,      // 0–100
    pub contributor_percentage: u32,  // 0–100
    pub platform_percentage: u32,     // 0–100
    // sum must equal 100
}

pub struct RoyaltyPayment {
    pub course_id: u64,
    pub amount: i128,
    pub timestamp: u64,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("royalty", "split")` | `(course_id: u64)` | On `set_royalty_split` |
| `("royalty", "dist")` | `(course_id: u64, amount: i128)` | On `distribute_royalty` |
| `("royalty", "wdraw")` | `(recipient: Address, amount: i128)` | On `withdraw_royalty` |

## Usage Examples

### Set a royalty split (CLI)

```bash
stellar contract invoke \
  --id $ROYALTY_DISTRIBUTION_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- set_royalty_split \
  --admin $ADMIN_ADDRESS \
  --course_id 1 \
  --creator_pct 70 \
  --contributor_pct 20 \
  --platform_pct 10
```

### Distribute revenue (CLI)

```bash
stellar contract invoke \
  --id $ROYALTY_DISTRIBUTION_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- distribute_royalty \
  --admin $ADMIN_ADDRESS \
  --course_id 1 \
  --amount 1000000000
```

### Withdraw accumulated royalties (CLI)

```bash
stellar contract invoke \
  --id $ROYALTY_DISTRIBUTION_CONTRACT_ID \
  --source instructor \
  --network testnet \
  -- withdraw_royalty \
  --recipient $INSTRUCTOR_ADDRESS
```

## Security Considerations

- **Split integrity**: `set_royalty_split` panics if `creator_pct + contributor_pct + platform_pct != 100`.
- **Recipient must be set**: `distribute_royalty` panics if any slot's recipient is not configured.
- **Withdraw authorization**: `withdraw_royalty` requires `require_auth()` from the recipient address.
- **Zero balance withdrawal**: Withdrawing with a zero balance is a no-op (returns 0), not a panic.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `RoyaltySplit(u64)` | `RoyaltySplit` | Instance | Split config per course |
| `RoyaltyRecipient(u64, u32)` | `Address` | Instance | `(course_id, slot)` → recipient |
| `RecipientCount(u64)` | `u32` | Instance | Number of slots per course |
| `RoyaltyBalance(Address)` | `i128` | Instance | Accumulated balance per recipient |
| `PaymentRecord(u64)` | `RoyaltyPayment` | Persistent | Historical payment records |
| `PaymentCount` | `u64` | Instance | Total payment counter |
