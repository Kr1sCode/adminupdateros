# Maszyny

Jedna tabela dla LXC i VM: stan, ostatni przebieg, oczekujące aktualizacje, harmonogram, następny termin, wiek kopii, liczba migawek. Przycisk **☰** na końcu wiersza nagłówka wybiera kolumny (np. „Klaster / host”, na początku ukrytą); przeciągnięcie krawędzi kolumny zmienia jej szerokość — oba ustawienia są zapamiętane w tej przeglądarce, osobno dla każdego użytkownika. Lista sięga do stopki strony.

- **Stany:** Problem (ostatni przebieg nieudany), Oczekują aktualizacje, Aktualna, Nieznany (jeszcze nie sprawdzana), Replika panelu.
- **Filtry:** wszystkie, problemy, oczekujące, aktualne, zarządzane (z włączonymi aktualizacjami), tylko monitorowane, nowe, bez kopii, wyłączone.
- **Akcje grupowe** po zaznaczeniu: sprawdź aktualizacje, migawka, aktualizuj teraz, włącz/wyłącz aktualizacje, ustaw politykę, **potwierdź błędy**, usuń migawki.
- W każdym wierszu: sprawdź, aktualizuj, migawka i **ikona kalendarza** — harmonogram maszyny. Kolumna „Harmonogram” jest klikalna.
- Kolumna **Oczekujące**: wynik codziennego sprawdzenia. Sprawdzenie bez odpowiedzi (pominięte przez host, nieudane) jest **ponawiane w ciągu godziny**, a nie następnego dnia; wyłączone maszyny są sprawdzane raz dziennie. Gdy stan jest nieznany, kolumna mówi dlaczego.
- Plakietki: **nowa**, **ten panel** (kontener, w którym działa panel), **appliance** (maszyna wirtualna [AdminUpdaterOS](PL-AdminUpdaterOS.md) z tym panelem — aktualizuje się sama, więc nie dostaje aktualizacji pakietów ani ostrzeżenia o braku agenta), **replika panelu**.

### Nowa maszyna

Maszyna utworzona w Proxmoksie albo na Hyper-V pojawia się na liście sama (inwentarz co kilka minut) z plakietką **nowa**. Co dalej, decyduje ustawienie „Nowe maszyny”:

- **od razu do harmonogramu** (domyślnie) — dostaje wolny termin i jest aktualizowana automatycznie;
- **tylko monitoruj** — codziennie sprawdzana, ale nie aktualizowana, dopóki nie klikniesz „Włącz aktualizacje”.

Ustawienia → **Nowe maszyny** ustala domyślny wybór; kolumna **Nowe maszyny** w Infrastrukturze może go zmienić **osobno dla każdego hosta** Proxmox i Hyper-V (np. host produkcyjny „tylko monitoruj”, host testowy „od razu do harmonogramu”; „jak w ustawieniach” stosuje wybór domyślny). Liczy się host, na którym maszyna się pojawiła; zdarzenie w historii mówi, czyje ustawienie zadziałało. Ponad limit licencji nowa maszyna zostaje „tylko monitorowana”.

### Potwierdzanie błędu („odhaczenie”)

Nieudany ostatni przebieg (błąd, wycofanie, odrzucenie przez host, pominięty termin…) jest **problemem**, dopóki kolejny przebieg się nie uda. Gdy błąd jest znany i akceptowany — np. maszyna celowo ma zostać bez aktualizacji — na stronie maszyny kliknij **„Potwierdź (odhacz)”** (albo zaznacz kilka maszyn → „Potwierdź błędy”):

- maszyna znika z zakładki Problemy, z pulpitu i z „Wymaga uwagi”; w kolumnie „Ostatni przebieg” zostaje wynik ze znaczkiem ✓ (kto i kiedy potwierdził, notatka);
- wynik zostaje w historii zdarzeń, a potwierdzenie trafia do dziennika (audyt);
- potwierdzenie dotyczy **tego jednego przebiegu** — jeśli następny też się nie uda, problem wraca;
- opcja **„Wyłącz też aktualizacje”** zdejmuje maszynę z harmonogramu (zostaje monitorowana). Przy „Odrzucone przez host” jest zaznaczona domyślnie;
- „Cofnij potwierdzenie” na stronie maszyny przywraca problem.

„Odrzucone przez host” oznacza dziś host dodany przed 0.4.4, który ma jeszcze stare ograniczenie maszyn: Infrastruktura → **„Zezwól na wszystkie maszyny…”** ([Biała lista hosta (usunięta)](PL-Biala-lista-hosta.md)).

### Strona maszyny

Zakładki: Przegląd (ostatni przebieg krok po kroku, szczegóły, oczekujące aktualizacje), Historia zdarzeń, **Polityka i harmonogram** (przycisk „Harmonogram” w nagłówku). Na maszynie AdminUpdaterOS z tym panelem strona wyjaśnia, że aktualizuje się ona sama, a historia pokazuje każdą taką aktualizację.

---
← [Pierwsze kroki](PL-Pierwsze-kroki.md) · [Spis treści](PL-Start.md) · [Polityka i harmonogram maszyny](PL-Polityka-i-harmonogram-maszyny.md) →
