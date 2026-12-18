# hmac

Pure-Lin SHA-512, SHA-384, SHA-256 (byte-safe), HMAC (RFC 2104 / RFC 4231), constant-time MAC verification, and HKDF (RFC 5869) key derivation for the [Lin](https://github.com/mogud/lin) programming language.

## Features

- **FIPS 180-4 Cryptographic Hashes**: `Sha256Bytes` / `Sha384Bytes` / `Sha512Bytes` operating directly on raw `List[U8]` (safe for binary payloads containing `0x00` or non-UTF8 bytes), plus `String` and lowercase hex wrappers (`Sha256Hex`, `Sha384Hex`, `Sha512Hex`).
- **RFC 2104 / RFC 4231 HMAC**: `HmacSha256`, `HmacSha384`, `HmacSha512` (both `List[U8]` and `String` / `*Hex` variants) with proper 64-byte (SHA-256) and 128-byte (SHA-384/512) block handling.
- **Constant-Time Verification**: `EqualBytes`, `VerifySha256`, `VerifySha384`, `VerifySha512` (and `*Bytes` variants) without early-exit timing leaks.
- **RFC 5869 HKDF Key Derivation**: `HkdfExtractSha256` / `HkdfExpandSha256` / `HkdfSha256` (plus SHA-384 and SHA-512 suites) with full PRK and output-length validation.
- **Byte & Hex Helpers**: `StringToBytes`, `BytesToString`, `BytesToHex`, `HexToBytes`.

## Installation

```toml
[dependencies]
"lin-community/hmac" = "0.1.0"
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
