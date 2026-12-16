# Rozwiązywanie problemów

- **Host odrzucił zadanie** — maszyny nie ma na białej liście hosta albo prefiks migawek nie jest dozwolony. Zobacz *Biała lista hosta*.
- **Termin pominięty** — panel albo host był niedostępny, trwała kopia albo inna praca, a minął spóźniony termin. Maszyna czeka na następny termin.
- **„host odrzucił klucz panelu”** — wpis klucza zniknął (np. dołączenie do klastra) albo zmienił się adres panelu: Infrastruktura → „Wpuść ponownie…”.
- **Brak QEMU Guest Agenta** — zainstaluj i uruchom agenta w VM i włącz „agent: 1”.
- **rc=137** — zabrakło pamięci; włącz tymczasowo więcej RAM albo podnieś RAM kontenera.
- **Logowanie zablokowane: inny certyfikat** — jeśli certyfikat Proxmoksa zmieniono celowo: `adminupdater pve-cert pin`.

---
← [Wiersz poleceń](PL-Wiersz-polecen.md) · [Spis treści](PL-Start.md)
