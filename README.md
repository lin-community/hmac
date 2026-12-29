> [!WARNING] **Deprecated** — This package has been retired and is no longer maintained. Please migrate to the official standard library modules **`std.crypto`** and **`std.hash`** shipped with Lin.

# hmac

Pure-Lin SHA-224/256/384/512, MD5, BLAKE2s (RFC 7693), HMAC (RFC 2104 / RFC 2202 / RFC 4231), constant-time MAC verification, and HKDF (RFC 5869) key derivation for the [Lin](https://github.com/linlang-dev/lin) programming language.

## Features

- **FIPS 180-4 Cryptographic Hashes**: `Sha224Bytes` / `Sha256Bytes` / `Sha384Bytes` / `Sha512Bytes` operating directly on raw `List[U8]` (safe for binary payloads containing `0x00` or non-UTF8 bytes), plus `String` and lowercase hex wrappers (`Sha224Hex`, `Sha256Hex`, `Sha384Hex`, `Sha512Hex`). SHA-256/384/512 hot paths delegate directly to `std.crypto` / `std.hash` (`Lin >= 0.21.3`).
- **Legacy MD5 & HMAC-MD5 (RFC 1321 / RFC 2202)**: `Md5Hasher`, `Md5Bytes`, `Md5Hex`, and `HmacMd5Bytes` for legacy protocol interoperability (e.g. VMess AEAD, `EVP_BytesToKey`).
- **BLAKE2s (RFC 7693)**: `Blake2sHasher` (`New`, `NewWithLen`, `NewKeyed`, `Reset`, `Update`, `UpdateString`, non-destructive `Finalize` / `FinalizeHex`), `Blake2s256`, `Blake2s256Keyed`, and `Blake2s128`.
- **Streaming SHA-2 Hashers**: `Sha224Hasher` / `Sha256Hasher` / `Sha384Hasher` / `Sha512Hasher` (`New`, `Reset`, `Update`, `UpdateString`, non-destructive `Finalize` / `FinalizeHex`) for hashing large or incrementally produced payloads without copying the full message.
- **RFC 2104 / RFC 4231 HMAC**: `HmacSha224`, `HmacSha256`, `HmacSha384`, `HmacSha512` (both `List[U8]` and `String` / `*Hex` variants) with proper 64-byte (SHA-224/256) and 128-byte (SHA-384/512) block handling.
- **Constant-Time Verification**: `EqualBytes`, `VerifySha256`, `VerifySha384`, `VerifySha512` (and `*Bytes` variants) without early-exit timing leaks.
- **RFC 5869 HKDF Key Derivation**: `HkdfExtractSha256` / `HkdfExpandSha256` / `HkdfSha256` (plus SHA-384 and SHA-512 suites) with full PRK and output-length validation.
- **Unified & Streaming HMAC API**: `Hmac(alg, key, msg)` for `HmacAlg.Sha256` / `.Sha384` / `.Sha512` / `.Sha224`, plus `HmacHasher` (`New`, `Update`, `UpdateString`, non-destructive `Finalize`) for streaming large messages without copying the full payload.
- **Byte & Hex Helpers**: `StringToBytes`, `BytesToString`, `BytesToHex`, `HexToBytes` (returns `! HmacError`).
- **Structured Errors**: `HmacErrorKind` (`InvalidHex`, `InvalidLength`, `InvalidKey`, `LimitExceeded`) and `HmacError` (both implementing `Eq` and `ToString`). All fallible APIs (`HexToBytes`, `HkdfExpandSha*`, `HkdfSha*`) return `List[U8] ! HmacError`.

## API Overview

- `Sha224Bytes` / `Sha224Hex`, `Sha224Hasher`, `HmacSha224Bytes` / `HmacSha224Hex`
- `Md5Bytes` / `Md5Hex`, `Md5Hasher`, `HmacMd5Bytes`
- `Blake2s256` / `Blake2s256Keyed` / `Blake2s128`, `Blake2sHasher` (`New`, `NewWithLen`, `NewKeyed`, `Reset`, `Update`, `UpdateString`, `Finalize`, `FinalizeHex`)
- `Sha256Bytes` / `Sha384Bytes` / `Sha512Bytes`, `Sha256` / `Sha384` / `Sha512`, `Sha256Hex` / `Sha384Hex` / `Sha512Hex`
- `Sha256Hasher` / `Sha384Hasher` / `Sha512Hasher` (`New`, `Reset`, `Update`, `UpdateString`, `Finalize`, `FinalizeHex`)
- `Hmac(alg: HmacAlg, key: List[U8], msg: List[U8]) -> List[U8]` and `HmacHasher` (`New`, `Update`, `UpdateString`, `Finalize`)
- `HmacSha256` / `HmacSha384` / `HmacSha512` (`Bytes`, `String`, `Hex` variants) and `VerifySha256` / `VerifySha384` / `VerifySha512`
- `HkdfExtractSha*` / `HkdfExpandSha*` / `HkdfSha*` for SHA-256/384/512
- `EqualBytes`, `StringToBytes`, `BytesToString`, `BytesToHex`, `HexToBytes`

Run `lin fmt --check`, `lin check --deny-warnings`, `lin test --no-cache`, and `lin bench` locally.

## Installation

```toml
[dependencies]
"lin-community/hmac" = "0.2.1"
```

```bash
lin fetch
```

## Usage

```lin
import hmac

pub fun Main() -> I64 {
	// SHA-512 & SHA-384 digests
	Println("SHA-512: ${hmac.Sha512Hex("hello lin")}")
	Println("SHA-384: ${hmac.Sha384Hex("hello lin")}")

	// Streaming SHA-256 hashing without copying the full payload
	var hasher = hmac.Sha256Hasher.New()
	hasher.Update(hmac.StringToBytes("hello "))
	hasher.UpdateString("lin")
	Println("Streaming SHA-256: ${hasher.FinalizeHex()}")

	// HMAC-SHA256 / HMAC-SHA512 signing & constant-time verification
	let secret = "super-secret-webhook-key"
	let payload = "{\"event\":\"deploy\",\"ok\":true}"
	let tag = hmac.HmacSha256(secret, payload)
	Println("HMAC-SHA256: ${hmac.BytesToHex(tag)}")

	if hmac.VerifySha256(secret, payload, tag) {
		Println("Signature verified!")
	}

	// RFC 5869 HKDF-SHA256 key derivation (32-byte derived subkey)
	let ikm = hmac.StringToBytes("master-key-material")
	let salt = hmac.StringToBytes("random-salt-bytes")
	let info = hmac.StringToBytes("lin-app-aes-256-key")
	let okm = match hmac.HkdfSha256(ikm, salt, info, 32) {
		.Ok(k) => k
		.Err(_) => return 1
	}
	Println("Derived key: ${hmac.BytesToHex(okm)}")
	0
}
```

## License

Apache-2.0
