# Analytics Contract

Tracks per-student course progress on-chain and emits events for off-chain indexers.

## Interface

### Admin functions

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. Panics if already initialized. |
| `set_admin(new_admin)` | current admin | — | Transfer admin role. |
| `get_admin()` | — | `Address` | Read current admin. |
| `authorize_caller(admin, caller)` | admin | — | Grant a contract permission to record progress on behalf of students. |
| `revoke_caller(admin, caller)` | admin | — | Revoke an authorized caller. |

### Progress recording

| Function | Auth | Returns | Description |
|---|---|---|---|
| `record_progress(caller, student, course_id, progress_pct)` | caller | — | Record/update progress (0–100). Caller must be the student or an authorized address. |
| `reset_progress(admin, student, course_id)` | admin | — | Reset a student's progress record for a course. |

### Progress queries

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_progress(student, course_id)` | — | `Option<ProgressRecord>` | Single progress record. |
| `get_all_progress(student)` | — | `Vec<ProgressRecord>` | All records for a student. |
| `get_completed_courses(student)` | — | `Vec<Symbol>` | Course IDs where `progress_pct == 100`. |
| `get_in_progress_courses(student)` | — | `Vec<Symbol>` | Course IDs where `0 < progress_pct < 100`. |
| `get_progress_paginated(student, start, limit)` | — | `Vec<ProgressRecord>` | Paginated records. |
| `get_progress_above_threshold(student, threshold)` | — | `Vec<ProgressRecord>` | Records above a percentage. |
| `count_completed_courses(student)` | — | `u32` | Count of completions. |
| `get_average_progress(student)` | — | `u32` | Average progress across all courses. |

### Milestones

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_milestone(student, course_id, milestone_pct)` | — | `Option<MilestoneRecord>` | Read a milestone record. |
| `get_achieved_milestones(student, course_id)` | — | `Vec<u32>` | List of achieved milestone percentages. |

### Aggregate statistics

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_total_students()` | — | `u32` | Total students tracked. |
| `get_total_courses()` | — | `u32` | Total courses tracked. |
| `get_completion_stats()` | — | `CompletionStats` | Platform-wide completion statistics. |
| `get_daily_stats(day)` | — | `TimeBasedStats` | Stats for a day (Unix epoch day). |
| `get_weekly_stats(week)` | — | `TimeBasedStats` | Stats for a week. |
| `get_monthly_stats(month)` | — | `TimeBasedStats` | Stats for a month. |
| `get_top_performers(limit)` | — | `Vec<TopPerformer>` | Top students by completion count. |
| `update_aggregates(admin)` | admin | — | Recalculate aggregate stats. |

## Data Types

```rust
pub struct ProgressRecord {
    pub student: Address,
    pub course_id: Symbol,
    pub progress_pct: u32,   // 0–100
    pub completed: bool,     // true when progress_pct == 100
    pub timestamp: u64,      // ledger timestamp at last update
}

pub struct MilestoneRecord {
    pub student: Address,
    pub course_id: Symbol,
    pub milestone_pct: u32,
    pub achieved_at: u64,
}

pub struct CompletionStats {
    pub total_completions: u32,
    pub avg_completion_rate: u32,
}

pub struct TopPerformer {
    pub student: Address,
    pub completion_count: u32,
    pub avg_progress: u32,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("analytics", "prog_upd")` | `(student: Address, course_id: Symbol, progress_pct: u32)` | Every `record_progress` call |
| `("analytics", "completed")` | `(student: Address, course_id: Symbol)` | `progress_pct == 100` |
| `("analytics", "milestone")` | `(student: Address, course_id: Symbol, milestone_pct: u32)` | Milestone first achieved |

## Usage Examples

### Record progress (CLI)

```bash
stellar contract invoke \
  --id $ANALYTICS_CONTRACT_ID \
  --source backend-keypair \
  --network testnet \
  -- record_progress \
  --caller $STUDENT_ADDRESS \
  --student $STUDENT_ADDRESS \
  --course_id RUST101 \
  --progress_pct 75
```

### Query progress (CLI)

```bash
stellar contract invoke \
  --id $ANALYTICS_CONTRACT_ID \
  --network testnet \
  -- get_progress \
  --student $STUDENT_ADDRESS \
  --course_id RUST101
```

### TypeScript integration

```typescript
import { Contract, Address, xdr, Networks, SorobanRpc } from '@stellar/stellar-sdk';

const server = new SorobanRpc.Server('https://soroban-testnet.stellar.org');

async function recordProgress(
  signerKeypair: Keypair,
  student: string,
  courseId: string,
  pct: number,
): Promise<void> {
  const account = await server.getAccount(signerKeypair.publicKey());
  const contract = new Contract(process.env.ANALYTICS_CONTRACT_ID!);

  const tx = new TransactionBuilder(account, { fee: '100', networkPassphrase: Networks.TESTNET })
    .addOperation(contract.call(
      'record_progress',
      Address.fromString(signerKeypair.publicKey()).toScVal(),
      Address.fromString(student).toScVal(),
      xdr.ScVal.scvSymbol(courseId),
      xdr.ScVal.scvU32(pct),
    ))
    .setTimeout(30).build();

  const prepared = await server.prepareTransaction(tx);
  prepared.sign(signerKeypair);
  await server.sendTransaction(prepared);
}
```

## Security Considerations

- Only the student themselves or an admin-authorized caller can record progress.  
  A third party calling `record_progress` for another student will be rejected.
- Progress values outside 0–100 cause the contract to panic.
- `reset_progress` is admin-only and removes the record entirely from the secondary index.
- TTL extension is applied automatically on every `record_progress` call to prevent persistent storage expiry.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `Progress(Address, Symbol)` | `ProgressRecord` | Persistent | Per-student, per-course record |
| `StudentCourses(Address)` | `Vec<Symbol>` | Persistent | Secondary index: student → course list |
| `CourseStudents(Symbol)` | `Vec<Address>` | Persistent | Reverse index: course → student list |
| `AuthorizedCaller(Address)` | `bool` | Instance | Whitelist for backend callers |
| `Milestone(Address, Symbol, u32)` | `MilestoneRecord` | Persistent | Milestone record |
| `TotalStudents` | `u32` | Instance | Aggregate student count |
| `TotalCourses` | `u32` | Instance | Aggregate course count |
| `CompletionStats` | `CompletionStats` | Instance | Platform-wide stats |
