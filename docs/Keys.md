# Keys

Every release has the public keys attached (`updates.pub.gpg`, `secureboot.crt`). Before you trust them, compare their fingerprints with the ones below.

| Key | Used for | Fingerprint |
|---|---|---|
| `updates.pub.gpg` | Checking that a downloaded release is genuine | `FE33 438C DB18 8FD2 C399  4EBD 2BB7 2BB4 B841 1873` |
| `secureboot.crt` | Secure Boot certificate of the appliance | SHA-256 `38:E9:94:BA:79:A4:CC:BD:B1:53:62:CD:F5:B8:E0:3F:19:1F:A2:7F:E5:30:F2:64:EF:D4:54:68:FF:D6:E7:0D` |
| Gate signing key (in the host's key entry) | Hosts with **New gate versions: automatic** take a new gate only when it is signed with this key | SHA-256 `B8:0B:AD:DA:CE:FB:66:E2:E4:B8:41:DF:66:55:3C:AD:2E:01:D7:07:E1:66:BD:F3:D6:01:F8:0B:EF:C3:64:94` |

## Checking the keys and a download

```sh
gpg --show-keys --with-fingerprint updates.pub.gpg
openssl x509 -in secureboot.crt -noout -fingerprint -sha256
gpg --import updates.pub.gpg
gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
```

On **Windows** (PowerShell; GnuPG from gpg4win for the signature):

```powershell
gpg --show-keys --with-fingerprint updates.pub.gpg
gpg --import updates.pub.gpg; gpg --verify SHA256SUMS.gpg SHA256SUMS
(Get-FileHash .\AdminUpdaterOS_<version>_x86-64.iso -Algorithm SHA256).Hash.ToLower()   # compare with its line in SHA256SUMS
```

A key is replaced only with a new release that is signed with both the old and the new key, and announced in the changelog.

If a fingerprint does not match, or `gpg --verify` reports a bad signature, do not use the files; download them again from the release page and report the problem.

**Polski:** klucze publiczne są dołączone do każdego wydania; przed użyciem porównaj ich odciski z tabelą powyżej. Jeśli odcisk się nie zgadza albo podpis jest błędny, nie używaj plików.

---
[Contents](README.md) · [Spis treści](PL-Start.md)
