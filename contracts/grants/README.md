# Grants Contract

Milestone-based grant disbursement for learners and educators. Funds are released incrementally as milestones are achieved, with on-chain reporting.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin, token_contract)` | none | — | One-time setup. Links the BST token contract. |
| `get_admin()` | — | `Address` | Read current admin. |

### Grants

| Function | Auth | Returns | Description |
|---|---|---|---|
| `create_grant(admin, applicant, title, description, total_amount, milestones)` | admin | `u64` | Create a grant with milestone schedule. Returns grant ID. |
| `approve_grant(admin, grant_id)` | admin | — | Approve a pending grant (status: `pending` → `approved`). |
| `reject_grant(admin, grant_id)` | admin | — | Reject a pending grant. |
| `activate_grant(admin, grant_id)` | admin | — | Activate an approved grant (status: `approved` → `active`). |
| `get_grant(grant_id)` | — | `Option<GrantRecord>` | Read grant details. |
| `get_grants_by_applicant(applicant)` | — | `Vec<u64>` | All grant IDs for an applicant. |

### Milestones

| Function | Auth | Returns | Description |
|---|---|---|---|
| `release_milestone(admin, grant_id, milestone_idx)` | admin | — | Release funds for a completed milestone. |
| `get_milestone(grant_id, milestone_idx)` | — | `Option<MilestoneRecord>` | Read milestone details. |

### Reporting

| Function | Auth | Returns | Description |
|---|---|---|---|
| `submit_report(applicant, grant_id, content)` | applicant | — | Submit a progress report for a grant. |
| `get_reports(grant_id)` | — | `Vec<ReportRecord>` | All reports for a grant. |

## Data Types

```rust
pub struct GrantRecord {
    pub id: u64,
    pub applicant: Address,
    pub title: String,
    pub description: String,
    pub total_amount: i128,
    pub status: Symbol,     // "pending" | "approved" | "active" | "completed" | "rejected"
    pub created_at: u64,
    pub approved_at: u64,
    pub milestone_count: u32,
}

pub struct MilestoneRecord {
    pub grant_id: u64,
    pub milestone_idx: u32,
    pub description: String,
    pub amount: i128,
    pub released: bool,
    pub released_at: u64,
}

pub struct ReportRecord {
    pub grant_id: u64,
    pub report_idx: u32,
    pub content: String,
    pub submitted_at: u64,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("grants", "create")` | `(grant_id: u64, applicant: Address, amount: i128)` | On `create_grant` |
| `("grants", "approve")` | `(grant_id: u64)` | On `approve_grant` |
| `("grants", "release")` | `(grant_id: u64, milestone_idx: u32, amount: i128)` | On `release_milestone` |
| `("grants", "report")` | `(grant_id: u64, report_idx: u32)` | On `submit_report` |

## Usage Examples

### Create a grant with milestones (CLI)

```bash
stellar contract invoke \
  --id $GRANTS_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- create_grant \
  --admin $ADMIN_ADDRESS \
  --applicant $APPLICANT_ADDRESS \
  --title "Blockchain Education Research" \
  --description "3-month research grant to develop Soroban course material" \
  --total_amount 3000000000 \
  --milestone_count 3
```

### Release a milestone (CLI)

```bash
stellar contract invoke \
  --id $GRANTS_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- release_milestone \
  --admin $ADMIN_ADDRESS \
  --grant_id 1 \
  --milestone_idx 0
```

### Submit a progress report (CLI)

```bash
stellar contract invoke \
  --id $GRANTS_CONTRACT_ID \
  --source applicant \
  --network testnet \
  -- submit_report \
  --applicant $APPLICANT_ADDRESS \
  --grant_id 1 \
  --content "Completed Module 1 of the curriculum. Draft available at ipfs://..."
```

## Security Considerations

- **Status machine**: Grants follow `pending → approved → active → completed`. Invalid transitions panic.
- **Milestone release is admin-gated**: The applicant cannot self-release milestone funds; admin review is required.
- **TTL extension**: Persistent grant records auto-extend TTL on every access to prevent ledger expiry.
- **Report integrity**: Reports are stored on-chain and immutable after submission.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `TokenContract` | `Address` | Instance | BST token for disbursements |
| `Grant(u64)` | `GrantRecord` | Persistent | Grant by ID |
| `GrantMilestone(u64, u32)` | `MilestoneRecord` | Persistent | Milestone by `(grant_id, idx)` |
| `GrantReporting(u64)` | `Vec<ReportRecord>` | Persistent | Reports per grant |
| `NextGrantId` | `u64` | Instance | Monotonic grant ID counter |
| `ApplicantGrants(Address)` | `Vec<u64>` | Persistent | Index: applicant → grant IDs |
