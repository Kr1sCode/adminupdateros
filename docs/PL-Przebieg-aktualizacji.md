# Przebieg aktualizacji

1. **Migawka** `preupd_RRRRMMDD_GGMMSS` — jeden punkt powrotu dla całego przebiegu.
2. (VM) **QEMU Guest Agent** musi odpowiadać; jeśli nie — przebieg kończy się błędem bez zmian w maszynie.
3. Rozpoznanie systemu, kontrola **wolnego miejsca** (poniżej progu aktualizacja jest wstrzymana).
4. **Poprawki systemu**, potem **przepis aplikacji**.
5. **Restart** (jeśli wymagany albo „zawsze”) i oczekiwanie na powrót maszyny.
6. **Test działania.** Niepoprawnie ustawiony test zatrzymuje przebieg przed jakąkolwiek zmianą.

Gdy krok się nie uda, a włączone jest „Wycofaj przy błędzie”, maszyna wraca do migawki (i jest uruchamiana, jeśli działała). **Kontroler domeny** (albo maszyna, o której nie da się tego stwierdzić) nigdy nie jest cofany automatycznie. Maszyna włączona tylko na czas aktualizacji jest zawsze wyłączana z powrotem.

---
← [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md) · [Spis treści](PL-Start.md) · [Migawki](PL-Migawki.md) →
