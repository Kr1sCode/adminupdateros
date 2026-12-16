# Updating the panel

Releases are checked on GitHub (`https://` only). A panel release is trusted only when:

- its **signed manifest** (name, version, SHA-256, size) carries a valid Ed25519 signature of the release key built into the panel — it binds the version number to the package, so an old signed package cannot be passed off as a "new" one;
- the version is **newer** than the running one (no downgrade to a vulnerable version);
- the package matches the manifest's hash and size and has its own valid signature.

On **[AdminUpdaterOS](AdminUpdaterOS.md)** the panel never updates itself (Settings → Version says so): it comes with the whole signed system image. The appliance checks for a new image and installs it from its console (Update), into the second slot; it restarts into the new one and, if the new one does not come up, goes back to the previous one by itself. Your data and settings stay on the encrypted data partition. A new gate version must then be approved on the hosts (Infrastructure).

---
← [Settings](Settings.md) · [Contents](README.md) · [Security](Security.md) →
