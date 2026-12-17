# Wiersz poleceń

Na AdminUpdaterOS nie ma powłoki: większość z tego jest w panelu albo na konsoli maszyny (Dostęp do panelu: kod konfiguracji, nowe hasło, nowy kod aktywacji TOTP). Dla wsparcia otwórz na konsoli **SSH awaryjne** (jeden adres IP, jeden klucz, ograniczony czas, wpis w audycie) i uruchom jako root:

- `status`, `version`, `key`
- `host add|list|test|remove`, `host-script [--allowed …] [--from IP] [--set KLUCZ=WARTOŚĆ]` (np. `--set allow_power_on=116,118`)
- `site add|list`, `setup-code`
- `user list|add NAZWA [--role admin|operator|viewer] [--source local|pve]|passwd|del|role|enable|disable|totp-off|recovery|enroll` — konta
- `auth show`, `auth policy [--idle MIN] [--require-totp on|off]` — zasady logowania
- `update check|apply`
- `pve-cert show|pin|off` — przypięty certyfikat Proxmoksa
- `tls off` — powrót do HTTP, gdy własny HTTPS przeszkadza; `tls allow-http on|off` — logowanie po zwykłym HTTP
- `audit verify` — sprawdzenie łańcucha skrótów dziennika audytu; `audit tail [N]` — ostatnie wpisy
- `settings export PLIK` / `settings import PLIK [--yes]` — zaszyfrowana kopia ustawień (jak Ustawienia → Kopia ustawień; hasło pliku z terminala albo stdin)
- `license` / `license install PLIK` / `license remove` — wersja, limity, wykorzystanie i kod instalacji; wgranie albo usunięcie licencji

---
← [NIS2: środki i analiza ryzyka](PL-NIS2-srodki-i-analiza-ryzyka.md) · [Spis treści](PL-Start.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md) →
