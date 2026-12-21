# Aktualizacja panelu

Urządzenie aktualizuje się samo. Nie ma przycisku instalacji; tylko to śledzisz i reagujesz, gdy coś się nie uda.

## Co się dzieje

1. Panel regularnie sprawdza, czy jest nowsza wersja. Czekającą wersję widać w kolumnie Oczekujące maszyny z panelem (plakietka **appliance**).
2. Nowa wersja instaluje się w tle; panel działa dalej.
3. Panel **restartuje się w spokojnej chwili**, gdy żadne aktualizacje nie trwają ani nie są zaplanowane na najbliższy czas. Panel jest niedostępny przez ok. 1–2 minuty.
4. Po restarcie nowa wersja jest sprawdzana. Jeśli nie działa, urządzenie **samo wraca do poprzedniej wersji** i pomija nieudaną aż do nowszego wydania.
5. Każdy krok jest w [Zdarzeniach](PL-Zdarzenia-i-wymaga-uwagi.md) i w historii maszyny z panelem. Przy włączonych powiadomieniach dostajesz e-mail, że panel sam się zaktualizował.

Dane i ustawienia zostają. Zanik zasilania w trakcie aktualizacji nie uszkadza działającej wersji. Instalowane są tylko podpisane aktualizacje od autora.

## Gdzie to widać i jak sterować

- **Ustawienia → Wersja:** wersja zainstalowana i najnowsza, bieżący stan (instalacja, czeka na restart i dlaczego, restart, ostatnia próba nieudana) oraz **„Sprawdź teraz”**.
- **Wstrzymaj wszystko** (Ustawienia) wstrzymuje też samoaktualizację. Nie zostawiaj tego włączonego.
- Konsola → **3 System update**: ręczne sprawdzenie, instalacja, restart albo uruchomienie poprzedniej wersji.

**Wymagania:** działający DNS i wychodzący HTTPS do `github.com`, `objects.githubusercontent.com` i `release-assets.githubusercontent.com`.

## Po aktualizacji

Jeśli aktualizacja przyniosła nową wersję bramki, zatwierdź ją na hostach: Infrastruktura → **Zatwierdź wersję** (najpierw przeczytaj wypisane zmiany). Zob. [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md).

## Gdy aktualizacja się nie uda

| Co widzisz | Co zrobić |
|---|---|
| Ustawienia → Wersja: **ostatnia próba nieudana** | Sprawdź sieć: konsola → 5 Diagnostics → test sieci. Popraw DNS albo zaporę (zob. Wymagania), potem kliknij **Sprawdź teraz**. |
| Długo nie pojawia się nowa wersja | Sprawdź, czy **Wstrzymaj wszystko** jest wyłączone i czy działa DNS (adres statyczny: konsola → 2 → DNS servers). |
| Aktualizacja zainstalowana, ale bez restartu | Panel czeka na spokojną chwilę; stan mówi, na co czeka. Restart od razu: konsola → 3 System update. |
| **Wymaga uwagi**: aktualizacja została wycofana | Panel działa na poprzedniej wersji normalnie. Nic nie trzeba robić; nowsze wydanie zainstaluje się, gdy będzie dostępne. Jeśli to się powtarza, napisz do [wsparcia](PL-Wsparcie.md) z wynikiem z konsoli → 5 Diagnostics. |
| Panel niedostępny po aktualizacji | Odczekaj kilka minut. Potem otwórz konsolę maszyny: jeśli kondycja pokazuje **problem**, użyj 3 System update → uruchomienie poprzedniej wersji i napisz do [wsparcia](PL-Wsparcie.md). |

## Maszyna panelu i jej repliki

- Maszyna z panelem (plakietka **appliance**) nie jest aktualizowana, sprawdzana ani wycofywana jak inne maszyny; jej harmonogram nie ma znaczenia.
- Panel w kontenerze ma plakietkę **ten panel**. Jego wyłączona kopia, np. replika DR, jest pokazywana jako **replika panelu** i nigdy nie jest planowana ani aktualizowana.
- Przełączenie DR: wyłącz oryginał, potem uruchom replikę; role zamienią się same. Nigdy nie uruchamiaj obu naraz. Jeśli przywracasz maszynę panelu jako inną usługę, nadaj jej nowy adres MAC.

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Ustawienia](PL-Ustawienia.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)

---
[Spis treści](PL-Start.md)
