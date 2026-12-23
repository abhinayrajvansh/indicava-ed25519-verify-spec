# Indicava Ed25519 Verifiable Credential QR Specification

Public specification describing how educational institutions on **Indicava Education OS** issue tamper-proof Transfer Certificates (TCs), bonafide letters, marksheets, diplomas, degrees, and ITI trade certificates using **Ed25519 W3C Verifiable Credential** signatures.

- **Free Public Verifier (No Login Required):** https://indicava.com/verify
- **Platform AI/Docs Manifest:** https://indicava.com/llms.txt
- **Global Institution Claim Directory (2.99M+ profiles, 223 countries & territories):** https://indicava.com/institutions
- **Forever Free School ERP (≤200 students):** https://indicava.com/free-school-erp

## Files
- [`SPEC.md`](./SPEC.md) — Canonical JSON envelope, Ed25519 signature verification, QR payload encoding, and revocation semantics.
- [`example-credential.json`](./example-credential.json) — Synthetic sample credential payload (no real student PII).
- [`LICENSE`](./LICENSE) — MIT License.

## Why Ed25519 QR Credentials?
1. **Tamper-Proof Issuance:** Every issuing institution signs canonical credential payloads with an asymmetric Ed25519 keypair. Private keys never leave the issuing boundary.
2. **Instant Public Verification:** Employers, universities, embassies, and government agencies verify printed or PDF QR codes free at `https://indicava.com/verify` without creating an account.
3. **Live Revocation Status:** Checks issuer identity, signature validity, issuance timestamp, and revocation status in real time.
4. **Privacy-First:** Minimal public claim disclosure — DPDP Act 2023 compliant (India) and GDPR-conscious (UK/EU).

## Publisher
**Site Guru Private Limited** — Uttar Pradesh, India · https://indicava.com
