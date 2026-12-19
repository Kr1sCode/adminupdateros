# Aktualizacja panelu

Urządzenie aktualizuje się samo całym podpisanym obrazem systemu — bez przycisku instalacji; ta strona mówi, kiedy to się dzieje i jak to śledzić.

## Jak przebiega samoaktualizacja

1. **Co godzinę** panel pyta GitHuba (tylko HTTPS) o nowszą wersję. Maszyna z panelem (plakietka **appliance**) pokazuje czekającą wersję w kolumnie Oczekujące.
2. Nowa wersja jest **od razu instalowana na drugą kopię A/B**; działający system i panel są nietknięte.
3. **Restart** czeka na **wolną chwilę**: żadna partia zadań nie trwa ani nie została właśnie przekazana, żadna maszyna ani host nie ma terminu w ciągu **30 minut naprzód** ani **15 minut wstecz**. Jeśli takiej chwili nie ma przez tydzień, restart następuje w najbliższym momencie bez trwającej partii. Panel znika na ok. 1–2 minuty.
4. Po restarcie nowa wersja musi przejść **test zdrowia**; jeśli nie przejdzie, urządzenie **wraca** do poprzedniej wersji i **pomija** nieudaną aż do nowszego wydania. Wycofana aktualizacja trafia do [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md). Nieudana instalacja jest ponawiana po 6 godzinach.
5. Każdy krok jest w Zdarzeniach i w historii maszyny z panelem; przy włączonych powiadomieniach e-mail informuje, że panel sam się zaktualizował.

## Sterowanie

- **Ustawienia → Wersja:** wersja zainstalowana i najnowsza, stan (instalacja, zainstalowana i na co czeka restart, restart, ostatnia próba nieudana), **„Sprawdź teraz”**.
- **Wstrzymaj wszystko** (Ustawienia) wstrzymuje też samoaktualizację — nie zostawiaj tego włączonego.
- Konsola → **3 System update**: ręczne sprawdzenie, instalacja, restart albo uruchomienie poprzedniej wersji.
- Aktualizacje potrzebują DNS i HTTPS do `github.com`, `objects.githubusercontent.com` i `release-assets.githubusercontent.com`.

## Czemu panel ufa

- Przyjmowane są tylko **podpisane** aktualizacje; każdy plik jest sprawdzany, a nowa wersja jest weryfikowana, zanim w ogóle się uruchomi.
- Zanik zasilania w trakcie aktualizacji nie rusza działającej wersji.
- Dane i ustawienia zostają na zaszyfrowanym dysku danych.

Jeśli aktualizacja panelu przyniosła nową wersję bramki, zatwierdź ją na hostach (Infrastruktura → **Zatwierdź wersję**).

## Maszyna panelu i jej repliki

- Na AdminUpdaterOS maszyna z panelem ma plakietkę **appliance**: bez aktualizacji pakietów, sprawdzeń i wycofań wewnątrz, bez ostrzeżenia o braku agenta; jej harmonogram nie ma znaczenia.
- Panel działający w kontenerze jest rozpoznawany po adresie MAC karty sieciowej (plakietka **ten panel**); wyłączona maszyna z tym samym MAC — np. replika DR — to **replika panelu** i nigdy nie jest planowana, sprawdzana ani aktualizowana.
- Przełączenie DR: wyłącz oryginał, uruchom replikę — role zamienią się same. Dwie działające kopie z tym samym MAC to sytuacja awaryjna. Maszyna przywrócona z tym samym MAC liczy się, gdy jest wyłączona, jako replika; nadaj jej nowy MAC, jeśli to inna usługa.

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Ustawienia](PL-Ustawienia.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)

---
[Spis treści](PL-Start.md)
