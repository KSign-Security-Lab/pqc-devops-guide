# Algorithm-neutral API (draft)

> Status: draft

The application names an *algorithm*; the SDC layer decides which provider
performs it. Application code never includes a provider header.

## Operation families

| Family | Operations |
|:--|:--|
| AEAD | encrypt, decrypt |
| Hash | one-shot digest |
| KDF | HKDF extract-and-expand |
| Signature | keypair, sign, verify |
| KEM | keypair, encapsulate, decapsulate |

## Algorithm identifiers

Identifiers are constants named `SDC_ALG_<NAME>` where `<NAME>` is the
upper-case algorithm name with punctuation replaced by `_`, for example
`SDC_ALG_AES_256_GCM` and `SDC_ALG_ML_KEM_768`. Values are never reused;
new algorithms are appended.

## Errors

Every call returns a status code. Draft set:

- `OK`
- `INVALID_ARGUMENT` — wrong length, NULL pointer, unknown algorithm
- `BUFFER_TOO_SMALL` — the required size is written back
- `AUTH_FAILED` / `VERIFY_FAILED` — the data is bad
- `NO_PROVIDER` — nothing available can perform the operation

## Provider selection

A context holds an ordered list of providers. For each call the first
provider that supports the algorithm is used. The default order is set at
build time and can be overridden at run time without recompiling.

## Buffers

Output buffers are passed with an in/out length. If the buffer is too small
the call fails with `BUFFER_TOO_SMALL` and writes the required length, so a
caller can query sizes before allocating.

## Open questions

- ~~Partial providers~~ — resolved: allowed; the next provider in the list fills the gap.
- Do we need streaming hash in v0?
- How are keys encoded so they move between providers?

- Hybrid KEMs (classical + PQC) are **out of scope for v0**; revisit once the
  single-algorithm API is stable.

## Key encodings

Keys and signatures use one provider-independent encoding (raw for
Ed25519/X25519, SEC1 for ECDSA, FIPS 203/204 for ML-KEM/ML-DSA) so key
material moves between providers.
