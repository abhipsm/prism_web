# Security model (proposed)

## Signed identity

Each unit receives a cryptographically random identifier. Sign a canonical payload containing format version, issuer, key ID and unit ID using Ed25519. The original expiry remains authoritative in the registry, with audited corrections rather than silent replacements. Verify the signature with a key from the trusted issuer registry; reject unsupported versions, malformed data and revoked keys.

Production QR codes should use a stable official entry point or a trusted scanner. Do not embed customer data, secrets or private keys in QR codes. Keep signing keys in a managed secret store and rotate them with key IDs; incident response should support revoking compromised keys.

## Threats and safeguards

| Threat | Proposed control | Residual limitation |
| --- | --- | --- |
| Altered printed date | OCR comparison against original record | OCR may be ambiguous or wrong. |
| Invented or modified unit ID | Signature and registry validation | Stolen valid signatures can be replayed on clones. |
| Copied QR on another pack | Flag repeated or implausible scan patterns | Normal repeat scans can cause false positives. |
| Transferred authentic label | Tamper-evident label and hidden code option | Packaging controls deter transfer but cannot guarantee it. |
| Fake verification website | Trusted scanner/domain and official verification | A scratch code alone cannot defeat phishing. |
| Hidden expired inventory | Lifecycle events plus authoritative expiry check | Unrecorded transfers cannot be traced. |
| Unauthorized record edits | Role-based permissions, auditable updates and key isolation | Insiders and compromised accounts require review and containment. |
| Unavailable verifier | Unknown result; hold checkout for review | Offline service limits availability. |

## Hidden-code option

A random scratch-to-reveal code may be registered at production and validated through the trusted verifier. Store a keyed hash instead of plaintext, rate-limit attempts and record first redemption. Subsequent attempts trigger a warning rather than automatic fraud attribution. This is an optional packaging feature requiring a pilot.

## Privacy and anomaly handling

Collect minimal scan metadata. Coarse region and authenticated retailer ID may be useful when consent and pilot requirements permit. Avoid precise consumer location, unnecessary identifiers and persistent raw label images. Define retention and deletion before testing.

Treat anomaly scores as prompts for human investigation; do not label a retailer fraudulent solely from duplicates or a low-confidence OCR result. Use separate security, date and lifecycle outcomes. PRISM cannot certify food safety.

No cryptographic implementation, penetration test or production assurance currently exists.
