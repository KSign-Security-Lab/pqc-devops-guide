# Legacy-to-SDC mapping (draft)

> Status: draft

Legacy code calls a crypto library directly. A mapping rule describes how to
recognise such a call and which SDC operation replaces it.

## OpenSSL (C)

| Legacy call | SDC family | Notes |
|:--|:--|:--|
| `EVP_EncryptInit_ex` + `EVP_aes_256_gcm` | AEAD | tag handling moves into SDC |
| `EVP_Digest` / `EVP_DigestInit_ex` | Hash | |
| `EVP_PKEY_derive` (HKDF) | KDF | |
| `EVP_DigestSign` / `EVP_DigestVerify` | Signature | |
| `RSA_public_encrypt` (key transport) | KEM | replaced by KEM, not mapped 1:1 |
