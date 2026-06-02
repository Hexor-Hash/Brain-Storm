# Shared / RBAC Contract

Role-based access control, reentrancy guards, multi-sig utilities, and pausable functionality shared across all Brain-Storm contracts.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | admin | — | Set up contract and assign `Admin` role to the initializer. |
| `upgrade(admin, new_wasm_hash)` | admin | — | Replace contract WASM in-place. Emits `("shared", "upgraded")`. |

### Role Management (RBAC)

| Function | Auth | Returns | Description |
|---|---|---|---|
| `assign_role(caller, target, role)` | admin | — | Assign a role to an address. Emits `("rbac", "role_asgn")`. |
| `get_role(addr)` | — | `Option<Role>` | Read the role assigned to an address. |
| `has_role(addr, role)` | — | `bool` | Check if an address has a specific role. |
| `has_permission(addr, permission)` | — | `bool` | Check if an address has a permission via its role. |

### Pausable (module: `pausable`)

| Function | Auth | Returns | Description |
|---|---|---|---|
| `pause(admin)` | admin | — | Pause contract operations. |
| `unpause(admin)` | admin | — | Resume contract operations. |
| `is_paused()` | — | `bool` | Read pause state. |

### Multi-sig (module: `multisig`)

| Function | Auth | Returns | Description |
|---|---|---|---|
| `propose_multisig_action(proposer, action, threshold)` | admin | `u64` | Create a multi-sig proposal. Returns proposal ID. |
| `sign_multisig_action(signer, proposal_id)` | signer | — | Add a signature to a proposal. |
| `execute_multisig_action(caller, proposal_id)` | — | — | Execute once threshold signatures are gathered. |

## Data Types

```rust
pub enum Role {
    Admin,
    Instructor,
    Student,
}

pub enum Permission {
    CreateCourse,
    EnrollStudent,
    IssueCredential,
    MintToken,
    ManageUsers,
}
```

### Permission matrix

| Role | CreateCourse | EnrollStudent | IssueCredential | MintToken | ManageUsers |
|---|---|---|---|---|---|
| Admin | ✓ | ✓ | ✓ | ✓ | ✓ |
| Instructor | ✓ | ✓ | ✗ | ✗ | ✗ |
| Student | ✗ | ✗ | ✗ | ✗ | ✗ |

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("rbac", "role_asgn")` | `(target: Address, role: Role)` | On `assign_role` |
| `("shared", "upgraded")` | `new_wasm_hash: BytesN<32>` | On `upgrade` |

## Usage Examples

### Assign a role (CLI)

```bash
stellar contract invoke \
  --id $SHARED_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- assign_role \
  --caller $ADMIN_ADDRESS \
  --target $INSTRUCTOR_ADDRESS \
  --role Instructor
```

### Check permission (CLI)

```bash
stellar contract invoke \
  --id $SHARED_CONTRACT_ID \
  --network testnet \
  -- has_permission \
  --addr $INSTRUCTOR_ADDRESS \
  --permission CreateCourse
```

### Upgrade the contract (CLI)

```bash
# Upload new WASM and capture hash
NEW_HASH=$(stellar contract upload \
  --wasm target/wasm32-unknown-unknown/release/brain_storm_shared.wasm \
  --source admin \
  --network testnet)

# Perform in-place upgrade
stellar contract invoke \
  --id $SHARED_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- upgrade \
  --admin $ADMIN_ADDRESS \
  --new_wasm_hash $NEW_HASH
```

### Cross-contract role check (Rust)

```rust
// From another Soroban contract, check the caller's role
let has_perm: bool = env.invoke_contract(
    &shared_contract_id,
    &Symbol::new(&env, "has_permission"),
    vec![&env, caller.into_val(&env), Permission::IssueCredential.into_val(&env)],
);
assert!(has_perm, "Caller lacks IssueCredential permission");
```

## Security Considerations

- **Admin-only role assignment**: Only the stored `Admin` address may call `assign_role`. Non-admins get a panic.
- **Upgrade gate**: `upgrade` requires admin auth and emits an auditable event before replacing the WASM.
- **Pausable**: When paused, all pausable-wrapped functions should short-circuit. Use `is_paused()` as a guard in dependent contracts.
- **Multi-sig**: Threshold-based actions protect high-value operations from single-key compromise.
- **Initialize once**: `initialize` does not check for existing admin (unlike most other contracts). Call it exactly once at deployment.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `Role(Address)` | `Role` | Instance | Role assigned to an address |
| `CrossContractCall(u64)` | `CrossContractCallRecord` | Instance | Logged cross-contract calls |
| `NextCallId` | `u64` | Instance | Call ID counter |
