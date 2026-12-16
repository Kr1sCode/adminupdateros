# Maszyny

Jedna tabela dla LXC i VM: stan, ostatni przebieg, oczekujące aktualizacje, harmonogram, następny termin, wiek kopii, liczba migawek.

- **Stany:** Problem (ostatni przebieg nieudany), Oczekują aktualizacje, Aktualna, Nieznany (jeszcze nie sprawdzana), Replika panelu.
- **Filtry:** wszystkie, problemy, oczekujące, aktualne, zarządzane (z włączonymi aktualizacjami), tylko monitorowane, nowe, bez kopii, wyłączone.
- **Akcje grupowe** po zaznaczeniu: sprawdź aktualizacje, migawka, aktualizuj teraz, włącz/wyłącz aktualizacje, ustaw politykę, **potwierdź błędy**, usuń migawki.
- W każdym wierszu: sprawdź, aktualizuj, migawka i **ikona kalendarza** — harmonogram maszyny. Kolumna „Harmonogram” jest klikalna.

### Nowa maszyna

Maszyna utworzona w Proxmoksie albo na Hyper-V pojawia się na liście sama (inwentarz co kilka minut) z plakietką **nowa**. Co dalej, decyduje ustawienie „Nowe maszyny”:

- **tylko monitoruj** (domyślnie) — codziennie sprawdzana, ale nie aktualizowana, dopóki nie klikniesz „Włącz aktualizacje”;
- **od razu do harmonogramu** — dostaje wolny termin i jest aktualizowana automatycznie.

Wybór ustawiasz **osobno dla każdego hosta** Proxmox i Hyper-V: Infrastruktura → kolumna „Nowe maszyny” (np. host produkcyjny „tylko monitoruj”, host testowy „od razu do harmonogramu”). Host z wyborem „jak w ustawieniach” stosuje Ustawienia → „Nowe maszyny”. Liczy się host, na którym maszyna się pojawiła; zdarzenie w historii mówi, czyje ustawienie zadziałało. Niezależnie od tego **host musi ją dopuścić** na swojej białej liście.

### Potwierdzanie błędu („odhaczenie”)

Nieudany ostatni przebieg (błąd, wycofanie, odrzucenie przez host, pominięty termin…) jest **problemem**, dopóki kolejny przebieg się nie uda. Gdy błąd jest znany i akceptowany — np. maszyna celowo ma zostać bez aktualizacji — na stronie maszyny kliknij **„Potwierdź (odhacz)”** (albo zaznacz kilka maszyn → „Potwierdź błędy”):

- maszyna znika z zakładki Problemy, z pulpitu i z „Wymaga uwagi”; w kolumnie „Ostatni przebieg” zostaje wynik ze znaczkiem ✓ (kto i kiedy potwierdził, notatka);
- wynik zostaje w historii zdarzeń, a potwierdzenie trafia do dziennika (audyt);
- potwierdzenie dotyczy **tego jednego przebiegu** — jeśli następny też się nie uda, problem wraca;
- opcja **„Wyłącz też aktualizacje”** zdejmuje maszynę z harmonogramu (zostaje monitorowana). Przy „Odrzucone przez host” jest zaznaczona domyślnie — inaczej host odrzuci maszynę znowu przy następnym terminie;
- „Cofnij potwierdzenie” na stronie maszyny przywraca problem.

### Strona maszyny

Zakładki: Przegląd (ostatni przebieg krok po kroku, szczegóły, oczekujące aktualizacje), Historia zdarzeń, **Polityka i harmonogram** (przycisk „Harmonogram” w nagłówku). Gdy host nie dopuszcza maszyny, zakładka pokazuje ostrzeżenie z przyciskiem **„Dopisz do białej listy hosta…”**.

---
← [Pierwsze kroki](PL-Pierwsze-kroki.md) · [Spis treści](PL-Start.md) · [Polityka i harmonogram maszyny](PL-Polityka-i-harmonogram-maszyny.md) →
