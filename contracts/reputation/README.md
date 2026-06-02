# Reputation Contract

On-chain reputation scoring with configurable time-based decay and threshold gating. Scores drive level progression and can gate access to platform features.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. Sets default decay config. |
| `get_admin()` | — | `Address` | Read current admin. |

### Score Management

| Function | Auth | Returns | Description |
|---|---|---|---|
| `update_reputation(admin, user, delta, reason, course_id)` | admin | — | Add or subtract reputation points. `delta` may be negative. |
| `apply_decay(admin, user)` | admin | — | Apply time-based decay to a user's score. |
| `set_decay_config(admin, enabled, rate, interval)` | admin | — | Configure decay parameters. |
| `get_decay_config()` | — | `DecayConfig` | Read current decay configuration. |

### Queries

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_reputation(user)` | — | `i128` | Read current score. |
| `get_reputation_record(user)` | — | `Option<ReputationRecord>` | Full record with level and metadata. |
| `get_reputation_level(user)` | — | `u32` | Level 0–5 derived from score. |
| `get_reputation_history(user, start, limit)` | — | `Vec<ReputationUpdate>` | Paginated update history. |
| `get_total_reputation()` | — | `i128` | Sum of all reputation scores on the platform. |
| `get_leaderboard()` | — | `Vec<ReputationRecord>` | Top users by reputation. |

### Gating

| Function | Auth | Returns | Description |
|---|---|---|---|
| `verify_reputation_threshold(user, min_score)` | — | `bool` | Return `true` if user score ≥ `min_score`. |
| `verify_reputation_level(user, min_level)` | — | `bool` | Return `true` if user level ≥ `min_level`. |

### Rewards

| Function | Auth | Returns | Description |
|---|---|---|---|
| `claim_reputation_reward(user)` | user | — | Claim BST token reward for reaching a reputation milestone. |

## Data Types

```rust
pub struct ReputationRecord {
    pub user: Address,
    pub score: i128,
    pub level: u32,        // 0–5 derived from score thresholds
    pub last_updated: u32, // ledger sequence
    pub total_updates: u32,
}

pub struct ReputationUpdate {
    pub timestamp: u64,
    pub score_change: i128,
    pub reason: Symbol,
    pub course_id: Option<u64>,
}

pub struct DecayConfig {
    pub enabled: bool,
    pub decay_rate: i128,    // points lost per interval (typically negative)
    pub decay_interval: u32, // ledgers between decay applications
}
```

### Level thresholds (approximate)

| Level | Score range |
|---|---|
| 0 | 0–99 |
| 1 | 100–499 |
| 2 | 500–1,999 |
| 3 | 2,000–9,999 |
| 4 | 10,000–49,999 |
| 5 | 50,000+ |

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("rep", "rep_upd")` | `(user: Address, delta: i128, new_score: i128)` | On `update_reputation` |
| `("rep", "rep_dcy")` | `(user: Address, decay_applied: i128)` | On `apply_decay` |
| `("rep", "rep_rwd")` | `(user: Address, reward_amount: i128)` | On `claim_reputation_reward` |

## Usage Examples

### Update reputation (CLI)

```bash
# Award 50 points for course completion
stellar contract invoke \
  --id $REPUTATION_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- update_reputation \
  --admin $ADMIN_ADDRESS \
  --user $STUDENT_ADDRESS \
  --delta 50 \
  --reason course_done \
  --course_id 7
```

### Gate a feature on reputation (Rust cross-contract)

```rust
let meets_threshold: bool = env.invoke_contract(
    &reputation_contract_id,
    &Symbol::new(&env, "verify_reputation_threshold"),
    vec![&env, student.into_val(&env), 500_i128.into_val(&env)],
);
assert!(meets_threshold, "Insufficient reputation to access this feature");
```

## Security Considerations

- **Admin-only mutations**: Only the admin can call `update_reputation` and `apply_decay`. This prevents score manipulation by students.
- **Decay configuration**: Default decay rate is `-1` per `1000` ledgers. Adjust conservatively — an aggressive rate can disenfranchise active users.
- **Score floor**: Scores cannot go below 0 (clamped on decay application).
- **Leaderboard integrity**: The leaderboard is maintained as a sorted list; ensure `update_aggregates` is called after bulk updates.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `Reputation(Address)` | `ReputationRecord` | Instance | Current record per user |
| `ReputationHistory(Address, u32)` | `ReputationUpdate` | Persistent | Paginated history entries |
| `ReputationHistoryCount(Address)` | `u32` | Instance | History entry count |
| `DecayConfig` | `DecayConfig` | Instance | Decay parameters |
| `TotalReputation` | `i128` | Instance | Platform aggregate score |
| `Leaderboard` | `Vec<ReputationRecord>` | Instance | Top performers |
