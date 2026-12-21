# Przebieg aktualizacji

Każda aktualizacja maszyny przechodzi te same kroki. Migawka zrobiona na początku jest drogą powrotu, gdy coś pójdzie źle. Każdy krok widać na stronie maszyny (**Przegląd → Ostatni przebieg**).

## Kroki

1. **Migawka.** Panel robi migawkę o nazwie `preupd_<data>_<godzina>`. To punkt powrotu dla całego przebiegu.
2. **Kontrole wstępne.** VM musi mieć zainstalowany i działający **QEMU Guest Agent**; maszyna musi mieć dość wolnego miejsca na dysku. Gdy kontrola się nie uda, przebieg się zatrzymuje i nic w maszynie nie jest zmieniane.
3. **Aktualizacja.** Najpierw poprawki systemu, potem przepis aplikacji (jeśli ustawiony w [polityce](PL-Maszyny.md#polityka-i-harmonogram)).
4. **Restart.** Tylko gdy aktualizacja go wymaga albo zawsze, jeśli tak mówi polityka. Panel czeka, aż maszyna wróci.
5. **Sprawdzenie.** Test działania z polityki musi przejść. Źle ustawiony test jest wykrywany, zanim cokolwiek się zmieni.

## Gdy krok się nie uda

- Przy włączonym **„Wycofaj przy błędzie”** (Ustawienia) maszyna wraca do migawki i jest uruchamiana, jeśli działała.
- **Kontroler domeny** albo maszyna, o której nie da się tego wykluczyć, **nigdy nie jest cofany automatycznie**. Sprawdź go sam i w razie potrzeby cofnij ręcznie.
- Maszyna włączona tylko na czas aktualizacji jest zawsze wyłączana z powrotem.
- Maszyna ma stan **Problem**, dopóki kolejny przebieg się nie uda albo nie [potwierdzisz błędu](PL-Maszyny.md#potwierdzanie-błędu).
- Błąd w niższym [pierścieniu](PL-Maszyny.md#pierścienie-aktualizacji) wstrzymuje wyższe pierścienie do czasu potwierdzenia.

Goście Hyper-V mają własny, dłuższy przebieg: [Hosty Hyper-V](PL-Hosty-Hyper-V.md#aktualizacja-gościa-windows).

## Migawki panelu

| Nazwa zaczyna się od | Kto tworzy | Ile zostaje |
|---|---|---|
| `preupd_` | aktualizacja | wg polityki maszyny: zachowaj N najnowszych i/lub usuwaj starsze niż |
| `auto_` | migawki według harmonogramu | tak samo |

- **Usuń migawki** kasuje tylko migawki panelu. Migawki zrobione ręcznie nigdy nie są ruszane.
- Host przyjmuje tylko prefiksy migawek dozwolone w jego ustawieniach i pilnuje własnych limitów ([Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md#ustawienia-hosta)).
- Gdy Proxmox odpowiada **„snapshot feature is not available”**, zob. [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md#aktualizacje).

**Zobacz też:** [Maszyny](PL-Maszyny.md) · [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md) · [Hosty Hyper-V](PL-Hosty-Hyper-V.md)

---
[Spis treści](PL-Start.md)
