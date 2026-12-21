# Ustawienia

Ustawienia zawierają opcje całego panelu; podstrony to **Konta**, **Powiadomienia** i **Dziennik**.

## Sekcje

| Sekcja | Co zawiera |
|---|---|
| **Ustawienia globalne** | Wstrzymaj wszystko (zadania maszyn i własną aktualizację urządzenia), wycofaj przy błędzie, **nowe maszyny** (od razu do harmonogramu albo tylko monitoruj), spóźniony termin, prefiks i retencja migawek, świeżość kopii, RAM boost, **„Odstęp między pierścieniami aktualizacji”** (domyślnie 24 h, 1–168 — zob. [pierścienie aktualizacji](PL-Maszyny.md#pierścienie-aktualizacji)). |
| **Połączenie z panelem** | Pokazuje, czy wchodzisz przez reverse proxy, własny HTTPS panelu czy zwykłe HTTP. Oznacz proxy jako **zaufane**, aby panel widział prawdziwe adresy klientów i HTTPS. Nowy certyfikat: konsola → 2 Network and certificate. |
| **Język / Language** | Polski albo angielski dla interfejsu i komunikatów; strona Dokumentacja prowadzi do tej dokumentacji w tym języku. Przycisk PL/EN w menu robi to samo. |
| **Wersja** | Wersja zainstalowana i najnowsza, stan automatycznej aktualizacji, **„Sprawdź teraz”** ([Aktualizacja panelu](PL-Aktualizacja-panelu.md)). |
| **Pierwsze kroki** | „Uruchom kreator ponownie” ([Pierwsze kroki](PL-Pierwsze-kroki.md)). |
| **Kopia ustawień** | Zob. niżej (administratorzy). |
| **Licencja** | Wersja, klient, ważność, wykorzystanie, **kod instalacji**; „Wgraj licencję…” / „Usuń licencję” ([Licencja](PL-Licencja.md)). |

Podstrony: [Konta](PL-Konta-role-i-logowanie.md) · [Powiadomienia](PL-Powiadomienia.md) · [Dziennik](PL-Dziennik-techniczny.md).

## Kopia ustawień

- **„Eksportuj do pliku”** zapisuje zaszyfrowany plik `.aubackup`: ustawienia i harmonogramy wszystkich grup hostów, hosty Proxmox i Hyper-V, konta (z TOTP), klucz SSH panelu (hosty dalej mu ufają) i zatwierdzone wersje bramki. Bez historii, dziennika audytu i certyfikatu HTTPS.
- Plik jest szyfrowany **Twoim hasłem** (co najmniej 12 znaków); bez niego pliku nie da się przywrócić — trzymaj hasło w sejfie haseł, osobno od pliku.
- **„Przywróć z pliku…”** pokazuje zawartość pliku; po potwierdzeniu Twoim hasłem zastępuje obecne ustawienia, wylogowuje wszystkich i restartuje panel. Zastąpione ustawienia zostają w kopii na urządzeniu.
- **Przenosiny panelu:** zainstaluj nowe urządzenie (z własnym pierwszym administratorem), zaloguj się i przywróć tam plik.
- Eksport i przywrócenie trafiają do audytu. Wiersz poleceń: `settings export|import` ([AdminUpdaterOS](PL-AdminUpdaterOS.md#ssh-awaryjne-i-wiersz-poleceń)).

**Zobacz też:** [Konta, role i logowanie](PL-Konta-role-i-logowanie.md) · [Powiadomienia](PL-Powiadomienia.md) · [Dziennik techniczny](PL-Dziennik-techniczny.md)

---
[Spis treści](PL-Start.md)
