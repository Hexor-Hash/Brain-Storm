# Token Restrictions Contract

Whitelist/blacklist and per-account transfer limit enforcement for BST tokens. Provides compliance and AML controls.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. |
| `get_admin()` | — | `Address` | Read current admin. |

### Whitelist

| Function | Auth | Returns | Description |
|---|---|---|---|
| `add_to_whitelist(admin, account)` | admin | — | Allow `account` to bypass transfer restrictions. |
| `remove_from_whitelist(admin, account)` | admin | — | Remove whitelist status. |
| `is_whitelisted(account)` | — | `bool` | Check whitelist status. |

### Blacklist

| Function | Auth | Returns | Description |
|---|---|---|---|
| `add_to_blacklist(admin, account)` | admin | — | Block `account` from all token transfers. |
| `remove_from_blacklist(admin, account)` | admin | — | Remove blacklist status. |
| `is_blacklisted(account)` | — | `bool` | Check blacklist status. |

### Transfer Limits

| Function | Auth | Returns | Description |
|---|---|---|---|
| `set_transfer_limit(admin, account, limit)` | admin | — | Set maximum single-transfer amount for `account`. |
| `get_transfer_limit(account)` | — | `Option<i128>` | Read current limit. |
| `check_transfer_allowed(from, to, amount)` | — | `bool` | Validate a transfer against all restrictions. |

### Approval Workflow

| Function | Auth | Returns | Description |
|---|---|---|---|
| `request_approval(from, to, amount)` | from | — | Request admin approval for an over-limit transfer. |
| `approve_transfer(admin, from, to)` | admin | — | Approve a pending transfer request. |
| `deny_transfer(admin, from, to)` | admin | — | Deny a pending transfer request. |

### Emergency

| Function | Auth | Returns | Description |
|---|---|---|---|
| `set_emergency_override(admin, enabled)` | admin | — | When enabled, all transfers are blocked platform-wide. |
| `is_emergency_override()` | — | `bool` | Read emergency override state. |

### Logs

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_restriction_log(log_id)` | — | `Option<RestrictionLogEntry>` | Read a restriction event log entry. |
| `get_log_count()` | — | `u64` | Total log entries. |

## Data Types

```rust
pub struct RestrictionLogEntry {
    pub id: u64,
    pub account: Address,
    pub action: Symbol,   // "wl_add" | "bl_add" | "limit" | "appr" | "emrg"
    pub timestamp: u64,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("restrict", "wl_add")` | `(account: Address)` | On `add_to_whitelist` |
| `("restrict", "bl_add")` | `(account: Address)` | On `add_to_blacklist` |
| `("restrict", "limit")` | `(account: Address, limit: i128)` | On `set_transfer_limit` |
| `("restrict", "appr")` | `(from: Address, to: Address)` | On `approve_transfer` |
| `("restrict", "emrg")` | `(enabled: bool)` | On `set_emergency_override` |

## Usage Examples

### Add a whitelisted address (CLI)

```bash
stellar contract invoke \
  --id $TOKEN_RESTRICTIONS_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- add_to_whitelist \
  --admin $ADMIN_ADDRESS \
  --account $TRUSTED_ADDRESS
```

### Set a transfer limit (CLI)

```bash
stellar contract invoke \
  --id $TOKEN_RESTRICTIONS_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- set_transfer_limit \
  --admin $ADMIN_ADDRESS \
  --account $USER_ADDRESS \
  --limit 5000000000
```

### Check transfer is allowed (CLI)

```bash
stellar contract invoke \
  --id $TOKEN_RESTRICTIONS_CONTRACT_ID \
  --network testnet \
  -- check_transfer_allowed \
  --from $SENDER_ADDRESS \
  --to $RECIPIENT_ADDRESS \
  --amount 1000000000
```

### Cross-contract transfer gate (Rust)

```rust
// In the Token contract, before completing a transfer:
let allowed: bool = env.invoke_contract(
    &restrictions_contract_id,
    &Symbol::new(&env, "check_transfer_allowed"),
    vec![&env, from.into_val(&env), to.into_val(&env), amount.into_val(&env)],
);
assert!(allowed, "Transfer blocked by restriction contract");
```

## Security Considerations

- **Blacklist takes precedence**: A blacklisted address is blocked even if also whitelisted.
- **Emergency override**: `set_emergency_override(true)` blocks all transfers. This is a break-glass mechanism; use sparingly.
- **Audit log**: Every restriction action is written to an immutable log. Use `get_restriction_log` / `get_log_count` for compliance auditing.
- **Approval workflow**: Large transfers can be required to go through an approval queue, reducing the blast radius of a compromised key.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `Whitelist(Address)` | `bool` | Instance | Whitelist flag per account |
| `Blacklist(Address)` | `bool` | Instance | Blacklist flag per account |
| `TransferLimit(Address)` | `i128` | Instance | Max transfer per account |
| `PendingApprovals(Address, Address)` | `i128` | Instance | `(from, to)` → pending amount |
| `EmergencyOverride` | `bool` | Instance | Platform-wide transfer freeze |
| `RestrictionLog(u64)` | `RestrictionLogEntry` | Persistent | Audit log entries |
| `LogCount` | `u64` | Instance | Log entry counter |
