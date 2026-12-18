# Polityka i harmonogram maszyny

- **Aktualizacje według harmonogramu** — wyłączone = tylko monitoring.
- **Tryb**: kalendarz (dni + godziny) albo odstęp (co N godzin).
- **Poprawki systemu** i dla Windows zakres (wszystkie albo tylko bezpieczeństwo).
- **Aktualizacja aplikacji**: nazwa przepisu z hosta (`/etc/proxmox-adminupdater/recipes/<nazwa>.sh` lub `.ps1`) albo `auto` (community-scripts, tylko LXC).
- **Migawka przed aktualizacją**, **zachowaj migawek**, **usuwaj starsze niż**.
- **Test działania**: automatyczny, usługa systemd albo adres HTTP.
- **Restart po aktualizacji**: gdy wymagany albo zawsze.
- **Gdy maszyna jest wyłączona**: pomiń, włącz-zaktualizuj-wyłącz, albo włącz i zostaw.
- **Tymczasowo więcej RAM** (LXC) na czas kompilacji przy aktualizacji aplikacji.
- **Migawki według harmonogramu** — osobny zegar, prefiks `auto`, retencja, tryb próbny.

Zapis terminu w środku okna kopii zapasowej albo na zajętej godzinie wywoła ostrzeżenie (można zapisać mimo to).

---
← [Maszyny](PL-Maszyny.md) · [Spis treści](PL-Start.md) · [Biała lista hosta (usunięta)](PL-Biala-lista-hosta.md) →
