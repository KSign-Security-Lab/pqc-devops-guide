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
