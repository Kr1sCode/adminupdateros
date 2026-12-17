# Ustawienia

- **Globalne**: wstrzymaj wszystko, wycofaj przy błędzie, nowe maszyny (monitoruj / do harmonogramu — dla hostów z wyborem „jak w ustawieniach”), spóźniony termin, prefiks i retencja migawek, świeżość kopii, RAM boost.
- **Połączenie z panelem**: panel pokazuje, czy widzisz go przez HTTPS z reverse proxy, przez własny HTTPS czy zwykłe HTTP. Proxy (np. Nginx Proxy Manager) oznacz jako **zaufane** — panel zobaczy prawdziwe adresy klientów i HTTPS (bezpieczne cookie). Bez proxy: **„Włącz HTTPS (self-signed)”** — panel tworzy certyfikat i pokazuje jego odcisk (LXC: port 443).
- **Język / Language**: polski albo angielski — cały interfejs, komunikaty serwera i hostów oraz ta dokumentacja. Przycisk PL/EN w menu robi to samo.
- **Konta** (podmenu pod Ustawieniami): konta panelu i Proxmoksa, role, sesje, zasady logowania (wylogowanie po bezczynności, TOTP dla administratorów i operatorów) — zob. „Konta, role i logowanie”.
- **Wersja** i aktualizacja panelu, dziennik techniczny.
- **Kopia ustawień** (tylko administrator): **„Eksportuj do pliku”** zapisuje zaszyfrowany plik `.aubackup` z ustawieniami i harmonogramami wszystkich ośrodków, hostami Proxmox i Hyper-V, kontami (z TOTP), kluczem SSH panelu (hosty dalej mu ufają, nie trzeba ich dodawać od nowa) i zatwierdzonymi wersjami bramki. Bez historii, łańcucha audytu i certyfikatu HTTPS. Plik szyfruje AES-256-GCM kluczem z Twojego hasła (scrypt, co najmniej 12 znaków) — bez hasła nikt go nie otworzy, więc trzymaj je w sejfie haseł, osobno od pliku. **„Przywróć z pliku…”** najpierw pokazuje, co jest w pliku, a po potwierdzeniu (z Twoim hasłem) zastępuje obecne ustawienia, wylogowuje wszystkich i restartuje panel; zastąpione pliki zostają w kopii `/var/lib/adminupdater/restore-…`. Na **nowym panelu** (np. świeżo zainstalowanym z .iso) przywrócisz plik już na stronie pierwszego uruchomienia: „Przenosisz panel? Przywróć z kopii ustawień”, z kodem konfiguracji z konsoli. Eksport i przywrócenie trafiają do audytu.
- **Licencja**: wersja, klient, ważność, wykorzystanie (hosty i maszyny wobec limitu) i **kod instalacji** („Kopiuj”); „Wgraj licencję…” / „Usuń licencję” (administrator). Bez licencji: 1 host, 5 maszyn — zob. [Licencja i wersje](PL-Licencja.md).

---
← [Powiadomienia](PL-Powiadomienia.md) · [Spis treści](PL-Start.md) · [Aktualizacja panelu](PL-Aktualizacja-panelu.md) →
