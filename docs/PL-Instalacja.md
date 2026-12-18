# Instalacja i wdrożenie

AdminUpdater działa jako **AdminUpdaterOS** — zamknięta maszyna wirtualna na **Proxmox VE albo Hyper-V**, na której działa wyłącznie panel: system tylko do odczytu i podpisany (Secure Boot, dm-verity), dane panelu zaszyfrowane TPM maszyny, aktualizacje systemu A/B z samoczynnym powrotem, bez powłoki i bez SSH (zamiast tego menu na konsoli). Panel prowadzi po SSH dowolną liczbę hostów i klastrów Proxmox oraz Hyper-V; na hostach nic nie jest instalowane.

## Instalacja

1. Pobierz `AdminUpdaterOS_<wersja>_x86-64.iso`, `SHA256SUMS` i `SHA256SUMS.gpg` z [najnowszego wydania](https://github.com/Kr1sCode/adminupdateros/releases/latest) i sprawdź je (`gpg --verify SHA256SUMS.gpg SHA256SUMS && sha256sum -c --ignore-missing SHA256SUMS`, klucz: `updates.pub.gpg` dołączony do wydania, odcisk: [Keys](Keys.md)).
2. Utwórz maszynę: UEFI, TPM 2.0, 2 GB RAM, 2 rdzenie, pusty dysk 24 GB (minimum 16 GB), plik .iso jako CD/DVD.
   - **Proxmox VE**: typ `q35`, BIOS `OVMF (UEFI)`, dysk EFI **bez wstępnie wgranych kluczy**, dysk TPM state (v2.0). Karta sieciowa **bez** zapory Proxmoksa (`firewall=1` na niektórych hostach dokłada drugi NAT i odpowiedzi giną) — appliance ma własną zaporę (wpuszcza tylko 443).
   - **Hyper-V**: 2. generacja, **Secure Boot wyłączony, moduł TPM włączony** (Ustawienia → Zabezpieczenia). Obraz jest podpisany własnym kluczem Secure Boot projektu, którego szablony Microsoftu nie znają — z włączonym Secure Boot maszyna staje z „The image's hash and certificate are not allowed”. Nie przełączaj Secure Boot po instalacji: zmienia to pomiary TPM i dysk zażąda klucza odzyskiwania.
3. Uruchom maszynę: instalator (po polsku albo po angielsku) pokazuje dyski, pyta przed wyczyszczeniem wybranego (domyślnie *Wróć*), sprawdza sumę kontrolną obrazu, zapisuje go i wyłącza maszynę. Odłącz plik .iso i uruchom maszynę ponownie.
4. Na konsoli pierwszego startu: zapisz **klucz odzyskiwania dysku**, potem otwórz pokazany tam adres panelu, porównaj odcisk certyfikatu i wpisz jednorazowy **kod konfiguracji**. Utwórz pierwszego administratora; TOTP jest obowiązkowe (kod aktywacji pokaże się raz, potem 10 kodów odzyskiwania).

Krok po kroku, z menu konsoli: **[AdminUpdaterOS](PL-AdminUpdaterOS.md)**.

## Dodawanie hostów

Infrastruktura → **Dodaj host Proxmox** (albo **Dodaj host Hyper-V**, niżej). Kreator pyta tylko o **adres** i **sposób wejścia**; klucz hosta panel pobiera sam — porównaj odcisk z tym na hoście (`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) i potwierdź go raz. Hosty są grupowane według klastra Proxmoksa automatycznie; lokalizacji nie trzeba tworzyć.

| Sposób wejścia | Kiedy |
|---|---|
| **Pobierz i wklej skrypt na hoście** (zalecane) | skopiuj albo pobierz skrypt i wklej go w Proxmox → węzeł → Shell jako root; host nie musi widzieć panelu w sieci. |
| **Login i hasło roota** | panel loguje się raz i zapisuje swój wpis klucza; hasło nie jest zapisywane. Nie działa, gdy SSH wymaga TOTP albo logowanie hasłem jest wyłączone; powtarzane nieudane próby mogą sprawić, że narzędzia takie jak CrowdSec zablokują panel — wtedy użyj skryptu. |
| *Inne sposoby:* **krótka komenda** | jednorazowa (30 min): host pobiera skrypt z panelu i uruchamia go tylko przy zgodnej sumie SHA-256; host musi widzieć panel w sieci. |
| *Inne sposoby:* **klucz już jest** | np. kolejny węzeł klastra; panel tylko testuje połączenie. |

W klastrze `authorized_keys` roota jest wspólny, więc wpuszczenie panelu na jeden węzeł wpuszcza go na wszystkie; pozostałe węzły dodasz jednym kliknięciem. Szczegóły: [Infrastruktura: hosty i grupy](PL-Infrastruktura-hosty-i-lokalizacje.md).

### Hosty Hyper-V

Windows Server 2019 lub nowszy z wbudowanym serwerem OpenSSH (kreator pokazuje linię PowerShella, która go włącza, z zaporą dla wszystkich profili). Infrastruktura → **Dodaj host Hyper-V**: adres, konto administratora (`Administrator` albo `DOMENA\admin`), odcisk klucza (`ssh-keygen -lf $env:ProgramData\ssh\ssh_host_ed25519_key.pub`) i te same sposoby wejścia (skrypt albo komenda do PowerShella jako Administrator, albo jednorazowo hasło administratora). Każdy host Hyper-V jest osobną grupą. Szczegóły: [Hosty Hyper-V](PL-Hosty-Hyper-V.md).

## HTTPS

- Panel od pierwszego startu działa po **HTTPS na porcie 443** z własnym certyfikatem; odcisk jest na konsoli maszyny. Na urządzeniu otwarty jest tylko port 443.
- Za reverse proxy (np. Nginx Proxy Manager): wskaż `https://<panel>:443`, potem **Ustawienia → Połączenie → Ufaj temu proxy**.
- Nowy certyfikat po zmianie adresu: konsola maszyny → Sieć i certyfikat.


## Po instalacji

Po pierwszym zalogowaniu otwiera się kreator **Pierwsze kroki** ([Pierwsze kroki](PL-Pierwsze-kroki.md)):

1. Wybierz maszyny do aktualizacji (Maszyny → „Włącz aktualizacje”); nowe maszyny trafiają od razu do harmonogramu, chyba że wybierzesz „tylko monitoruj” (Ustawienia → Nowe maszyny).
2. Ustaw okno serwisowe i ułóż harmonogram ([Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md)); dodaj serwer [Veeam](PL-Kopie-zapasowe-Veeam.md), jeśli tam robisz kopie.
3. Ustaw [powiadomienia](PL-Powiadomienia.md) (własne ustawienia SMTP panelu).

## Aktualizacja i usuwanie

- **Aktualizacja**: panel przychodzi razem z całym obrazem systemu, a **urządzenie aktualizuje się samo** — sprawdzenie co godzinę, instalacja na drugą kopię A/B, restart w wolnej chwili, samoczynny powrót, jeśli nowa wersja nie wstanie ([Aktualizacja panelu](PL-Aktualizacja-panelu.md)). Nową wersję bramki trzeba potem zatwierdzić na hostach (Infrastruktura → Zatwierdź wersję).
- **Usuwanie**: usuń w panelu każdy host (zdejmuje z niego klucz panelu), potem usuń maszynę. Migawki w gościach zostają.

---
[Spis treści](PL-Start.md)
