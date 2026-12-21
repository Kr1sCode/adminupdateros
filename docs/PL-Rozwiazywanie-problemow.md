# Rozwiązywanie problemów

Typowe problemy, pogrupowane według miejsca, w którym się pojawiają: objaw → prawdopodobna przyczyna → co zrobić. Jeśli nic tu nie pomoże, sprawdź [dziennik techniczny](PL-Dziennik-techniczny.md) i [zgłoś błąd](PL-Dziennik-techniczny.md#zgłoś-błąd).

## Instalacja i urządzenie

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| Instalator mówi, że maszyna nie ma TPM 2.0 | Maszyna wirtualna nie ma wirtualnego TPM. | Dodaj go i uruchom ponownie. Proxmox: Hardware → Add → TPM State v2.0. Hyper-V: Ustawienia → Zabezpieczenia → Włącz moduł TPM (Secure Boot wyłączony). |
| Hyper-V: „The image's hash and certificate are not allowed” | Secure Boot jest włączony z szablonem Microsoftu. | Wyłącz Secure Boot dla tej maszyny (Ustawienia → Zabezpieczenia albo `Set-VMFirmware -VMName <nazwa> -EnableSecureBoot Off`); TPM zostaw włączony. |
| Panel nie odpowiada pod swoim adresem | Adres jest adresem sieci albo rozgłoszeniowym podsieci (np. `.39` w `/29`) albo maszyna jest w złym przełączniku/VLAN-ie. | Użyj poprawnego adresu hosta; na Hyper-V sprawdź przełącznik wirtualny i VLAN karty maszyny. |
| Aktualizacja systemu: „Could not resolve hostname” | Brak działającego DNS albo zablokowany wychodzący HTTPS. | Konsola → 2 Network and certificate → DNS servers. Przepuść HTTPS do `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`. |
| Urządzenie nie restartuje się do nowej wersji | Restart czeka na trwającą partię, zbliżający się termin albo „Wstrzymaj wszystko”. | Ustawienia → Wersja pokazuje, na co czeka. Poczekaj albo zdejmij wstrzymanie. |

## Logowanie

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| „Invalid credentials” przy pierwszym logowaniu | Złe hasło albo TOTP ustawione podczas instalacji. | Na konsoli zaloguj się **kluczem odzyskiwania dysku** → 1 Panel access → ustaw nowe hasło albo wydaj nowy kod aktywacji TOTP. |
| Panel nie ma administratora | Przywrócono ustawienia fabryczne. | Zainstaluj ponownie z `.iso`; pierwszego administratora tworzy tylko instalator. |
| Logowanie zablokowane: inny certyfikat | Zmienił się certyfikat hosta Proxmox używanego do logowania. | Jeśli zmieniono go celowo, uruchom `adminupdater pve-cert pin` przez SSH awaryjne. Jeśli nie — najpierw ustal dlaczego. |
| Zgubiony telefon z aplikacją uwierzytelniającą | — | Użyj kodu odzyskiwania albo poproś administratora o reset TOTP ([Konta](PL-Konta-role-i-logowanie.md#moje-konto-i-sesje)). |

## Hosty

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| Dodanie hosta: nie da się pobrać klucza hosta | Panel nie dociera do portu 22 hosta (routing, zapora, VPN). | Przepuść ruch panel → host:22 z adresu panelu. |
| Dodanie hosta: hasło roota nie działa | SSH wymaga TOTP albo nie przyjmuje haseł, albo adres panelu jest zablokowany. | Użyj „Pobierz i wklej skrypt na hoście”. Zdejmij ewentualną blokadę adresu panelu w CrowdSec/fail2ban. |
| „host odrzucił klucz panelu” | Wpis klucza panelu zniknął z hosta (np. host dołączył do klastra) albo zmienił się adres panelu. | Infrastruktura → „Wpuść ponownie…”. |
| „Odrzucone przez host” | Prefiks migawek nie jest dozwolony na hoście albo host dodany w starszej wersji nadal ogranicza, których maszyn panel może dotykać. | Infrastruktura → „Zezwól na wszystkie maszyny…” i raz zatwierdź na hoście. |

## Aktualizacje

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| „⏸ czeka na pierścień” | Żadna maszyna z niższego pierścienia nie zaktualizowała się pomyślnie wystarczająco dawno (ustawienie „Odstęp między pierścieniami aktualizacji”) albo błąd w niższym pierścieniu nie jest potwierdzony. | Potwierdź błąd, przeprowadź niższy pierścień albo użyj „Aktualizuj teraz” ([Pierścienie aktualizacji](PL-Maszyny.md#pierścienie-aktualizacji)). |
| Termin pominięty | Panel albo host był niedostępny albo trwała kopia, aż minął spóźniony termin. | Nic nie trzeba robić; maszyna czeka na następny termin. Jeśli się powtarza, sprawdź host. |
| „aktualizacja odłożona do końca kopii” | Na tej maszynie pracowała sesja Veeama. | Nic nie trzeba robić; aktualizacja ruszy po kopii ([Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md)). |
| Migawka nieudana: „snapshot feature is not available” | Kontener ma montowany katalog hosta (`mp0: /ścieżka,mp=/…`) albo dysk na magazynie bez migawek. | Sprawdź `pct config <ID>`. Wyłącz „Migawka przed aktualizacją” (zabezpieczeniem zostaje kopia) albo przenieś dane na ZFS, LVM-thin lub Ceph. |
| Brak QEMU Guest Agenta | Agent nie jest zainstalowany, uruchomiony albo włączony dla VM. | Zainstaluj i uruchom agenta w VM i ustaw „agent: 1”. |
| Aktualizacja nieudana z rc=137 | Zabrakło pamięci. | Włącz RAM boost albo podnieś RAM kontenera. |

## Veeam i e-mail

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| Skrypt Veeama zatrzymał się na `[FAIL]` | Nie udał się jeden z kroków przygotowania (uprawnienia, moduł Veeama, instalacja OpenSSH, zapora, wpis klucza). | Linia mówi, który krok i dlaczego; popraw to i uruchom skrypt ponownie. |
| Veeam REST: „License restrictions apply” | Veeam Community Edition nie pozwala na REST API. | Użyj połączenia PowerShell przez SSH. |
| Nie przychodzą e-maile | Złe ustawienia SMTP albo wyniki zadań ustawione na „nic”. | Ustawienia → Powiadomienia → **Wyślij test** pokazuje odpowiedź SMTP; sprawdź serwer, port, szyfrowanie, login i opcję wyników zadań. Nieudane wysyłki są w [dzienniku technicznym](PL-Dziennik-techniczny.md). Zob. też [Powiadomienia](PL-Powiadomienia.md). |

## Zgłaszanie błędu

Ustawienia → Dziennik → **Zgłoś błąd**: „Kopiuj zamaskowany fragment” maskuje adresy, nazwy, konta i domeny, a „Zgłoś błąd na GitHubie” otwiera publiczne zgłoszenie. Panel sam niczego nie wysyła — **przejrzyj tekst przed wysłaniem**.

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Dziennik techniczny](PL-Dziennik-techniczny.md) · [Zdarzenia i Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md)

---
[Spis treści](PL-Start.md)
