# Certificate Contract

Issues soulbound (non-transferable) NFT certificates to students upon course completion. Certificates carry on-chain metadata and support revocation.

## Interface

### Admin

| Function | Auth | Returns | Description |
|---|---|---|---|
| `initialize(admin)` | none | — | One-time setup. Panics if already initialized. |
| `set_admin(new_admin)` | admin | — | Transfer admin role. |
| `get_admin()` | — | `Address` | Read current admin. |

### Minting

| Function | Auth | Returns | Description |
|---|---|---|---|
| `mint_certificate(admin, recipient, course_id, metadata_url)` | admin | `u64` | Issue a certificate; returns the new certificate ID. |
| `set_certificate_metadata(admin, cert_id, issuer_name, skills, grade, expiry_timestamp)` | admin | — | Attach extended on-chain metadata to an existing certificate. |

### Queries

| Function | Auth | Returns | Description |
|---|---|---|---|
| `get_certificate(id)` | — | `Option<CertificateRecord>` | Read certificate by ID. |
| `get_certificates_by_owner(owner)` | — | `Vec<CertificateRecord>` | All certificates for an address. |
| `get_certificate_metadata(id)` | — | `Option<CertificateMetadata>` | Extended metadata for a certificate. |

### Revocation

| Function | Auth | Returns | Description |
|---|---|---|---|
| `revoke_certificate(admin, cert_id, reason)` | admin | — | Revoke a certificate with a reason string. |
| `is_revoked(cert_id)` | — | `bool` | Check revocation status. |
| `get_revocation(cert_id)` | — | `Option<RevocationRecord>` | Read revocation details. |

### Transfer (disabled)

```
transfer(...) → always panics: "Certificates are soulbound and non-transferable"
```

## Data Types

```rust
pub struct CertificateRecord {
    pub id: u64,
    pub owner: Address,
    pub course_id: Symbol,
    pub metadata_url: String,  // off-chain metadata URI
    pub issued_at: u64,        // ledger timestamp
}

pub struct CertificateMetadata {
    pub certificate_id: u64,
    pub issuer_name: String,
    pub skills: String,        // comma-separated skill tags
    pub grade: String,         // e.g. "A", "Pass", "Distinction"
    pub expiry_timestamp: u64, // 0 = no expiry
}

pub struct RevocationRecord {
    pub certificate_id: u64,
    pub revoked_at: u64,
    pub reason: String,
}
```

## Events

| Topics | Data | Emitted when |
|---|---|---|
| `("cert", "mint")` | `(id: u64, recipient: Address, course_id: Symbol)` | On `mint_certificate` |
| `("cert", "revoke")` | `(id: u64, reason: String)` | On `revoke_certificate` |

## Usage Examples

### Mint a certificate (CLI)

```bash
stellar contract invoke \
  --id $CERTIFICATE_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- mint_certificate \
  --admin $ADMIN_ADDRESS \
  --recipient $STUDENT_ADDRESS \
  --course_id RUST101 \
  --metadata_url "https://api.brain-storm.com/v1/certs/42"
```

### Verify a certificate is not revoked (CLI)

```bash
stellar contract invoke \
  --id $CERTIFICATE_CONTRACT_ID \
  --network testnet \
  -- is_revoked \
  --cert_id 42
```

### Revoke a certificate (CLI)

```bash
stellar contract invoke \
  --id $CERTIFICATE_CONTRACT_ID \
  --source admin \
  --network testnet \
  -- revoke_certificate \
  --admin $ADMIN_ADDRESS \
  --cert_id 42 \
  --reason "Academic misconduct"
```

### TypeScript: mint and retrieve

```typescript
async function mintAndVerify(
  adminKeypair: Keypair,
  studentAddress: string,
  courseId: string,
  metadataUrl: string,
): Promise<void> {
  const account = await server.getAccount(adminKeypair.publicKey());
  const contract = new Contract(process.env.CERTIFICATE_CONTRACT_ID!);

  const tx = new TransactionBuilder(account, { fee: '100', networkPassphrase: Networks.TESTNET })
    .addOperation(contract.call(
      'mint_certificate',
      Address.fromString(adminKeypair.publicKey()).toScVal(),
      Address.fromString(studentAddress).toScVal(),
      xdr.ScVal.scvSymbol(courseId),
      xdr.ScVal.scvString(metadataUrl),
    ))
    .setTimeout(30).build();

  const prepared = await server.prepareTransaction(tx);
  prepared.sign(adminKeypair);
  const result = await server.sendTransaction(prepared);
  console.log('Certificate minted, tx:', result.hash);
}
```

## Security Considerations

- **Soulbound**: `transfer` always panics, preventing sale or transfer of credentials.
- **Admin-only minting**: Only the stored admin address can call `mint_certificate` or `revoke_certificate`.
- **Revocation is permanent**: Once revoked, a certificate cannot be un-revoked. Issue a new certificate if re-issuance is required.
- **Metadata URL**: The `metadata_url` field is stored on-chain but the content is off-chain. Ensure your metadata service uses content-addressable URIs (e.g., IPFS) to prevent tampering.
- **ID counter**: Certificate IDs increment monotonically from 0; there is no recycling of revoked IDs.

## Storage Layout

| Key | Type | Storage class | Description |
|---|---|---|---|
| `Admin` | `Address` | Instance | Minting authority |
| `Certificate(u64)` | `CertificateRecord` | Persistent | Certificate by ID |
| `OwnerCertificates(Address)` | `Vec<u64>` | Persistent | Index: owner → cert IDs |
| `NextId` | `u64` | Instance | Monotonic certificate ID counter |
| `Revocation(u64)` | `RevocationRecord` | Persistent | Revocation record |
| `CertificateMetadata(u64)` | `CertificateMetadata` | Persistent | Extended metadata |
