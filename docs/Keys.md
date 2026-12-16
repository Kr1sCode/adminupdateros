# Keys

Every release has the public keys attached (`updates.pub.gpg`, `secureboot.crt`). Before you trust them, compare
their fingerprints with the ones below.

| File | What it is | Fingerprint |
|---|---|---|
| `updates.pub.gpg` | OpenPGP key that signs `SHA256SUMS` of every release (the appliance checks it before every update) | `FE33 438C DB18 8FD2 C399  4EBD 2BB7 2BB4 B841 1873` |
| `secureboot.crt` | Secure Boot / dm-verity / TPM policy certificate (enrolled by the appliance on its first start) | SHA-256 `38:E9:94:BA:79:A4:CC:BD:B1:53:62:CD:F5:B8:E0:3F:19:1F:A2:7F:E5:30:F2:64:EF:D4:54:68:FF:D6:E7:0D` |

```sh
gpg --show-keys --with-fingerprint updates.pub.gpg
openssl x509 -in secureboot.crt -noout -fingerprint -sha256
gpg --import updates.pub.gpg
gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
```

**Polski:** klucze publiczne są dołączone do każdego wydania; przed użyciem porównaj ich odciski z tabelą powyżej.

---
[Contents](README.md) · [Spis treści](PL-Start.md)
