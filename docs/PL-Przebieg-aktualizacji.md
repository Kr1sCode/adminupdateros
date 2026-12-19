# Przebieg aktualizacji

Każda aktualizacja maszyny przechodzi te same kroki, a jedyną drogą powrotu jest migawka; ta strona opisuje też migawki panelu.

## Kroki

1. **Migawka** `preupd_RRRRMMDD_GGMMSS` — jeden punkt powrotu dla całego przebiegu.
2. (VM) **QEMU Guest Agent** musi odpowiadać; jeśli nie — przebieg kończy się błędem bez zmian w maszynie.
3. Rozpoznanie systemu i kontrola **wolnego miejsca** (poniżej progu aktualizacja jest wstrzymana).
4. **Poprawki systemu**, potem **przepis aplikacji**.
5. **Restart** (gdy wymagany albo „zawsze”) i oczekiwanie na powrót maszyny.
6. **Test działania.** Niepoprawnie ustawiony test zatrzymuje przebieg przed jakąkolwiek zmianą.

## Gdy krok się nie uda

- Przy włączonym „Wycofaj przy błędzie” maszyna wraca do migawki (i jest uruchamiana, jeśli działała).
- **Kontroler domeny** (albo maszyna, o której nie da się tego stwierdzić) nigdy nie jest cofany automatycznie.
- Maszyna włączona tylko na czas aktualizacji jest zawsze wyłączana z powrotem.
- W niższym [pierścieniu](PL-Maszyny.md#pierścienie-aktualizacji) błąd wstrzymuje wyższe pierścienie do czasu potwierdzenia.

Goście Hyper-V mają własny, dłuższy przebieg: [Hosty Hyper-V](PL-Hosty-Hyper-V.md#aktualizacja-gościa-windows).

## Migawki

| Prefiks | Kto tworzy | Retencja |
|---|---|---|
| `preupd_` | aktualizacja | wg polityki maszyny: zachowaj N najnowszych i/lub usuwaj starsze niż |
| `auto_` | harmonogram migawek | tak samo |

- **Usuń migawki** kasuje tylko migawki panelu (dokładny wzorzec `prefiks_RRRRMMDD_GGMMSS`); ręczne migawki nie są ruszane.
- Host przyjmuje tylko prefiksy dozwolone w swoich ustawieniach (domyślnie `preupd,auto`) i pilnuje własnych limitów ([Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md#ustawienia-hosta)).
- Gdy Proxmox odpowiada „snapshot feature is not available”, zob. [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md).

**Zobacz też:** [Maszyny](PL-Maszyny.md) · [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md) · [Hosty Hyper-V](PL-Hosty-Hyper-V.md)

---
[Spis treści](PL-Start.md)
