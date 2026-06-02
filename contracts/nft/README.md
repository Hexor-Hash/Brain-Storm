# NFT Contract

Course-access NFTs with on-chain royalty tracking. Students purchase NFTs to access course content; resales automatically distribute royalties to the instructor.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. Sets `NextNFTId = 0`. |
| `get_admin()` | — | `Address` | Read current admin. |

### Minting

| Function | Auth | Returns | Description |
|---|---|---|---|
| `mint_course_nft(admin, owner, course_id, course_name, instructor, purchase_price, royalty_basis)` | admin | `u32` | Mint an NFT for course access. `royalty_basis` is in basis points (100 = 1%). Returns NFT ID. |

### Marketplace

| Function | Auth | Returns | Description |
|---|---|---|---|
| `list_for_sale(owner, nft_id, price)` | owner | — | List an NFT on the marketplace. |
| `delist(owner, nft_id)` | owner | — | Remove listing. |
| `purchase(buyer, nft_id)` | buyer | — | Buy a listed NFT; royalty is split to instructor and platform. |
| `get_listing(nft_id)` | — | `Option<Listing>` | Read listing details. |

### Queries

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_nft(nft_id)` | — | `Option<NFTMetadata>` | Read NFT metadata. |
| `get_owner(nft_id)` | — | `Option<Address>` | Read current owner. |
| `get_course_nfts(owner)` | — | `Vec<u32>` | All NFT IDs held by an address. |
| `get_royalty_basis(nft_id)` | — | `u32` | Royalty in basis points. |
| `is_burned(nft_id)` | — | `bool` | Check burned status. |

### Access Rights

| Function | Auth | Returns | Description |
|---|---|---|---|
| `grant_access(admin, nft_id, holder)` | admin | — | Grant content access to an address. |
| `has_access(nft_id, holder)` | — | `bool` | Check content access. |

### Burning

| Function | Auth | Returns | Description |
|---|---|---|---|
| `burn(owner, nft_id)` | owner | — | Permanently destroy an NFT. |

## Data Types

```rust
pub struct NFTMetadata {
    pub nft_id: u32,
    pub course_id: Symbol,
    pub course_name: String,
    pub owner: Address,
    pub purchase_date: u64,
    pub royalty_basis: u32,
}

pub struct Listing {
    pub nft_id: u32,
    pub seller: Address,
    pub price: i128,
    pub listed_at: u64,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("nft", "mint")` | `(nft_id: u32, owner: Address, course_id: Symbol)` | On `mint_course_nft` |
| `("nft", "list")` | `(nft_id: u32, price: i128)` | On `list_for_sale` |
| `("nft", "sale")` | `(nft_id: u32, from: Address, to: Address, price: i128)` | On `purchase` |
| `("nft", "burn")` | `(nft_id: u32, owner: Address)` | On `burn` |

## Usage Examples

### Mint a course NFT (CLI)

```bash
stellar contract invoke \
  --id $NFT_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- mint_course_nft \
  --admin $ADMIN_ADDRESS \
  --owner $STUDENT_ADDRESS \
  --course_id RUST101 \
  --course_name "Rust for Beginners" \
  --instructor $INSTRUCTOR_ADDRESS \
  --purchase_price 500000000 \
  --royalty_basis 500
```

### List and purchase (CLI)

```bash
# Owner lists NFT for resale
stellar contract invoke \
  --id $NFT_CONTRACT_ID \
  --source student \
  --network testnet \
  -- list_for_sale \
  --owner $STUDENT_ADDRESS \
  --nft_id 1 \
  --price 600000000

# Buyer purchases
stellar contract invoke \
  --id $NFT_CONTRACT_ID \
  --source buyer \
  --network testnet \
  -- purchase \
  --buyer $BUYER_ADDRESS \
  --nft_id 1
```

## Security Considerations

- **Royalty enforcement**: Royalty is calculated on-chain during `purchase`; it cannot be circumvented by selling off-chain.
- **Burned check**: Burned NFTs cannot be listed or transferred.
- **Access rights**: Access rights are stored separately from ownership; burning an NFT does not automatically revoke access.
- **Royalty basis cap**: `royalty_basis` should be validated to not exceed 10,000 (100%); enforced by admin convention.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Contract administrator |
| `NFTOwner(u32)` | `Address` | Instance | Current owner |
| `NFTMetadata(u32)` | `NFTMetadata` | Persistent | NFT metadata |
| `CourseNFTs(Address)` | `Vec<u32>` | Persistent | NFTs held by address |
| `NextNFTId` | `u32` | Instance | Monotonic ID counter |
| `RoyaltyBasis(u32)` | `u32` | Instance | Royalty basis points |
| `RoyaltyRecipient(u32)` | `Address` | Instance | Instructor address |
| `AccessRights(u32, Address)` | `bool` | Instance | Content access flag |
| `Listing(u32)` | `Listing` | Instance | Active marketplace listing |
| `BurnedNFT(u32)` | `bool` | Instance | Burned flag |
