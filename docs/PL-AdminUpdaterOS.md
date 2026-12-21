# AdminUpdaterOS: instalacja i konsola

**[AdminUpdaterOS](https://github.com/Kr1sCode/adminupdateros)** to gotowa maszyna wirtualna, na której działa wyłącznie panel adminupdater. Instalujesz ją z jednego pliku `.iso`, w instalatorze tworzysz pierwszego administratora, a potem pracujesz w przeglądarce. Nie ma Linuksa do administrowania ani powłoki (poza SSH awaryjnym, które włączasz z konsoli maszyny dla jednego adresu i na ograniczony czas).

- Z sieci dostępny jest tylko **HTTPS (443)**; port 80 jedynie przekierowuje na HTTPS.
- System aktualizuje się sam ([Aktualizacja panelu](PL-Aktualizacja-panelu.md)).
- Twoje dane są na zaszyfrowanym dysku wewnątrz maszyny.
- W Maszynach maszyna z panelem ma plakietkę **appliance**.

## Wymagania

UEFI, **TPM 2.0**, 2 GB RAM, 2 rdzenie, pusty dysk 24 GB (minimum 16 GB), plik `.iso` podłączony jako CD/DVD.

| Hiperwizor | Ustawienia |
|---|---|
| **Proxmox VE** | Typ `q35`, BIOS `OVMF (UEFI)`, dysk EFI **bez wstępnie wgranych kluczy**, dysk **TPM State v2.0**. **Wyłącz zaporę Proxmoksa na karcie sieciowej** (inaczej odpowiedzi mogą ginąć); urządzenie ma własną zaporę. |
| **Hyper-V** | **2. generacja**, **TPM włączony, Secure Boot wyłączony** (Ustawienia → Zabezpieczenia). Z włączonym Secure Boot maszyna staje z komunikatem „The image's hash and certificate are not allowed”. **Nie zmieniaj Secure Boot ani TPM po instalacji**: dysk zażąda wtedy klucza odzyskiwania. |

Na magazynie „thin” (LVM-thin, ZFS bez kompresji) dysk zaraz po pierwszym starcie zajmuje prawie całą przydzieloną przestrzeń.

## Instalacja

1. Pobierz `AdminUpdaterOS_<wersja>_x86-64.iso`, `SHA256SUMS` i `SHA256SUMS.gpg` z [najnowszego wydania](https://github.com/Kr1sCode/adminupdateros/releases/latest) i sprawdź je (odcisk klucza: [Keys](Keys.md)):
   ```sh
   gpg --import updates.pub.gpg
   gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
   ```
2. Utwórz maszynę (zob. Wymagania) i uruchom ją z pliku `.iso`. Instalator i konsola są tylko po angielsku.
3. Przejdź przez instalator:
   - Jeśli zgłasza **brak TPM 2.0**, dodaj go (Proxmox: Hardware → Add → TPM State v2.0; Hyper-V: Settings → Security → Enable Trusted Platform Module, Secure Boot wyłączony).
   - Wybierz dysk. Instalator pokazuje jego zawartość i pyta przed wyczyszczeniem (domyślnie *Back*).
   - Ustaw sieć: DHCP albo adres statyczny, brama i DNS. Adres sieci i adres rozgłoszeniowy podsieci są odrzucane.
   - Utwórz **pierwszego administratora**: nazwa konta, hasło (dwa razy) i **TOTP** (zeskanuj kod QR, wpisz 6-cyfrowy kod). Tego kroku nie da się pominąć; w przeglądarce nie ma strony konfiguracji.
   - Maszyna się wyłącza.
4. **Odłącz plik .iso** (Proxmox: Sprzęt → CD/DVD → Nie używaj nośnika; Hyper-V: Napęd DVD → Brak) i uruchom maszynę.

## Pierwszy start

1. Przygotowanie dysku danych (pasek postępu).
2. **Klucz odzyskiwania dysku** pokazuje się **raz**. Zapisz go i przechowuj bezpiecznie. To nie jest login; odblokowuje konsolę w sytuacji awaryjnej.
3. **Kody odzyskiwania TOTP** pokazują się **raz**. Zachowaj je.
4. Otwórz adres panelu pokazany na konsoli, porównaj odcisk certyfikatu i zaloguj się kontem z instalatora. Otworzy się kreator [Pierwsze kroki](PL-Pierwsze-kroki.md).

Jeśli panel zgłasza brak administratora (np. po przywróceniu ustawień fabrycznych), zainstaluj ponownie z pliku `.iso`.

**Przenosisz istniejący panel:** w starym panelu wyeksportuj ustawienia (Ustawienia → Kopia ustawień). Na nowym urządzeniu zaloguj się i użyj „Przywróć z pliku…”. Wracają ustawienia, hosty, konta i klucz SSH panelu, a hosty działają dalej ([Ustawienia](PL-Ustawienia.md)).

## HTTPS

- Panel działa przez HTTPS na porcie 443 od pierwszego startu, z własnym certyfikatem. Odcisk jest na konsoli.
- Za reverse proxy (np. Nginx Proxy Manager): wskaż `https://<panel>:443`, potem Ustawienia → Połączenie → **Ufaj temu proxy**.
- Po zmianie adresu utwórz nowy certyfikat: konsola → 2 Network and certificate.

## Konsola

Konsola maszyny pokazuje menu. Na górnym pasku widać wersję, adresy, kondycję panelu i to, czy SSH awaryjne jest włączone. Aby korzystać z menu, zaloguj się **hasłem + TOTP** administratora (awaryjnie: **kluczem odzyskiwania dysku**). Konsola wylogowuje po kilku minutach bezczynności. Mimo to ogranicz w Proxmoksie/Hyper-V, kto może otworzyć konsolę maszyny.

| Pozycja | Do czego służy |
|---|---|
| **1 Panel access** | Adres panelu i odcisk certyfikatu; nowe hasło albo nowy kod aktywacji TOTP dla konta (ważny 72 h, jednorazowy). |
| **2 Network and certificate** | Zmiana DHCP / adresu statycznego, serwerów DNS, nazwy maszyny; nowy certyfikat HTTPS. |
| **3 System update** | Ręczna aktualizacja (zwykle dzieje się sama): sprawdzenie, instalacja i restart, lista wersji, uruchomienie poprzedniej wersji. |
| **4 Break-glass SSH** | SSH dla **jednego adresu IP i jednego klucza, na ograniczony czas**. Zamyka się samo i trafia do dziennika audytu. |
| **5 Diagnostics** | Test zdrowia, usługi z błędem, dziennik panelu, błędy systemu, dziennik audytu, **test sieci**, dyski, wersje. |
| **6 Disk recovery key** | Nowy klucz odzyskiwania (stary przestaje działać). |
| **8 Reboot / power off** | Restart albo wyłączenie maszyny. |
| **9 Factory reset** | Skasowanie wszystkich danych panelu (konta, hosty, harmonogramy, audyt) przy następnym starcie. Potem zainstaluj ponownie z `.iso`. |
| **0 Sign out** | Koniec sesji konsoli. |

### Typowe zadania w konsoli

- **Adres statyczny:** podaj też serwery DNS (2 → DNS servers; puste = 9.9.9.9 i 1.1.1.1). Bez działającego DNS aktualizacje systemu się nie udają.
- **Po starcie kondycja pokazuje „checking…” (żółte):** odczekaj kilka minut. Dopiero **problem** oznacza, że test zdrowia naprawdę się nie udał; wtedy zajrzyj do 5 Diagnostics.
- **Problemy z siecią:** uruchom 5 → test sieci. Sprawdza adresy, bramę, DNS, dostęp do internetu, źródło aktualizacji i zegar, opcjonalnie też jeden wpisany host (adres albo adres:port). Ostatnia linia mówi, co poprawić najpierw, np. *„Internet jest, DNS nie działa: popraw serwery DNS (menu 2)”*.

## SSH awaryjne i wiersz poleceń

Używaj tylko na prośbę wsparcia. Otwórz SSH awaryjne (konsola → 4), połącz się jako root i uruchom `adminupdater …`:

| Polecenie | Do czego |
|---|---|
| `status`, `version`, `key` | stan, wersja, klucz SSH panelu |
| `host add\|list\|test\|remove`, `host-script …` | hosty i ustawienia hostów |
| `site add\|list` | grupy |
| `user list\|add\|passwd\|del\|role\|enable\|disable\|totp-off\|recovery\|enroll` | konta |
| `auth show`, `auth policy …` | zasady logowania |
| `update check\|apply` | aktualizacje |
| `pve-cert show\|pin\|off` | zapamiętany certyfikat Proxmoksa |
| `tls off`, `tls allow-http on\|off` | powrót do HTTP; logowanie po zwykłym HTTP |
| `audit verify`, `audit tail [N]` | sprawdzenie dziennika audytu; ostatnie wpisy |
| `settings export PLIK`, `settings import PLIK` | kopia ustawień |
| `license`, `license install PLIK`, `license remove` | licencja |

## Usuwanie

Usuń w panelu każdy host (zdejmuje to z hosta klucz panelu), potem usuń maszynę. Migawki w gościach zostają.

**Zobacz też:** [Pierwsze kroki](PL-Pierwsze-kroki.md) · [Aktualizacja panelu](PL-Aktualizacja-panelu.md) · [Konta i logowanie](PL-Konta-role-i-logowanie.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)

---
[Spis treści](PL-Start.md)
