# Rozwiązywanie problemów

- **Hyper-V: „The image's hash and certificate are not allowed”** — Secure Boot jest włączony z szablonem Microsoftu. Wyłącz Secure Boot dla tej maszyny (Ustawienia → Zabezpieczenia albo `Set-VMFirmware -VMName <nazwa> -EnableSecureBoot Off`), moduł TPM zostaw włączony. Gdy instalator powie, że maszyna nie ma TPM 2.0 — włącz tam TPM i uruchom go ponownie.
- **Host odrzucił zadanie („Odrzucone przez host”)** — prefiks migawek nie jest dozwolony na hoście albo host dodano przed 0.4.4 i ma jeszcze stare ograniczenie maszyn: Infrastruktura → „Zezwól na wszystkie maszyny…” ([Biała lista hosta (usunięta)](PL-Biala-lista-hosta.md)).
- **Termin pominięty** — panel albo host był niedostępny, trwała kopia albo inna praca, a minął spóźniony termin. Maszyna czeka na następny termin.
- **„aktualizacja odłożona do końca kopii”** — tuż przed startem na tej maszynie pracowała sesja Veeama; aktualizacja czeka na koniec kopii ([Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md)).
- **Migawka nieudana: „snapshot feature is not available”** — Proxmox nie robi migawki tej maszyny: ma ona punkt montowania katalogu hosta (bind mount, np. `mp0: /ścieżka,mp=/…`) albo dysk na magazynie bez migawek (np. katalog albo NFS z plikami raw). Sprawdź na hoście: `pct config <ID>`. Rozwiązanie: w polityce maszyny wyłącz **„Migawka przed aktualizacją”** (zabezpieczeniem zostaje kopia zapasowa) albo przenieś dane na wolumin magazynu z migawkami (ZFS, LVM-thin, Ceph).
- **Dodanie hosta: nie da się pobrać klucza hosta** — panel łączy się z portem 22 hosta ze swojego adresu; routing i zapory po drodze (np. VPN) muszą przepuszczać ruch panel → host:22.
- **Dodanie hosta: hasło roota nie działa** — SSH hosta wymaga kodu TOTP albo nie przyjmuje hasła. Użyj **„Pobierz i wklej skrypt na hoście”**. Powtarzane nieudane logowania mogą sprawić, że CrowdSec, fail2ban albo podobne narzędzie zablokuje adres panelu — zdejmij tam blokadę.
- **„host odrzucił klucz panelu”** — wpis klucza zniknął (np. dołączenie do klastra) albo zmienił się adres panelu: Infrastruktura → „Wpuść ponownie…”.
- **Brak QEMU Guest Agenta** — zainstaluj i uruchom agenta w VM i włącz „agent: 1”.
- **rc=137** — zabrakło pamięci; włącz tymczasowo więcej RAM albo podnieś RAM kontenera.
- **Nie przychodzą e-maile** — Powiadomienia → **Wyślij test** pokazuje odpowiedź serwera SMTP; sprawdź serwer, port, szyfrowanie, login i czy wyniki zadań nie są ustawione na „nie wysyłaj”. Nieudane wysyłki są w [dzienniku technicznym](PL-Dziennik-techniczny.md).
- **Veeam REST: „License restrictions apply”** — Community Edition blokuje REST API; czytaj serwer przez **PowerShell przez SSH**.
- **Urządzenie nie restartuje się do nowej wersji** — Ustawienia → Wersja mówi, na co czeka restart (trwająca partia zadań, termin w ciągu 30 minut, „Wstrzymaj wszystko”).
- **Logowanie zablokowane: inny certyfikat** — jeśli certyfikat Proxmoksa zmieniono celowo: `adminupdater pve-cert pin`.

---
← [Wiersz poleceń](PL-Wiersz-polecen.md) · [Spis treści](PL-Start.md)
