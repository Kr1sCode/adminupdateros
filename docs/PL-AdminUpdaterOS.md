# AdminUpdaterOS — panel jako zamknięte urządzenie

**[AdminUpdaterOS](https://github.com/Kr1sCode/adminupdateros)** to gotowa maszyna wirtualna, na której działa wyłącznie panel adminupdater, na systemie, którego nikt nie musi ręcznie utrzymywać. Importujesz jeden dysk, uruchamiasz i kończysz konfigurację w przeglądarce — bez administrowania Linuksem, bez powłoki, bez SSH.

Dlaczego tak: nikt nie łata ręcznie systemu pod panelem (urządzenie aktualizuje się samo całym podpisanym obrazem, co tydzień z poprawkami bezpieczeństwa Debiana), dane panelu są zaszyfrowane TPM maszyny, nieudana aktualizacja sama się wycofuje, a nie ma powłoki ani SSH, które można by zaatakować.

## Co jest w środku

- **Debian 13** zbudowany narzędziem mkosi. Część systemowa (`/usr`) jest **tylko do odczytu i podpisana** (dm-verity); jądro, initrd i linia poleceń to **jeden podpisany plik** (UKI) sprawdzany przez **Secure Boot** kluczem AdminUpdaterOS.
- Partycja z danymi panelu jest zaszyfrowana (**LUKS2**) i odblokowywana przez **TPM 2.0** maszyny; **klucz odzyskiwania** pokazuje się raz na konsoli przy pierwszym starcie.
- **Dwie kopie systemu (A/B).** Aktualizacja trafia do kopii, która nie działa; po restarcie nowa wersja musi przejść **test zdrowia** (w tym odpowiedź panelu po HTTPS). Jeśli trzy razy z rzędu nie przejdzie, maszyna **sama uruchamia poprzednią wersję**.
- Aktualizacje pochodzą z wydania [updates](https://github.com/Kr1sCode/adminupdateros/releases/tag/updates) w tym repozytorium (zawsze tylko najnowsza wersja; wydania wersji zawierają `.iso` do nowych instalacji): lista plików (`SHA256SUMS`) jest **podpisana OpenPGP**, każdy plik jest z nią porównywany, a zainstalowana wersja jest sprawdzana blok po bloku z podpisaną sumą, zanim w ogóle zostanie uruchomiona. Odcięcie zasilania w trakcie aktualizacji nie rusza działającej wersji; niedokończona nowa wersja jest usuwana i instalowana ponownie przy następnej aktualizacji.
- Z sieci dostępny jest tylko **HTTPS (443)**; panel działa jako zwykły użytkownik w piaskownicy systemd. Panel jest zawsze aktualizowany razem z całym systemem — i **urządzenie robi to samo**: co godzinę sprawdza GitHuba, nową wersję od razu instaluje na drugą kopię A/B, a restart robi w wolnej chwili ([Aktualizacja panelu](PL-Aktualizacja-panelu.md)). W Maszynach maszyna z panelem ma plakietkę **appliance**.
- Każde wydanie jest **budowane i testowane automatycznie** (pierwszy start, Secure Boot, TPM, pierwsze uruchomienie panelu z MFA, powierzchnia ataku, awaryjne SSH, podrobione i źle podpisane aktualizacje, utrata zasilania w trakcie aktualizacji, aktualizacja A/B, samoczynny powrót, przywrócenie ustawień fabrycznych) i publikowane dopiero po zatwierdzeniu przez właściciela. Poprawki bezpieczeństwa Debiana są zbierane **co tydzień**.

## Instalacja

1. Pobierz `AdminUpdaterOS_<wersja>_x86-64.iso`, `SHA256SUMS` i `SHA256SUMS.gpg` z [najnowszego wydania](https://github.com/Kr1sCode/adminupdateros/releases/latest) i sprawdź je:
   ```sh
   gpg --import updates.pub.gpg        # dołączony do wydania, odcisk: strona Keys
   gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS
   ```
2. Utwórz maszynę — UEFI, TPM 2.0, 2 GB RAM, 2 rdzenie, pusty dysk 24 GB (minimum 16 GB):
   - **Proxmox VE**: typ `q35`, BIOS `OVMF (UEFI)`, **dysk EFI bez wstępnie wgranych kluczy** (urządzenie przy pierwszym starcie wgrywa własny klucz Secure Boot), dysk **TPM state** (v2.0), plik `.iso` jako CD/DVD. Karta sieciowa **bez** zapory Proxmoksa (`firewall=1` na niektórych hostach dokłada drugi NAT i odpowiedzi giną) — appliance ma własną zaporę (wpuszcza tylko 443).
   - **Hyper-V**: 2. generacja, plik `.iso` jako DVD, **Secure Boot wyłączony, moduł TPM włączony** (Ustawienia → Zabezpieczenia). Obraz jest podpisany własnym kluczem Secure Boot projektu, którego szablony Microsoftu nie znają — z włączonym Secure Boot maszyna staje z „The image's hash and certificate are not allowed”. Nie przełączaj Secure Boot po instalacji: zmienia to pomiary TPM i dysk zażąda klucza odzyskiwania.

   **Instalator** (po polsku albo po angielsku) pokazuje dyski, to, co jest na wybranym, i pyta przed jego wyczyszczeniem (domyślnie *Wróć*), sprawdza sumę kontrolną obrazu, zapisuje go i wyłącza maszynę. **Odłącz plik .iso** (Proxmox: Sprzęt → CD/DVD → Nie używaj nośnika; Hyper-V: Napęd DVD → Brak).

   Na magazynie „thin” (LVM-thin, ZFS bez kompresji) pierwszy start szyfruje całą partycję danych, więc dysk od razu zajmuje prawie całą przydzieloną przestrzeń.
**Instalator pyta** o sieć (adres statyczny, brama, DNS — albo DHCP) i pierwsze **konto administratora**: nazwę, hasło i **TOTP** — kod QR na ekranie do zeskanowania aplikacją (Aegis, Google Authenticator…), sprawdzany kodem z aplikacji. Tym kontem logujesz się od razu do panelu (hasło + kod) i do konsoli; bez kodu konfiguracji. „Później” pomija ten krok: wtedy jak dotąd strona pierwszego uruchomienia z kodem konfiguracji z konsoli.

3. Uruchom maszynę i patrz na jej konsolę: **zapisz klucz odzyskiwania dysku** (pokazuje się raz), potem otwórz pokazany tam adres panelu, porównaj odcisk certyfikatu i wpisz **jednorazowy kod konfiguracji**. Pierwsze konto dostaje TOTP z kodem aktywacyjnym, tak samo jak przy [instalacji LXC i Dockerze](PL-Instalacja.md).
4. Dodaj hosty jak zwykle ([Instalacja → Dodawanie hostów](PL-Instalacja.md#dodawanie-hostów)) — albo, gdy **przenosisz istniejący panel**, wyeksportuj w nim ustawienia (Ustawienia → Kopia ustawień) i przywróć plik na stronie pierwszego uruchomienia nowego panelu zamiast tworzyć konto: wracają ustawienia, hosty, konta i klucz SSH panelu, a hosty działają dalej bez ponownego dodawania.

## Menu na konsoli

Zamiast monitu logowania konsola maszyny pokazuje menu (po polsku albo po angielsku):

Górna część ekranu zawsze pokazuje wersję, adresy, kondycję panelu i to, czy awaryjne SSH jest włączone. Pozycje menu:

- **Dostęp do panelu** — jednorazowy kod konfiguracji (dopóki panel czeka na pierwsze uruchomienie), a dla istniejącego konta: nowe hasło albo nowy kod aktywacji TOTP.
- **Sieć i certyfikat** — DHCP albo adres statyczny, nazwa maszyny, nowy certyfikat HTTPS po zmianie adresu.
- **Aktualizacja systemu** — ręcznie (zwykle urządzenie robi to samo): sprawdzenie nowych wersji, instalacja najnowszej do drugiej kopii i restart, lista zainstalowanych wersji, uruchomienie poprzedniej wersji.
- **SSH awaryjne** — otwiera SSH **dla jednego adresu IP, jednego klucza i na ograniczony czas**, z wpisem w dzienniku audytu; zamyka się samo.
- **Diagnostyka** — test zdrowia bieżącego rozruchu, usługi z błędem, dziennik panelu i pollera, błędy systemu, łańcuch audytu (weryfikacja i ostatnie wpisy), dyski i wersje systemu.
- **Klucz odzyskiwania dysku** — utworzenie nowego (stary przestaje działać).
- **Język** (polski / angielski), **Restart / wyłączenie**.
- **Ustawienia fabryczne** — przy następnym starcie kasuje zaszyfrowaną partycję z danymi (konta, hosty, harmonogramy, audyt); system zostaje.

**Konsola wymaga zalogowania**, gdy panel ma już pierwsze konto: całe menu jest za **hasłem + TOTP** administratora (awaryjnie **kluczem odzyskiwania dysku**); wylogowanie po **5 minutach** bezczynności albo „Wyloguj”; po 5 nieudanych próbach przerwa; każde logowanie w dzienniku audytu. Mimo to ogranicz dostęp do konsoli w Proxmoksie/Hyper-V: root na hiperwizorze może dużo więcej niż konsola.

**Sieć:** przy adresie statycznym podaj też **serwery DNS** (Sieć → Serwery DNS; puste = publiczne 9.9.9.9 i 1.1.1.1) — brama nie zawsze jest serwerem DNS; po zmianie konsola sprawdza, czy nazwy się rozwiązują, bo bez tego aktualizacje systemu nie zadziałają. Przy pierwszym starcie konsola pokazuje, co się dzieje (przygotowanie zaszyfrowanego dysku danych z procentem, czekanie na sieć, pierwszy start panelu).

---
[Spis treści](PL-Start.md) · [Instalacja](PL-Instalacja.md) →
