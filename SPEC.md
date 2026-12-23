# Technical Specification: Indicava Ed25519 QR Credentials (v1.0)

## 1. Overview
Indicava Education OS represents issued academic documents (Transfer Certificates, Bonafide Certificates, Marksheets, Transcripts, Degrees, Diplomas, and ITI/Polytechnic Trade Certificates) as JSON objects signed using **Ed25519** (`EdDSA` over Curve25519) aligned with the **W3C Verifiable Credentials Data Model**.

## 2. Verification Endpoint
Public verification requires zero authentication or account creation:

- **Web Verifier:** `https://indicava.com/verify/<credential_id>`
- **QR Payload URL:** `https://indicava.com/verify/<credential_id>?h=<sha256_prefix>`

## 3. Canonical Payload Structure
```json
{
  "@context": ["https://www.w3.org/2018/credentials/v1"],
  "id": "urn:indicava:vc:<issuer_code>:<credential_id>",
  "type": ["VerifiableCredential", "AcademicCredential"],
  "issuer": {
    "id": "did:web:indicava.com:issuers:<issuer_slug>",
    "name": "<Institution Name>",
    "country": "<ISO-3166-1 alpha-2>",
    "registryCode": "<UDISE+/AISHE/NCVT/URN/NCES>"
  },
  "issuanceDate": "2026-12-22T00:00:00Z",
  "credentialSubject": {
    "documentType": "transfer_certificate | marksheet | bonafide | degree",
    "referenceNumber": "<Document Serial>",
    "subjectHash": "sha256:<hex>"
  },
  "proof": {
    "type": "Ed25519Signature2020",
    "created": "2026-12-22T00:00:00Z",
    "verificationMethod": "did:web:indicava.com:issuers:<issuer_slug>#key-1",
    "proofPurpose": "assertionMethod",
    "proofValue": "<base64url-ed25519-signature>"
  }
}
```

## 4. Verification Procedure
1. Parse the credential ID and optional SHA-256 prefix from the scanned QR URL.
2. Fetch the issuer's active Ed25519 public key from the trust registry.
3. Canonicalize the credential JSON **excluding** `proof.proofValue` using deterministic UTF-8 key sorting.
4. Verify the Ed25519 signature over the canonical bytes against the issuer public key.
5. Check the live revocation list (`valid` | `revoked` | `superseded`).
6. Confirm the issuer's trust key was active at `issuanceDate`.

## 5. Privacy & Regulatory Alignment
- **DPDP Act 2023 (India):** Public lookups reveal only issuer identity, document type, status, and minimal masked verification metadata unless explicit holder consent is presented.
- **GDPR / FERPA Conscious:** Per-campus isolated databases prevent cross-institution correlation.
