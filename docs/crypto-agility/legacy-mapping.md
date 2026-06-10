# Legacy-to-SDC mapping (draft)

> Status: draft

Legacy code calls a crypto provider directly. A mapping rule describes how to
recognise such a call and which SDC operation replaces it.

## OpenSSL (C)

| Legacy call | SDC family | Notes |
|:--|:--|:--|
| `EVP_EncryptInit_ex` + `EVP_aes_256_gcm` | AEAD | tag handling moves into SDC |
| `EVP_Digest` / `EVP_DigestInit_ex` | Hash | |
| `EVP_PKEY_derive` (HKDF) | KDF | |
| `EVP_DigestSign` / `EVP_DigestVerify` | Signature | |
| `RSA_public_encrypt` (key transport) | KEM | replaced by a KEM; not mapped 1:1 |

## Java (JCA)

| Legacy call | SDC family |
|:--|:--|
| `Cipher.getInstance("AES/GCM/NoPadding")` | AEAD |
| `MessageDigest.getInstance("SHA-256")` | Hash |
| `Signature.getInstance("SHA256withECDSA")` | Signature |
| `KeyAgreement.getInstance("ECDH")` | KEM (via hybrid, later) |

## Rule format

```yaml
id: openssl-aes-gcm-encrypt
language: c
match:
  call: EVP_EncryptInit_ex
  args:
    cipher: EVP_aes_256_gcm
replace:
  family: aead
  algorithm: SDC_ALG_AES_256_GCM
  operation: encrypt
severity: info
```
