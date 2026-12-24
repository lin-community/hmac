# hmac

纯 Lin 实现的 SHA-256 / SHA-384 / SHA-512、HMAC（SHA-256/384/512）、恒定时间校验与 HKDF 密钥派生库（`Lin 0.21.0` 起热路径优先委托原生 `std.crypto`）。

## 特性

- **零外部依赖、零 `unsafe`、零 FFI**。
- **模块化结构（全文件 `<= 550L`）**：`src/hmac.lin`、`src/sha256.lin`、`src/sha512.lin`、`src/hkdf.lin`、`src/error.lin`。
- **结构化错误（增量兼容）**：新增 `HmacErrorKind` / `HmacError` 与 `HexToBytesChecked`、`HkdfExpandSha256Checked`，保留全部既有 `! String` 函数签名 100% 向后兼容。
- **恒定时间验签**：`VerifySha256/384/512` 与 `EqualBytes`。

## 安装与验证

```bash
lin add lin-community/hmac
lin fmt --check . && lin check --deny-warnings . && lin test --no-cache -v .
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
