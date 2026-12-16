# Infrastruktura: hosty i lokalizacje

- **Lokalizacja** to samodzielny host albo klaster; ma własne polityki, historię, okna kopii i okno serwisowe. Przełącznik na górze pokazuje jedną lokalizację albo wszystkie.
- **Zatwierdź wersję** — nowa wersja panelu może przynieść nową bramkę; hosty używają zatwierdzonej, dopóki nie zatwierdzisz nowej.
- **Ustawienia… → Zaawansowane** — ustawienia zapisane na hoście: odbiorcy e-maili, włączanie wyłączonych maszyn na czas aktualizacji, dozwolone prefiksy i limity migawek (Hyper-V: RAM dla aktualizacji, rezerwa hosta, czas na restart gościa, punkt kontrolny Standard). Puste pole zostawia wartość hosta; zapis wymaga zgody hosta, jak reszta jego ustawień.
- **Nowe maszyny** (kolumna) — co panel robi z maszyną, która pojawi się na tym hoście: od razu do harmonogramu, tylko monitoruj albo jak w Ustawieniach. Zmiana działa od razu, bez potwierdzania na hoście.
- **Wpuść ponownie** — gdy host zgubił wpis klucza (np. po dołączeniu do klastra).
- **Usuń** zdejmuje klucz panelu z hosta (w klastrze dopiero z ostatnim węzłem).
- **Ogranicz do adresu panelu** (`from=`) i **adres panelu widziany z hostów**.
- Zmieniony klucz hosta blokuje połączenie, dopóki go nie zaakceptujesz.

---
← [Panel i jego repliki](PL-Panel-i-jego-repliki.md) · [Spis treści](PL-Start.md) · [Konta, role i logowanie](PL-Konta-role-i-logowanie.md) →
