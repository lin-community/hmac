# hmac

纯 Lin 实现的 SHA-224/256/384/512、MD5、BLAKE2s、HMAC（SHA-224/256/384/512 & MD5）、恒定时间校验与 HKDF 密钥派生库（`Lin >= 0.21.3` 热路径委托原生 `std.crypto` / `std.hash`）。

## 特性

- **零外部依赖、零 `unsafe`、零 FFI**。
- **模块化结构（全文件 `<= 550L`）**：`src/hmac.lin`、`src/sha224.lin`、`src/sha256.lin`、`src/sha512.lin`、`src/md5.lin`、`src/blake2s.lin`、`src/hkdf.lin`、`src/error.lin`。
- **结构化错误（`0.2.0`）**：`HmacErrorKind` / `HmacError`（实现 `Eq` 与 `ToString`）；全部可失败函数（`HexToBytes`、`HkdfExpandSha*`、`HkdfSha*`）均直接返回 `List[U8] ! HmacError`，并保留 `HexToBytesChecked` 与 `HkdfExpandSha256Checked`。
- **恒定时间验签**：`VerifySha256/384/512` 与 `EqualBytes`。

## 安装与验证

```bash
lin add lin-community/hmac
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
