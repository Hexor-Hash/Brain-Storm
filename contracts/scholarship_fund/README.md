# Scholarship Fund Contract

Community-funded scholarship pool with an application, review, and disbursement workflow.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. Sets fund balance and application count to zero. |
| `get_admin()` | — | `Address` | Read current admin. |

### Funding

| Function | Auth | Returns | Description |
|---|---|---|---|
| `donate(donor, amount)` | donor | — | Donate BST tokens to the scholarship fund. Increments donor total. |
| `get_fund_balance()` | — | `i128` | Read current fund balance. |
| `get_donor_total(donor)` | — | `i128` | Read cumulative donations from an address. |

### Applications

| Function | Auth | Returns | Description |
|---|---|---|---|
| `apply_for_scholarship(applicant, course_id, amount_requested, reason)` | applicant | `u64` | Submit an application. Returns application ID. |
| `get_application(app_id)` | — | `Option<ScholarshipApplication>` | Read application by ID. |
| `get_application_count()` | — | `u64` | Total application count. |

### Review

| Function | Auth | Returns | Description |
|---|---|---|---|
| `approve_application(admin, app_id)` | admin | — | Approve and disburse tokens to the applicant. |
| `reject_application(admin, app_id)` | admin | — | Reject application; no tokens disbursed. |
| `get_fund_report()` | — | `FundReport` | Aggregate statistics. |

## Data Types

```rust
pub struct ScholarshipApplication {
    pub id: u64,
    pub student: Address,
    pub amount_requested: i128,
    pub status: u8,    // 0=pending, 1=approved, 2=rejected, 3=distributed
    pub applied_at: u64,
}

pub struct FundReport {
    pub total_balance: i128,
    pub total_applications: u64,
    pub pending_count: u64,
    pub approved_count: u64,
    pub distributed_count: u64,
    pub rejected_count: u64,
    pub total_distributed: i128,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("scholar", "donate")` | `(donor: Address, amount: i128)` | On `donate` |
| `("scholar", "apply")` | `(app_id: u64, applicant: Address, amount: i128)` | On `apply_for_scholarship` |
| `("scholar", "appr")` | `(app_id: u64, applicant: Address, amount: i128)` | On `approve_application` |
| `("scholar", "dist")` | `(app_id: u64, recipient: Address, amount: i128)` | On disbursement |

## Usage Examples

### Donate to the fund (CLI)

```bash
stellar contract invoke \
  --id $SCHOLARSHIP_FUND_CONTRACT_ID \
  --source donor \
  --network testnet \
  -- donate \
  --donor $DONOR_ADDRESS \
  --amount 5000000000
```

### Apply for a scholarship (CLI)

```bash
stellar contract invoke \
  --id $SCHOLARSHIP_FUND_CONTRACT_ID \
  --source student \
  --network testnet \
  -- apply_for_scholarship \
  --applicant $STUDENT_ADDRESS \
  --course_id BLOCKCHAIN201 \
  --amount_requested 1000000000 \
  --reason "I cannot afford the course fee but have completed all prerequisites"
```

### Approve and disburse (CLI)

```bash
stellar contract invoke \
  --id $SCHOLARSHIP_FUND_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- approve_application \
  --admin $ADMIN_ADDRESS \
  --app_id 3
```

## Security Considerations

- **Fund solvency**: `approve_application` panics if the requested amount exceeds the current fund balance. Donors should top up the fund before approvals are processed.
- **Status guard**: Applications can only be approved or rejected when in `pending` (status `0`) state.
- **Admin-only approval**: No automatic disbursement; every payout requires explicit admin authorization.
- **Double-disbursement prevention**: Status transitions to `distributed` (3) after payout; re-approving panics.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `FundBalance` | `i128` | Instance | Current fund balance |
| `ApplicationCount` | `u64` | Instance | Total applications submitted |
| `Application(u64)` | `ScholarshipApplication` | Persistent | Application by ID |
| `DonorTotal(Address)` | `i128` | Instance | Cumulative donations per donor |
