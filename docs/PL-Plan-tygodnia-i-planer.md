# Plan tygodnia i planer

Harmonogram pokazuje cały tydzień: okno serwisowe, kopie zapasowe (czasy nauczone z historii zadań vzdump/PBS oraz okna [Veeama](PL-Kopie-zapasowe-Veeam.md) na zielono), aktualizację i restart hosta, inne prace na hoście oraz terminy maszyn.

- **Widok „Noce”** (domyślny): jeden wiersz to jedna noc, od wieczora do południa następnego dnia, przybliżona do godzin, w których coś się dzieje — kopia przechodząca przez północ jest jednym paskiem. **„Doba”** pokazuje 00:00–24:00.
- Każdy wiersz ma osobne tory: **kopie**, **host**, **maszyny**. Maszyna to blok tak długi, jak jej spodziewana aktualizacja (ostatni przebieg albo szacunek z oczekujących pakietów), z numerem i nazwą; kliknięcie otwiera jej harmonogram.
- **Kolizje** (maszyna nachodzi na kopię albo restart hosta) mają czerwoną obwódkę i są wypisane nad wykresem. Okno Veeama koliduje tylko z maszynami swojego zadania (chyba że zadanie blokuje wszystko — patrz [Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md)).
- Pod wykresem: **kolejność każdej nocy** z liczbą maszyn i łącznym czasem.

### Okno serwisowe i planer

Okno (od–do, noce; domyślnie 01:30–05:00) wyznacza, kiedy wolno aktualizować. **„Zaproponuj harmonogram”** rozkłada maszyny po nocach okna. Podgląd, potem „Zastosuj”.

- **Kaskada** (domyślnie): jeden tor — maszyny idą jedna po drugiej, kolejna rusza zaraz po zakończeniu poprzedniej. **Stały odstęp**: każda maszyna ma własną godzinę, co N minut.
- **Cały spodziewany przebieg** maszyny (nie tylko jego start) musi ominąć każde okno kopii (vzdump/PBS i Veeam) oraz zaznaczone prace hosta; to, co się nie zmieści, panel wypisuje — wtedy poszerz okno.
- Maszyny znalezione w jednym skanowaniu nie dostają już wspólnego terminu.
- Kreator Pierwsze kroki sam układa harmonogram zaraz po wyborze maszyn.

Termin, który nie ruszył na czas (panel wyłączony, trwająca kopia), może wystartować do *spóźnionego terminu* (domyślnie 180 min) albo do końca okna — później jest oznaczony jako pominięty. Tuż przed startem panel sprawdza też Veeama na żywo: maszyna, na której pracuje sesja Veeama, czeka na koniec kopii.

---
← [Biała lista hosta (usunięta)](PL-Biala-lista-hosta.md) · [Spis treści](PL-Start.md) · [Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md) →
