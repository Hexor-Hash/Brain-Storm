# Governance Contract

On-chain proposal and voting system for platform parameter changes and contract upgrades. Token holders vote with BST weight.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin, token_contract)` | none | — | One-time setup. Links the BST token for vote weighting. |
| `get_admin()` | — | `Address` | Read current admin. |

### Proposals

| Function | Auth | Returns | Description |
|---|---|---|---|
| `create_proposal(proposer, title, description, voting_end_ledger)` | proposer | `u64` | Submit a text proposal. Returns proposal ID. |
| `vote(voter, proposal_id, support)` | voter | — | Cast a vote. `support = true` → for, `false` → against. One vote per address. |
| `execute_proposal(proposal_id)` | — | — | Execute a passed proposal after voting ends. |
| `get_proposal(proposal_id)` | — | `Option<ProposalRecord>` | Read proposal details. |
| `has_voted(proposal_id, voter)` | — | `bool` | Check if an address has already voted. |

### Upgrade Proposals

| Function | Auth | Returns | Description |
|---|---|---|---|
| `propose_upgrade(proposer, contract_address, new_wasm_hash, description, voting_end_ledger, timelock_ledger)` | proposer | `u64` | Propose a contract upgrade. Returns upgrade proposal ID. |
| `vote_upgrade(voter, upgrade_id, support)` | voter | — | Vote on an upgrade proposal. |
| `approve_upgrade(upgrade_id)` | admin | — | Admin approval gate after voting. |
| `execute_upgrade(upgrade_id)` | — | — | Execute an approved upgrade after timelock expires. |
| `get_upgrade_proposal(upgrade_id)` | — | `Option<UpgradeProposalRecord>` | Read upgrade proposal. |

## Data Types

```rust
pub struct ProposalRecord {
    pub id: u64,
    pub proposer: Address,
    pub title: String,
    pub description: String,
    pub voting_end_ledger: u32,
    pub votes_for: i128,
    pub votes_against: i128,
    pub executed: bool,
    pub created_at: u64,
}

pub struct UpgradeProposalRecord {
    pub id: u64,
    pub proposer: Address,
    pub contract_address: Address,
    pub new_wasm_hash: Symbol,
    pub voting_end_ledger: u32,
    pub votes_for: i128,
    pub votes_against: i128,
    pub approved: bool,
    pub executed: bool,
    pub timelock_ledger: u32,
    pub created_at: u64,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("gov", "prop_new")` | `(id: u64, proposer: Address)` | On `create_proposal` |
| `("gov", "vote")` | `(proposal_id: u64, voter: Address, support: bool)` | On `vote` |
| `("gov", "exec")` | `(proposal_id: u64)` | On `execute_proposal` |
| `("gov", "upg_prop")` | `(id: u64, contract_address: Address)` | On `propose_upgrade` |
| `("gov", "upg_appr")` | `(id: u64)` | On `approve_upgrade` |
| `("gov", "upg_exec")` | `(id: u64, contract_address: Address)` | On `execute_upgrade` |

## Usage Examples

### Create a proposal (CLI)

```bash
stellar contract invoke \
  --id $GOVERNANCE_CONTRACT_ID \
  --source proposer \
  --network testnet \
  -- create_proposal \
  --proposer $PROPOSER_ADDRESS \
  --title "Increase reward rate" \
  --description "Raise BST per completion from 100 to 150 to incentivise learners." \
  --voting_end_ledger 650000
```

### Vote on a proposal (CLI)

```bash
# Vote in favor
stellar contract invoke \
  --id $GOVERNANCE_CONTRACT_ID \
  --source voter \
  --network testnet \
  -- vote \
  --voter $VOTER_ADDRESS \
  --proposal_id 1 \
  --support true
```

### Execute a passed proposal (CLI)

```bash
stellar contract invoke \
  --id $GOVERNANCE_CONTRACT_ID \
  --network testnet \
  -- execute_proposal \
  --proposal_id 1
```

### Propose a contract upgrade (CLI)

```bash
stellar contract invoke \
  --id $GOVERNANCE_CONTRACT_ID \
  --source proposer \
  --network testnet \
  -- propose_upgrade \
  --proposer $PROPOSER_ADDRESS \
  --contract_address $TARGET_CONTRACT_ID \
  --new_wasm_hash $NEW_WASM_HASH \
  --description "Patch: fix edge case in vesting cliff calculation" \
  --voting_end_ledger 660000 \
  --timelock_ledger 665000
```

## Security Considerations

- **Double-vote prevention**: Votes are stored under `Vote(proposal_id, voter)`. Calling `vote` twice panics.
- **Voting window**: Votes after `voting_end_ledger` are rejected.
- **Execution timing**: `execute_proposal` panics if called before voting ends; it also requires quorum.
- **Timelock**: Upgrade proposals include a `timelock_ledger` giving the community a challenge window before execution.
- **Admin approval gate**: Contract upgrades require explicit admin sign-off via `approve_upgrade` in addition to community voting — two separate keys must consent.
- **No re-execution**: Executed proposals are flagged `executed = true`; calling execute a second time panics.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `TokenContract` | `Address` | Instance | BST token contract (for vote weight) |
| `Proposal(u64)` | `ProposalRecord` | Instance | Proposal by ID |
| `Vote(u64, Address)` | `bool` | Instance | `(proposal_id, voter)` → vote cast |
| `NextProposalId` | `u64` | Instance | Proposal ID counter |
| `UpgradeProposal(u64)` | `UpgradeProposalRecord` | Instance | Upgrade proposal by ID |
| `TimelockExpiry(u64)` | `u32` | Instance | Upgrade timelock expiry ledger |
