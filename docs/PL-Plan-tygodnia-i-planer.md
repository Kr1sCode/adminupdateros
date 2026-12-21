# Plan tygodnia i planer

Strona **Harmonogram** pokazuje cały tydzień: okno serwisowe, kopie zapasowe, prace hosta i termin aktualizacji każdej maszyny. Planer układa aktualizacje maszyn tak, żeby nie wchodziły na kopie ani prace hosta.

## Jak czytać wykres

- Widok **Noce** (domyślny): jeden wiersz to jedna noc, od wieczora do południa. Kopia przechodząca przez północ jest jednym paskiem. **Doba** pokazuje 00:00–24:00.
- Każdy wiersz ma trzy tory:
  - **Kopie:** zadania kopii Proxmoksa (długość według ich wcześniejszych przebiegów) i okna [Veeama](PL-Kopie-zapasowe-Veeam.md) na zielono;
  - **Host:** aktualizacje hosta, restarty hosta i inne prace hosta;
  - **Maszyny:** jeden blok na maszynę, tak długi, jak spodziewana aktualizacja. Kliknięcie bloku otwiera harmonogram maszyny.
- **Kolizje** (aktualizacja maszyny nachodzi na kopię albo restart hosta) mają czerwoną obwódkę i są wypisane nad wykresem. Okno Veeama koliduje tylko z maszynami z tego zadania, chyba że zadanie ma blokować całą lokalizację.
- Pod wykresem: kolejność aktualizacji w każdej nocy, liczba maszyn i łączny czas.

## Okno serwisowe i planer

1. Ustaw okno: od–do i w które noce (domyślnie 01:30–05:00). Aktualizacje ruszają tylko w nim.
2. Wybierz, jak maszyny mają iść po sobie:
   - **Kaskada** (domyślnie): jedna po drugiej;
   - **Stały odstęp**: każda maszyna ma własną godzinę startu, co N minut.
3. Kliknij **„Zaproponuj harmonogram”**, obejrzyj podgląd, potem **„Zastosuj”**.

Planer pilnuje, żeby cała spodziewana aktualizacja maszyny ominęła okna kopii i zaznaczone prace hosta. Maszyny, które się nie zmieszczą, są wypisane; poszerz okno albo dodaj noce.

Kreator Pierwsze kroki robi to za Ciebie zaraz po wyborze maszyn.

## Spóźnione i pominięte terminy

- Jeśli termin nie ruszył na czas (panel wyłączony, kopia jeszcze trwa), może wystartować później, do limitu **spóźnionego terminu** (Ustawienia, domyślnie 180 min) albo do końca okna. Później jest zapisany jako **pominięty**, a maszyna czeka na swój następny termin.
- Tuż przed aktualizacją panel sprawdza Veeama: jeśli sesja Veeama pracuje na tej maszynie, aktualizacja czeka na koniec kopii.
- [Pierścienie aktualizacji](PL-Maszyny.md#pierścienie-aktualizacji) mogą wstrzymać zaplanowaną aktualizację w wyższym pierścieniu.

## Aktualizacja i restart hostów

Aktualizacja hosta (bezpieczna albo pełna) i restart hosta mają własny harmonogram w **Infrastruktura → Hosty Proxmox**. Host musi na to **zezwolić** w swoich ustawieniach (domyślnie wyłączone).

- Host restartuje się tylko wtedy, gdy musi (np. po nowym jądrze).
- Nie restartuje się, gdy trwają zadania Proxmoksa, kopie, replikacja, scrub albo aktualizacja pakietów; restart przesuwa się na koniec okna.
- Restart jest zawsze ostatnią pracą danej nocy.

### Restart kroczący klastra

W klastrze węzły restartują się **jeden po drugim, nigdy razem**. Karta **Restart kroczący klastra** pokazuje plan:

| Ustawienie | Domyślnie | Co oznacza |
|---|---|---|
| Kolejno, węzeł po węźle | wł. | Kolejny węzeł rusza dopiero, gdy poprzedni wrócił i działa stabilnie. |
| Czas na węzeł | 40 min | Restart plus czas na ustabilizowanie. Okno rośnie, aby zmieściły się wszystkie węzły. |
| Nie później niż | — | Węzły, które nie zmieszczą się przed tą godziną, czekają do następnego terminu (karta mówi, ile się zmieści). |
| Zatrzymaj, gdy węzeł nie wróci w | 20 min | Reszta rundy staje i dostajesz alarm e-mail. |
| Kolejność | najpierw najmniej maszyn | Zmiana strzałkami ↑ ↓. Węzeł, na którym działa panel, jest zawsze ostatni. Węzeł z własnym dniem restartu nie bierze udziału w rundzie. |

Warto wiedzieć:

- Węzeł jest restartowany tylko wtedy, gdy klaster **zachowa kworum bez niego**, a pozostałe węzły są online. **Klaster dwuwęzłowy bez QDevice nigdy nie jest restartowany** automatycznie.
- Maszyny na restartowanym węźle wyłączają się razem z nim i wstają po jego starcie. Maszyny HA zachowują się według Twojej polityki wyłączania HA w Proxmoksie.

**Zobacz też:** [Maszyny](PL-Maszyny.md) · [Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md) · [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md)

---
[Spis treści](PL-Start.md)
