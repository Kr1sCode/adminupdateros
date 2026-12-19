# Rozwiązywanie problemów

Typowe problemy i ich rozwiązania, pogrupowane według miejsca, w którym się pojawiają; jeśli nic tu nie pomoże, [zgłoś błąd](PL-Dziennik-techniczny.md#zgłoś-błąd).

## Instalacja i urządzenie

| Problem | Rozwiązanie |
|---|---|
| **Instalator mówi, że maszyna nie ma TPM 2.0** | Dodaj go i uruchom ponownie — Proxmox: Hardware → Add → TPM State v2.0; Hyper-V: Ustawienia → Zabezpieczenia → Włącz moduł TPM (Secure Boot wyłączony). |
| **Hyper-V: „The image's hash and certificate are not allowed”** | Secure Boot jest włączony z szablonem Microsoftu. Wyłącz go dla tej maszyny (Ustawienia → Zabezpieczenia albo `Set-VMFirmware -VMName <nazwa> -EnableSecureBoot Off`), TPM zostaw włączony. |
| **Panel nie odpowiada pod swoim adresem** | Sprawdź, czy adres nie jest adresem sieci ani rozgłoszeniowym podsieci (np. `.39` w `/29`); na Hyper-V sprawdź przełącznik wirtualny i VLAN karty maszyny. |
| **Aktualizacja systemu: „Could not resolve hostname”** | DNS: konsola → 2 Network and certificate → DNS servers. Przepuść też HTTPS do `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`. |
| **Urządzenie nie restartuje się do nowej wersji** | Ustawienia → Wersja mówi, na co czeka restart (trwająca partia, termin w ciągu 30 minut, „Wstrzymaj wszystko”). |

## Logowanie

| Problem | Rozwiązanie |
|---|---|
| **„Invalid credentials” przy pierwszym logowaniu** | Zaloguj się na konsoli **kluczem odzyskiwania dysku** → 1 Panel access → ustaw nowe hasło albo wydaj nowy kod aktywacji TOTP. |
| **Panel nie ma administratora** (np. po ustawieniach fabrycznych) | Zainstaluj ponownie z `.iso`; pierwszego administratora tworzy tylko instalator. |
| **Logowanie zablokowane: inny certyfikat** | Jeśli certyfikat Proxmoksa zmieniono celowo: `adminupdater pve-cert pin`. |

## Hosty

| Problem | Rozwiązanie |
|---|---|
| **Dodanie hosta: nie da się pobrać klucza hosta** | Panel łączy się z portem 22 hosta ze swojego adresu; routing i zapory (np. VPN) muszą przepuszczać panel → host:22. |
| **Dodanie hosta: hasło roota nie działa** | SSH wymaga TOTP albo nie przyjmuje hasła — użyj „Pobierz i wklej skrypt na hoście”. Zdejmij ewentualną blokadę adresu panelu w CrowdSec/fail2ban. |
| **„host odrzucił klucz panelu”** | Wpis klucza zniknął (np. host dołączył do klastra) albo zmienił się adres panelu: Infrastruktura → „Wpuść ponownie…”. |
| **„Odrzucone przez host”** | Prefiks migawek nie jest dozwolony na hoście albo host dodano przed 0.4.4. **Białą listę hosta usunięto w 0.4.4** — maszyny wybierasz w panelu — ale taki host może mieć jeszcze stare ograniczenie maszyn: Infrastruktura → „Zezwól na wszystkie maszyny…”, raz zatwierdź na hoście. |

## Aktualizacje

| Problem | Rozwiązanie |
|---|---|
| **Maszyna czeka na pierścień** („⏸ czeka na pierścień”) | Żadna maszyna z niższego pierścienia nie została pomyślnie zaktualizowana co najmniej N godzin temu w ciągu ostatnich 7 dni albo błąd w niższym pierścieniu nie jest jeszcze potwierdzony. Potwierdź go, przeprowadź niższy pierścień albo użyj „Aktualizuj teraz” ([Pierścienie aktualizacji](PL-Maszyny.md#pierścienie-aktualizacji)). |
| **Termin pominięty** | Panel albo host był niedostępny albo trwała kopia, a minął spóźniony termin. Maszyna czeka na następny termin. |
| **„aktualizacja odłożona do końca kopii”** | Na tej maszynie pracowała sesja Veeama; aktualizacja czeka ([Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md)). |
| **Migawka nieudana: „snapshot feature is not available”** | Maszyna ma montowany katalog hosta (`mp0: /ścieżka,mp=/…`) albo dysk na magazynie bez migawek; sprawdź `pct config <ID>`. Wyłącz „Migawka przed aktualizacją” (zabezpieczeniem zostaje kopia) albo przenieś dane na ZFS, LVM-thin lub Ceph. |
| **Brak QEMU Guest Agenta** | Zainstaluj i uruchom agenta w VM i ustaw „agent: 1”. |
| **rc=137** | Zabrakło pamięci: włącz więcej RAM na czas aktualizacji albo podnieś RAM kontenera. |

## Veeam i e-mail

| Problem | Rozwiązanie |
|---|---|
| **Skrypt Veeama zatrzymał się na `[FAIL]`** | Linia mówi, który krok się nie udał i dlaczego (uprawnienia, moduł Veeama, instalacja OpenSSH, zapora, wpis klucza); popraw to i uruchom skrypt ponownie. |
| **Veeam REST: „License restrictions apply”** | Community Edition blokuje REST API — użyj PowerShella przez SSH. |
| **Nie przychodzą e-maile** | Ustawienia → Powiadomienia → **Wyślij test** pokazuje odpowiedź SMTP; sprawdź serwer, port, szyfrowanie, login i czy wyniki zadań nie są ustawione na „nie wysyłaj”. Nieudane wysyłki są w [dzienniku technicznym](PL-Dziennik-techniczny.md). |

## Zgłaszanie błędu

Ustawienia → Dziennik → **Zgłoś błąd**: „Kopiuj zamaskowany fragment” maskuje adresy, nazwy, konta i domeny, a „Zgłoś błąd na GitHubie” otwiera publiczne zgłoszenie. Panel sam niczego nie wysyła — **przejrzyj tekst przed wysłaniem**.

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Dziennik techniczny](PL-Dziennik-techniczny.md) · [Zdarzenia i Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md)

---
[Spis treści](PL-Start.md)
