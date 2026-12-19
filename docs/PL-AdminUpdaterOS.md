# AdminUpdaterOS: instalacja i konsola

**[AdminUpdaterOS](https://github.com/Kr1sCode/adminupdateros)** to zamknięta maszyna wirtualna, na której działa wyłącznie panel adminupdater: instalujesz ją z jednego pliku `.iso`, w instalatorze tworzysz pierwszego administratora, a potem pracujesz w przeglądarce — bez administrowania Linuksem, bez powłoki, bez SSH.

## Co jest w środku

- **System tylko do odczytu i podpisany**, oparty na Debianie 13, uruchamiany przez **Secure Boot** kluczem AdminUpdaterOS; poprawki bezpieczeństwa Debiana co tydzień.
- **Zaszyfrowany dysk danych związany z TPM 2.0** maszyny.
- **Dwie kopie systemu (A/B)**: aktualizacja trafia do nieużywanej kopii i po restarcie musi przejść test zdrowia, inaczej sama uruchamia się poprzednia wersja ([Aktualizacja panelu](PL-Aktualizacja-panelu.md)).
- Z sieci dostępny jest tylko **HTTPS (443)**; bez powłoki i bez SSH (poza SSH awaryjnym z konsoli). W Maszynach maszyna z panelem ma plakietkę **appliance**.

## Wymagania

UEFI, **TPM 2.0**, 2 GB RAM, 2 rdzenie, pusty dysk 24 GB (minimum 16 GB), plik `.iso` jako CD/DVD.

| Hiperwizor | Ustawienia |
|---|---|
| **Proxmox VE** | typ `q35`, BIOS `OVMF (UEFI)`, dysk EFI **bez wstępnie wgranych kluczy** (urządzenie wgrywa własny klucz), dysk **TPM State v2.0**. Karta sieciowa **bez** zapory Proxmoksa (`firewall=1` na niektórych hostach dokłada drugi NAT i odpowiedzi giną) — urządzenie ma własną zaporę. |
| **Hyper-V** | **2. generacja**, **TPM włączony, Secure Boot wyłączony** (Ustawienia → Zabezpieczenia). Obraz jest podpisany własnym kluczem projektu, którego szablony Microsoftu nie znają — z włączonym Secure Boot maszyna staje z „The image's hash and certificate are not allowed”. **Nie przełączaj Secure Boot po instalacji**: zmienia to pomiary TPM i dysk zażąda klucza odzyskiwania. Obraz startowy ma sterowniki Hyper-V. |

Na magazynie „thin” (LVM-thin, ZFS bez kompresji) pierwszy start szyfruje całą partycję danych, więc dysk od razu zajmuje prawie całą przydzieloną przestrzeń.

## Instalacja

1. Pobierz `AdminUpdaterOS_<wersja>_x86-64.iso`, `SHA256SUMS` i `SHA256SUMS.gpg` z [najnowszego wydania](https://github.com/Kr1sCode/adminupdateros/releases/latest) i sprawdź je (odcisk klucza: [Keys](Keys.md)):
   ```sh
   gpg --import updates.pub.gpg
   gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
   ```
2. Utwórz maszynę (zob. Wymagania) i uruchom ją z pliku `.iso`. Instalator jest **tylko po angielsku**, tak jak konsola (czcionka konsoli na Hyper-V nie ma polskich liter).
3. Instalator:
   - **nie pójdzie dalej bez TPM 2.0** i podpowiada, jak go dodać (Proxmox: Hardware → Add → TPM State v2.0; Hyper-V: Settings → Security → Enable Trusted Platform Module, Secure Boot wyłączony);
   - pokazuje dyski i zawartość wybranego, pyta przed jego wyczyszczeniem (domyślnie *Back*), sprawdza sumę kontrolną obrazu i zapisuje go;
   - pyta o sieć: DHCP albo adres statyczny, brama, DNS. Adres sieci i adres rozgłoszeniowy podsieci są odrzucane (np. `.39` w `/29`);
   - tworzy **pierwszego administratora**: nazwa konta, hasło wpisane dwa razy, **TOTP** (kod QR na ekranie i klucz tekstem; sprawdzany jest 6-cyfrowy kod z aplikacji). Tego kroku **nie da się pominąć** — nie ma strony pierwszego uruchomienia w przeglądarce ani kodu konfiguracji;
   - wyłącza maszynę.
4. **Odłącz plik .iso** (Proxmox: Sprzęt → CD/DVD → Nie używaj nośnika; Hyper-V: Napęd DVD → Brak) i uruchom maszynę.

## Pierwszy start

1. Przygotowanie zaszyfrowanego dysku danych (pasek postępu).
2. **Klucz odzyskiwania dysku** pokazuje się **raz** — zapisz go. To nie jest login: odblokowuje konsolę w sytuacji awaryjnej.
3. **Kody odzyskiwania TOTP** pokazują się **raz** — zachowaj je.
4. Otwórz adres panelu pokazany na konsoli, porównaj odcisk certyfikatu i zaloguj się kontem z instalatora (hasło + kod). Otworzy się kreator [Pierwsze kroki](PL-Pierwsze-kroki.md).

Jeśli panel nie ma administratora (np. po przywróceniu ustawień fabrycznych), przeglądarka i konsola to mówią: zainstaluj ponownie z pliku `.iso`.

**Przenosisz istniejący panel:** wyeksportuj w nim ustawienia (Ustawienia → Kopia ustawień), a na nowym urządzeniu zaloguj się i przywróć tam plik („Przywróć z pliku…”): wracają ustawienia, hosty, konta i klucz SSH panelu, a hosty działają dalej ([Ustawienia](PL-Ustawienia.md)).

## HTTPS

- HTTPS na porcie 443 od pierwszego startu, z własnym certyfikatem urządzenia; odcisk jest na konsoli.
- Za reverse proxy (np. Nginx Proxy Manager): wskaż `https://<panel>:443`, potem Ustawienia → Połączenie → **Ufaj temu proxy**.
- Nowy certyfikat po zmianie adresu: konsola → 2 Network and certificate.

## Konsola

Zamiast monitu logowania konsola pokazuje menu: czarne tło, szare okna, zielone zaznaczenie, strona autora po prawej stronie górnego paska. Na górze zawsze widać wersję, adresy, kondycję panelu i to, czy SSH awaryjne jest włączone.

| Pozycja | Co robi |
|---|---|
| **1 Panel access** | Adres panelu i odcisk certyfikatu; dla istniejącego konta: nowe hasło albo nowy kod aktywacji TOTP (72 h, jednorazowy). |
| **2 Network and certificate** | DHCP / adres statyczny / serwery DNS / nazwa maszyny / nowy certyfikat HTTPS. Adres sieci i rozgłoszeniowy są odrzucane. |
| **3 System update** | Ręcznie (zwykle dzieje się samo): sprawdzenie, instalacja najnowszej wersji do drugiej kopii i restart, lista wersji, uruchomienie poprzedniej. |
| **4 Break-glass SSH** | SSH dla **jednego adresu IP, jednego klucza, na ograniczony czas**, z wpisem w audycie; zamyka się samo. |
| **5 Diagnostics** | Test zdrowia rozruchu, usługi z błędem, dziennik panelu, błędy systemu, dziennik audytu (weryfikacja, ostatnie wpisy), dyski, wersje. |
| **6 Disk recovery key** | Nowy klucz (stary przestaje działać). |
| **8 Reboot / power off** | Restart albo wyłączenie maszyny. |
| **9 Factory reset** | Przy następnym starcie kasuje zaszyfrowaną partycję danych (konta, hosty, harmonogramy, audyt); system zostaje. Potem zainstaluj ponownie z `.iso`. |
| **0 Sign out** | Kończy sesję konsoli. |

- **Logowanie:** całe menu wymaga **hasła + TOTP** administratora (awaryjnie **klucza odzyskiwania dysku**). Wylogowanie po **5 minutach** bezczynności; po 5 nieudanych próbach przerwa; każde logowanie w audycie. Mimo to ogranicz dostęp do konsoli w Proxmoksie/Hyper-V.
- **DNS:** przy adresie statycznym podaj też serwery DNS (2 → DNS servers; puste = 9.9.9.9 i 1.1.1.1). Konsola sprawdza, czy nazwy się rozwiązują — bez tego aktualizacje systemu nie działają.

## SSH awaryjne i wiersz poleceń

Dla wsparcia otwórz SSH awaryjne (konsola → 4) i jako root uruchom `adminupdater …`:

| Polecenie | Do czego |
|---|---|
| `status`, `version`, `key` | stan, wersja, klucz SSH panelu |
| `host add\|list\|test\|remove`, `host-script [--allowed …] [--from IP] [--set KLUCZ=WARTOŚĆ]` | hosty; ustawienia hosta, np. `--set allow_power_on=116,118` |
| `site add\|list` | grupy |
| `user list\|add NAZWA [--role admin\|operator\|viewer] [--source local\|pve]\|passwd\|del\|role\|enable\|disable\|totp-off\|recovery\|enroll` | konta |
| `auth show`, `auth policy [--idle MIN] [--require-totp on\|off]` | zasady logowania |
| `update check\|apply` | aktualizacje |
| `pve-cert show\|pin\|off` | przypięty certyfikat Proxmoksa |
| `tls off`, `tls allow-http on\|off` | powrót do HTTP; logowanie po zwykłym HTTP |
| `audit verify`, `audit tail [N]` | sprawdzenie spójności dziennika audytu; ostatnie wpisy |
| `settings export PLIK`, `settings import PLIK [--yes]` | zaszyfrowana kopia ustawień |
| `license`, `license install PLIK`, `license remove` | licencja |

## Usuwanie

Usuń w panelu każdy host (zdejmuje z niego klucz panelu), potem usuń maszynę. Migawki w gościach zostają.

**Zobacz też:** [Pierwsze kroki](PL-Pierwsze-kroki.md) · [Aktualizacja panelu](PL-Aktualizacja-panelu.md) · [Konta i logowanie](PL-Konta-role-i-logowanie.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)

---
[Spis treści](PL-Start.md)
