# Plan tygodnia i planer

Strona **Harmonogram** pokazuje cały tydzień — okno serwisowe, kopie zapasowe, prace hosta i termin każdej maszyny — a planer układa aktualizacje maszyn poza nimi.

## Wykres

- Widok **Noce** (domyślny): jeden wiersz to jedna noc, od wieczora do południa, przybliżona do godzin, w których coś się dzieje; kopia przechodząca przez północ jest jednym paskiem. **Doba** pokazuje 00:00–24:00.
- Każdy wiersz ma tory: **kopie** (czasy vzdump/PBS nauczone z historii, okna [Veeama](PL-Kopie-zapasowe-Veeam.md) na zielono), **host** (aktualizacja i restart hosta, inne prace hosta) i **maszyny** (blok tak długi, jak spodziewana aktualizacja; kliknięcie otwiera harmonogram maszyny).
- **Kolizje** (maszyna nachodzi na kopię albo restart hosta) mają czerwoną obwódkę i są wypisane nad wykresem. Okno Veeama koliduje tylko z maszynami swojego zadania, chyba że zadanie blokuje wszystko.
- Pod wykresem: kolejność każdej nocy z liczbą maszyn i łącznym czasem.

## Okno serwisowe i planer

- Okno (od–do, noce; domyślnie 01:30–05:00) wyznacza, kiedy wolno aktualizować.
- **„Zaproponuj harmonogram”** rozkłada maszyny po nocach okna; podgląd, potem **„Zastosuj”**.
- **Kaskada** (domyślnie): maszyny idą jedna po drugiej. **Stały odstęp**: każda maszyna ma własną godzinę, co N minut.
- **Cały spodziewany przebieg** maszyny musi ominąć każde okno kopii i zaznaczone prace hosta; to, co się nie zmieści, panel wypisuje — poszerz okno.
- Kreator Pierwsze kroki układa harmonogram zaraz po wyborze maszyn.

## Spóźnione i pominięte terminy

- Termin, który nie ruszył na czas (panel wyłączony, trwająca kopia), może wystartować do *spóźnionego terminu* (domyślnie 180 min) albo do końca okna; później jest oznaczony jako **pominięty**.
- Tuż przed startem panel sprawdza Veeama na żywo: maszyna, na której pracuje sesja Veeama, czeka na koniec kopii.
- [Pierścienie aktualizacji](PL-Maszyny.md#pierścienie-aktualizacji) mogą wstrzymać zaplanowaną aktualizację w wyższym pierścieniu.

## Aktualizacja i restart hostów

Aktualizacja hosta (bezpieczna albo pełna) i restart mają własny harmonogram; host musi na to **zezwolić** w swoich ustawieniach (domyślnie wyłączone). Host restartuje się tylko, gdy musi (np. nowe jądro), gdy nie trwają zadania Proxmoksa, kopie, `zfs send`, scrub ani apt; w klastrze tylko z kworum, gdy każdy węzeł działa co najmniej 30 min, **jeden węzeł naraz**, zawsze jako ostatnie zadanie partii. W przeciwnym razie restart czeka do końca okna.

**Zobacz też:** [Maszyny](PL-Maszyny.md) · [Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md) · [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md)

---
[Spis treści](PL-Start.md)
