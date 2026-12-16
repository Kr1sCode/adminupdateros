# Plan tygodnia i planer

Harmonogram pokazuje cały tydzień: okno serwisowe, kopie zapasowe (czasy nauczone z historii zadań vzdump/PBS), aktualizację i restart hosta, inne prace na hoście oraz terminy maszyn.

- **Widok „Noce”** (domyślny): jeden wiersz to jedna noc, od wieczora do południa następnego dnia, przybliżona do godzin, w których coś się dzieje — kopia przechodząca przez północ jest jednym paskiem. **„Doba”** pokazuje 00:00–24:00.
- Każdy wiersz ma osobne tory: **kopie**, **host**, **maszyny**. Maszyna to blok tak długi, jak jej spodziewana aktualizacja (ostatni przebieg albo szacunek z oczekujących pakietów), z numerem i nazwą; kliknięcie otwiera jej harmonogram.
- **Kolizje** (maszyna nachodzi na kopię albo restart hosta) mają czerwoną obwódkę i są wypisane nad wykresem.
- Pod wykresem: **kolejność każdej nocy** z liczbą maszyn i łącznym czasem.

### Okno serwisowe i planer

Okno (od–do, noce) wyznacza, kiedy wolno aktualizować. **„Zaproponuj harmonogram”** rozkłada maszyny po nocach okna, omijając kopie i zaznaczone prace hosta, z odstępem albo kaskadą (jedna po drugiej). Podgląd, potem „Zastosuj”. Termin, który nie ruszył na czas (panel wyłączony, trwająca kopia), może wystartować do *spóźnionego terminu* (domyślnie 180 min) albo do końca okna — później jest oznaczony jako pominięty.

---
← [Biała lista hosta](PL-Biala-lista-hosta.md) · [Spis treści](PL-Start.md) · [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md) →
