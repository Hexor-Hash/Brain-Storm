# Credential Metadata Contract

Anchors off-chain credential metadata on-chain with IPFS hash verification, expiry management, and history tracking.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. |
| `get_admin()` | — | `Address` | Read current admin. |

### Metadata

| Function | Auth | Returns | Description |
|---|---|---|---|
| `store_metadata(admin, credential_id, course_name, completion_date, expiry_timestamp, grade, ipfs_hash)` | admin | — | Store metadata for a new credential. |
| `update_metadata(admin, credential_id, course_name, grade, ipfs_hash)` | admin | — | Update mutable fields; creates a history entry. |
| `get_metadata(credential_id)` | — | `Option<MetadataRecord>` | Read current metadata. |
| `get_metadata_hash(credential_id)` | — | `Option<Bytes>` | Read stored IPFS hash for integrity verification. |

### Expiry

| Function | Auth | Returns | Description |
|---|---|---|---|
| `is_expired(credential_id)` | — | `bool` | Check if credential is past its expiry timestamp. |
| `is_in_grace_period(credential_id)` | — | `bool` | Check if within the 30-day grace period after expiry. |
| `renew_credential(admin, credential_id, new_expiry)` | admin | — | Extend or replace the expiry timestamp. |

### History

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_metadata_history(credential_id, idx)` | — | `Option<MetadataHistoryEntry>` | Read a specific history entry by index. |
| `get_history_count(credential_id)` | — | `u32` | Total history entries for a credential. |

## Data Types

```rust
pub struct MetadataRecord {
    pub credential_id: u64,
    pub course_name: String,
    pub completion_date: u64,
    pub expiry_timestamp: u64,  // 0 = no expiry
    pub grade: String,
    pub ipfs_hash: String,
}

pub struct MetadataHistoryEntry {
    pub credential_id: u64,
    pub course_name: String,
    pub grade: String,
    pub recorded_at: u64,
}
```

Constants:
- `GRACE_PERIOD_SECONDS = 2,592,000` (30 days)

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("meta", "store")` | `(credential_id: u64, ipfs_hash: String)` | On `store_metadata` |
| `("meta", "update")` | `(credential_id: u64)` | On `update_metadata` |
| `("meta", "expire")` | `(credential_id: u64)` | On expiry detected |
| `("meta", "renew")` | `(credential_id: u64, new_expiry: u64)` | On `renew_credential` |

## Usage Examples

### Store metadata (CLI)

```bash
stellar contract invoke \
  --id $CREDENTIAL_METADATA_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- store_metadata \
  --admin $ADMIN_ADDRESS \
  --credential_id 42 \
  --course_name "Advanced Rust" \
  --completion_date 1748822400 \
  --expiry_timestamp 1780358400 \
  --grade "Distinction" \
  --ipfs_hash "QmXoypizjW3WknFiJnKLwHCnL72vedxjQkDDP1mXWo6uco"
```

### Check expiry (CLI)

```bash
stellar contract invoke \
  --id $CREDENTIAL_METADATA_CONTRACT_ID \
  --network testnet \
  -- is_expired \
  --credential_id 42
```

### Renew a credential (CLI)

```bash
stellar contract invoke \
  --id $CREDENTIAL_METADATA_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- renew_credential \
  --admin $ADMIN_ADDRESS \
  --credential_id 42 \
  --new_expiry 1811980800
```

## Security Considerations

- **IPFS hash integrity**: Store content-addressed IPFS hashes (`ipfs_hash`) so any tampering with off-chain content is detectable by re-hashing.
- **Admin-only mutations**: Only the admin can store, update, or renew metadata; students cannot alter their own records.
- **Grace period**: Credentials in the 30-day grace period after expiry are flagged but still verifiable — use `is_in_grace_period` for nuanced verification flows.
- **History immutability**: History entries are append-only; previous versions of metadata cannot be deleted.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `Metadata(u64)` | `MetadataRecord` | Persistent | Current metadata per credential |
| `MetadataHash(u64)` | `Bytes` | Persistent | IPFS hash for integrity check |
| `MetadataHistory(u64, u32)` | `MetadataHistoryEntry` | Persistent | History entries |
| `HistoryCount(u64)` | `u32` | Instance | History entry count per credential |
