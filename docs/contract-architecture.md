# Contract Architecture Diagrams

Visual reference for Brain-Storm Soroban smart contract interactions and data flows.

---

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Brain-Storm Platform                          │
│                                                                      │
│  ┌───────────────────────┐    ┌───────────────────────────────────┐ │
│  │   Next.js Frontend    │    │       NestJS Backend API          │ │
│  │   (TypeScript/React)  │◄──►│   (REST + JWT + Swagger)          │ │
│  └───────────────────────┘    └────────────┬──────────────────────┘ │
│                                            │  @stellar/stellar-sdk  │
└────────────────────────────────────────────┼────────────────────────┘
                                             │
                          ┌──────────────────▼──────────────────────┐
                          │         Stellar Network (Testnet/Main)   │
                          │                                          │
                          │  ┌──────────────────────────────────┐   │
                          │  │       Soroban Smart Contracts     │   │
                          │  └──────────────────────────────────┘   │
                          └──────────────────────────────────────────┘
```

---

## Contract Dependency Graph

Shows which contracts call or depend on other contracts.

```
                    ┌──────────────────┐
                    │   Governance     │
                    │  (votes, upgrade)│
                    └────────┬─────────┘
                             │ upgrade target
                             ▼
  ┌──────────────┐   ┌──────────────────┐   ┌──────────────────┐
  │  Analytics   │   │  Token (BST)     │   │  Certificate     │
  │  (progress)  │   │  (ERC-20 + vest) │   │  (soulbound NFT) │
  └──────┬───────┘   └────────┬─────────┘   └──────────────────┘
         │                    │
         │      ┌─────────────┘
         │      │  token calls
         ▼      ▼
  ┌────────────────────────────────────────────────────────────┐
  │                    Shared / RBAC                           │
  │  (assign_role, has_permission, upgrade, pausable, multisig)│
  └────────────────────────────────────────────────────────────┘
         ▲      ▲      ▲      ▲      ▲      ▲
         │      │      │      │      │      │
  ┌──────┘  ┌───┘  ┌───┘  ┌───┘  ┌───┘  ┌───┘
  │         │      │      │      │      │
Badges   Rep.  Scholar. Grants  NFT  TokenRestrict.
                             │
                    ┌────────▼─────────┐
                    │  Liquidity Pool  │◄────── Buyback
                    │  (BST/XLM AMM)   │
                    └──────────────────┘

  ┌──────────────────────┐   ┌──────────────────────┐
  │  Royalty Distribution│   │ Credential Metadata  │
  │  (revenue split)     │   │ (IPFS anchoring)     │
  └──────────────────────┘   └──────────────────────┘
```

---

## Credential Issuance Flow

The end-to-end flow from course completion to on-chain credential.

```
Student completes final module
            │
            ▼
Backend: POST /v1/progress
            │
            ▼
  AnalyticsContract.record_progress(student, course, 100)
            │
            │── emits event ("analytics", "completed")
            │
            ▼
Backend event listener detects completion
            │
            ▼
Backend: POST /v1/credentials/issue
            │
     ┌──────┴──────┐
     │             │
     ▼             ▼
CertificateContract    TokenContract
.mint_certificate()    .mint(student, 100 BST)
     │
     │── emits ("cert", "mint")
     │
     ▼
PostgreSQL: save { txHash, certId, studentId }
     │
     ▼
Student dashboard: GET /v1/credentials/:userId
  → shows new certificate + BST balance
```

---

## Token Flow

How BST tokens move through the system.

```
                   ┌─────────────────────┐
                   │   Admin / Platform  │
                   └──────────┬──────────┘
                              │ mint()
                              ▼
                   ┌─────────────────────┐
                   │    Token Contract   │
                   │  (BST total supply) │
                   └──────────┬──────────┘
          ┌───────────────────┼────────────────────┐
          │                   │                    │
          ▼                   ▼                    ▼
   Student balance     Vesting lock-up       Liquidity Pool
   (reward for            (instructor          (BST/XLM AMM
    completion)            vesting)             reserves)
          │                   │                    │
          ▼                   ▼                    ▼
  ┌──────────────┐   ┌───────────────┐    ┌──────────────┐
  │  Scholarship │   │ claim_vesting │    │  Buyback     │
  │  Fund donate │   │ → instructor  │    │ trigger_     │
  │  (student    │   │   wallet      │    │ buyback()    │
  │   donates)   │   └───────────────┘    └──────────────┘
  └──────────────┘
          │
          ▼
  ScholarshipFund
  → approve →
  student wallet
```

---

## Governance Upgrade Flow

How a contract upgrade is proposed, voted on, and executed.

```
Developer builds new WASM
            │
            ▼
stellar contract upload → $NEW_WASM_HASH
            │
            ▼
GovernanceContract.propose_upgrade(
  proposer, contract_address,
  new_wasm_hash, description,
  voting_end_ledger, timelock_ledger
)
            │
            │── emits ("gov", "upg_prop")
            │
            ▼
      Voting window open
      BST holders call vote_upgrade(voter, id, support)
            │
            ▼
      Quorum reached? ──No──► Proposal expires
            │ Yes
            ▼
GovernanceContract.approve_upgrade(admin, upgrade_id)
            │── admin manually reviews and signs
            │
            ▼
      Wait for timelock_ledger
            │
            ▼
GovernanceContract.execute_upgrade(upgrade_id)
            │── calls env.deployer().update_current_contract_wasm()
            │── emits ("gov", "upg_exec")
            │
            ▼
      Contract WASM replaced atomically
      Storage preserved
```

---

## Role & Permission Model

How the Shared/RBAC contract controls access.

```
┌─────────────────────────────────────────────────────┐
│                  SharedContract                      │
│                                                      │
│  Roles:                                              │
│    Admin      ──► all permissions                    │
│    Instructor ──► CreateCourse, EnrollStudent        │
│    Student    ──► (no contract permissions)          │
│                                                      │
│  Permissions:                                        │
│    CreateCourse    ─ create course metadata          │
│    EnrollStudent   ─ add student to course           │
│    IssueCredential ─ mint certificate (admin only)   │
│    MintToken       ─ mint BST (admin only)           │
│    ManageUsers     ─ assign roles (admin only)       │
└─────────────────────────────────────────────────────┘
         │
         │ cross-contract call: has_permission()
         ▼
  Any other contract checks role before executing
  privileged operation
```

---

## Data Flow: Progress → Analytics → Badge

```
Student progress update
         │
         ▼
AnalyticsContract.record_progress(student, course, pct)
         │
         ├─ emits prog_upd event
         │
         ├─ pct == 100?
         │      │ Yes
         │      └─ emits "completed" event
         │               │
         │               ▼
         │      Backend listener
         │               │
         │               ▼
         │      BadgesContract.mint_badge(
         │        admin, student, "COURSE_COMPLETE"
         │      )
         │               │
         │               └─ emits ("badge", "mint")
         │
         └─ pct crosses 25/50/75?
                │ Yes
                └─ emits "milestone" event
                         │
                         ▼
                ReputationContract.update_reputation(
                  admin, student, +10, "milestone"
                )
```

---

## Storage Architecture

How each contract uses Soroban's storage tiers.

```
┌────────────────────────────────────────────────────────┐
│                    Instance Storage                     │
│  (shared across all entries, cheaper, shorter TTL)     │
│                                                        │
│  Admin keys, config, counters, balances, roles         │
│  Examples: Admin, TotalSupply, BuybackConfig           │
└────────────────────────────────────────────────────────┘

┌────────────────────────────────────────────────────────┐
│                   Persistent Storage                    │
│  (per entry TTL, more expensive, survives long-term)   │
│                                                        │
│  User data, historical records, NFT/certificate data   │
│  Examples: Progress(addr, sym), Certificate(u64),      │
│            GrantMilestone(u64, u32), SwapHistory(u32)  │
└────────────────────────────────────────────────────────┘
```

TTL extension pattern used in Analytics and Grants:
```rust
env.storage().persistent().extend_ttl(
    &key,
    TTL_THRESHOLD,  // extend if TTL drops below this
    TTL_EXTEND_TO,  // extend to this many ledgers
);
```
