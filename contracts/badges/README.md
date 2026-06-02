# Badges Contract

Issues soulbound achievement badges tied to badge type definitions. Badges cannot be transferred and can be burned by the owner.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. |
| `get_admin()` | — | `Address` | Read current admin. |

### Badge Types

| Function | Auth | Returns | Description |
|---|---|---|---|
| `create_badge_type(admin, badge_type, description)` | admin | — | Define a new badge category. |
| `get_badge_type(badge_type)` | — | `Option<BadgeTypeRecord>` | Read badge type definition. |

### Minting & Burning

| Function | Auth | Returns | Description |
|---|---|---|---|
| `mint_badge(admin, recipient, badge_type)` | admin | `u64` | Issue a badge; returns the badge ID. |
| `burn_badge(owner, badge_id)` | owner | — | Owner destroys their own badge. |
| `get_badge(id)` | — | `Option<BadgeRecord>` | Read badge by ID. |
| `get_badges_by_owner(owner)` | — | `Vec<BadgeRecord>` | All badges for an address. |
| `verify_badge(owner, badge_type)` | — | `bool` | Check if owner holds an un-burned badge of a type. |
| `is_burned(badge_id)` | — | `bool` | Check if a badge was burned. |

### Transfer (disabled)

```
transfer(...) → always panics: "Badges are soulbound"
```

## Data Types

```rust
pub struct BadgeRecord {
    pub id: u64,
    pub owner: Address,
    pub badge_type: Symbol,
    pub minted_at: u64,
}

pub struct BadgeTypeRecord {
    pub name: Symbol,
    pub description: String,
    pub total_minted: u32,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("badge", "mint")` | `(id: u64, recipient: Address, badge_type: Symbol)` | On `mint_badge` |
| `("badge", "burn")` | `(id: u64, owner: Address)` | On `burn_badge` |

## Usage Examples

### Create a badge type (CLI)

```bash
stellar contract invoke \
  --id $BADGES_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- create_badge_type \
  --admin $ADMIN_ADDRESS \
  --badge_type RUST_EXPERT \
  --description "Awarded for completing all Rust courses with distinction"
```

### Mint a badge (CLI)

```bash
stellar contract invoke \
  --id $BADGES_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- mint_badge \
  --admin $ADMIN_ADDRESS \
  --recipient $STUDENT_ADDRESS \
  --badge_type RUST_EXPERT
```

### Verify ownership (CLI)

```bash
stellar contract invoke \
  --id $BADGES_CONTRACT_ID \
  --network testnet \
  -- verify_badge \
  --owner $STUDENT_ADDRESS \
  --badge_type RUST_EXPERT
```

## Security Considerations

- **Soulbound**: `transfer` always panics. Badges are bound to the original recipient.
- **Burn by owner only**: `burn_badge` requires auth from the badge owner address.
- **Admin-only minting**: Only the admin can define types and issue badges.
- **Burned check**: `verify_badge` returns `false` for burned badges, making burned IDs ineligible for gating.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Minting authority |
| `Badge(u64)` | `BadgeRecord` | Persistent | Badge by ID |
| `OwnerBadges(Address)` | `Vec<u64>` | Persistent | Index: owner → badge IDs |
| `NextId` | `u64` | Instance | Monotonic badge ID counter |
| `BadgeType(Symbol)` | `BadgeTypeRecord` | Instance | Badge type definition |
| `BurnedBadge(u64)` | `bool` | Persistent | Burned flag |
