# Czym jest adminupdater

**adminupdater** aktualizuje według harmonogramu całą flotę **Proxmox VE i Hyper-V** — kontenery LXC, maszyny QEMU i maszyny Hyper-V, z Linuksem i Windows — z jednego panelu, dla dowolnej liczby hostów i klastrów.

**Aktualizacje**
- Łatki systemu (apt, apk, pacman, dnf, Windows Update) i aktualizacje aplikacji (przepisy trzymane na hoście albo `update` z community-scripts).
- Przed każdą aktualizacją **migawka / punkt kontrolny Production**, po niej **test działania** (stan systemu, usługa albo adres HTTP; na Hyper-V także heartbeat i port TCP), a przy błędzie opcjonalny **powrót** (na Hyper-V nigdy automatycznie dla kontrolera domeny).
- Tymczasowe **zwiększenie RAM** na czas aktualizacji, **ochrona miejsca na dysku**, codzienne **sprawdzanie oczekujących aktualizacji**.
- Aktualizacja i restart **samych hostów**, jeśli host na to pozwala.

**Planowanie**
- **Plan tygodnia** z oknami kopii zapasowych (vzdump/PBS z wyuczonym czasem trwania oraz zadania **Veeam Backup & Replication**), oknem serwisowym i pracami na hoście; **planer** proponuje terminy, które to wszystko omijają.
- **Migawki według harmonogramu** (jak autosnap) z retencją; **powiadomienia e-mail** wysyłane przez sam panel przez Twój serwer SMTP.
- Nowe maszyny są wykrywane same i trafiają **od razu do harmonogramu** (albo są tylko monitorowane, jeśli tak wybierzesz).

**Bezpieczeństwo**
- **Na hostach nic nie jest instalowane**: panel łączy się po SSH przez jeden ograniczony wpis klucza; host uruchamia tylko zatwierdzoną przez siebie wersję bramki (SHA-256) przyjmuje tylko nazwane czynności i trzyma własne zgody i limity — panel może poprosić, nigdy wymusić.
- **Obowiązkowe MFA**: konta panelu zawsze mają TOTP (pierwsze ustawienie wymaga jednorazowego kodu aktywacyjnego), konta Proxmoksa używają TFA Proxmoksa albo TOTP panelu; role (administrator, operator, tylko odczyt), wylogowanie po bezczynności.
- **Dziennik audytu** tylko do dopisywania, z łańcuchem SHA-256, przekazywany do syslogu/SIEM; rozdział o środkach i analizie ryzyka **NIS2**.
- **Podpisane wydania** (Ed25519) i pomocnik z prawami roota, który instaluje tylko sprawdzone aktualizacje; sam panel działa bez uprawnień.

**Gdzie działa**
- **[AdminUpdaterOS](PL-AdminUpdaterOS.md)** — zamknięta maszyna wirtualna dla Proxmoksa i Hyper-V, która sama się aktualizuje.

---
[Spis treści](PL-Start.md) · [Jak to działa](PL-Jak-to-dziala.md) →
