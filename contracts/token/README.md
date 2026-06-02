# Token Contract (BST)

Brain-Storm Token — SEP-0041 compatible fungible token with vesting, staking, airdrop, and burn mechanics.

- **Symbol**: BST  
- **Decimals**: 7 (amounts are in stroops: 1 BST = 10,000,000)  
- **Max supply**: 1,000,000,000 BST (10^16 stroops)

## Interface

### Core token operations

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin, name, symbol, decimals, initial_supply)` | none | — | One-time setup. Mints `initial_supply` to admin. |
| `mint(admin, to, amount)` | admin | — | Mint tokens; capped at `MAX_SUPPLY`. |
| `burn(from, amount)` | from | — | Burn tokens from balance; updates `BurnStats`. |
| `transfer(from, to, amount)` | from | — | Transfer tokens between accounts. |
| `approve(owner, spender, amount, expiry_ledger)` | owner | — | Set allowance for a spender. |
| `transfer_from(spender, from, to, amount)` | spender | — | Transfer using an allowance. |
| `balance(account)` | — | `i128` | Read token balance. |
| `allowance(owner, spender)` | — | `i128` | Read current allowance. |
| `total_supply()` | — | `i128` | Read total circulating supply. |
| `get_burn_stats()` | — | `BurnStats` | Cumulative burn data. |

### Vesting

| Function | Auth | Returns | Description |
|---|---|---|---|
| `create_vesting(admin, beneficiary, total_amount, start_ledger, cliff_ledger, end_ledger)` | admin | — | Create a linear vesting schedule. Locks tokens in the contract. |
| `claim_vesting(beneficiary)` | beneficiary | `i128` | Claim all currently vested tokens. Returns amount claimed. |
| `get_vesting(beneficiary)` | — | `Option<VestingSchedule>` | Read legacy (v1) vesting schedule. |
| `create_vesting_v2(admin, beneficiary, total_amount, start, cliff, end, vesting_type, step_count)` | admin | `u32` | Create a v2 schedule (linear or step). Returns schedule ID. |
| `claim_vesting_v2(beneficiary, schedule_id)` | beneficiary | `i128` | Claim from a specific v2 schedule. |
| `get_vesting_v2(beneficiary, schedule_id)` | — | `Option<VestingScheduleV2>` | Read a v2 schedule. |
| `get_vesting_analytics()` | — | `VestingAnalytics` | Aggregate vesting stats. |

### Staking (module: `staking`)

| Function | Auth | Returns | Description |
|---|---|---|---|
| `stake(user, amount, lock_period)` | user | — | Lock tokens for a period to earn rewards. |
| `unstake(user)` | user | — | Withdraw staked tokens after lock period expires. |
| `claim_staking_rewards(user)` | user | `i128` | Claim accrued staking rewards. |
| `get_stake(user)` | — | `Option<StakeRecord>` | Read a user's stake. |

### Airdrop (module: `airdrop`)

| Function | Auth | Returns | Description |
|---|---|---|---|
| `create_airdrop(admin, total_amount, per_claim, merkle_root, expiry_ledger)` | admin | — | Create an airdrop distribution. |
| `claim_airdrop(claimer, merkle_proof)` | claimer | — | Claim tokens with a Merkle inclusion proof. |
| `is_airdrop_claimed(claimer)` | — | `bool` | Check claim status. |

## Data Types

```rust
pub struct VestingSchedule {
    pub beneficiary: Address,
    pub total_amount: i128,
    pub start_ledger: u32,
    pub cliff_ledger: u32,
    pub end_ledger: u32,
    pub claimed: i128,
}

pub struct VestingScheduleV2 {
    pub id: u32,
    pub beneficiary: Address,
    pub total_amount: i128,
    pub start_ledger: u32,
    pub cliff_ledger: u32,
    pub end_ledger: u32,
    pub claimed: i128,
    pub vesting_type: u8,  // 0 = linear, 1 = step
    pub step_count: u32,
}

pub struct BurnStats {
    pub total_burned: i128,
    pub burn_count: u32,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("transfer", "from")` | `(from: Address, to: Address, amount: i128)` | On `transfer` / `transfer_from` |
| `("mint", "to")` | `(to: Address, amount: i128)` | On `mint` |
| `("burn", "from")` | `(from: Address, amount: i128)` | On `burn` |
| `("approve", "owner")` | `(owner: Address, spender: Address, amount: i128)` | On `approve` |

## Usage Examples

### Mint tokens (CLI)

```bash
# 100 BST = 1_000_000_000 stroops
stellar contract invoke \
  --id $TOKEN_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- mint \
  --admin $ADMIN_ADDRESS \
  --to $STUDENT_ADDRESS \
  --amount 1000000000
```

### Transfer tokens (CLI)

```bash
stellar contract invoke \
  --id $TOKEN_CONTRACT_ID \
  --source student \
  --network testnet \
  -- transfer \
  --from $STUDENT_ADDRESS \
  --to $RECIPIENT_ADDRESS \
  --amount 500000000
```

### Create instructor vesting (CLI)

```bash
stellar contract invoke \
  --id $TOKEN_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- create_vesting \
  --admin $ADMIN_ADDRESS \
  --beneficiary $INSTRUCTOR_ADDRESS \
  --total_amount 100000000000 \
  --start_ledger 500000 \
  --cliff_ledger 600000 \
  --end_ledger 1000000
```

### TypeScript: check balance

```typescript
import { Contract, Address, SorobanRpc, TransactionBuilder, Networks } from '@stellar/stellar-sdk';

async function getBalance(server: SorobanRpc.Server, userAddress: string): Promise<bigint> {
  const account = await server.getAccount(userAddress);
  const contract = new Contract(process.env.TOKEN_CONTRACT_ID!);
  const tx = new TransactionBuilder(account, { fee: '100', networkPassphrase: Networks.TESTNET })
    .addOperation(contract.call('balance', Address.fromString(userAddress).toScVal()))
    .setTimeout(30).build();

  const result = await server.simulateTransaction(tx);
  if (SorobanRpc.Api.isSimulationSuccess(result)) {
    return BigInt(result.result!.retval.i128().lo());
  }
  throw new Error('Simulation failed');
}
```

## Security Considerations

- **Reentrancy guard**: The `Locked` instance key prevents reentrant calls during `mint`, `burn`, `transfer`, `transfer_from`, and vesting operations.
- **Supply cap**: `mint` panics if the resulting total supply would exceed `MAX_SUPPLY` (10^16 stroops).
- **Zero-amount check**: Minting or burning zero tokens panics.
- **Allowance expiry**: Allowances include an `expiry_ledger`; callers should always set a reasonable expiry.
- **Vesting cliff**: `claim_vesting` returns 0 if the current ledger is before the cliff. Tokens are only transferable after the cliff.
- **Admin key**: Use a hardware wallet or multisig Stellar account for the admin key that controls minting.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Minting authority |
| `Balance(Address)` | `i128` | Instance | Per-account balance |
| `Allowance(Address, Address)` | `i128` | Instance | `(owner, spender)` allowance |
| `TotalSupply` | `i128` | Instance | Running total supply |
| `Vesting(Address)` | `VestingSchedule` | Instance | Legacy v1 vesting |
| `VestingV2(Address, u32)` | `VestingScheduleV2` | Instance | v2 vesting schedule |
| `BurnStats` | `BurnStats` | Instance | Cumulative burn data |
| `Locked` | `bool` | Instance | Reentrancy guard |
