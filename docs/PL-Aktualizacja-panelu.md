# Aktualizacja panelu

Na **[AdminUpdaterOS](PL-AdminUpdaterOS.md)** panel przychodzi razem z całym podpisanym obrazem systemu, a **urządzenie aktualizuje się samo** (od wersji 0.5.0) — nikt nie musi naciskać przycisku:

1. **Co godzinę** panel pyta GitHuba (tylko `https://`), czy jest nowsza wersja systemu. Maszyna z panelem w Maszynach (plakietka **appliance**) pokazuje czekającą wersję w kolumnie Oczekujące.
2. Nowa wersja jest **od razu instalowana na drugą kopię systemu (A/B)**. Działającego systemu to nie zmienia; panel pracuje dalej.
3. **Restart** do nowej wersji czeka na **wolną chwilę**: na żadnym hoście nie trwa ani nie została właśnie przekazana partia zadań, a żadna maszyna ani host nie ma terminu aktualizacji/restartu w ciągu **30 minut naprzód** ani **15 minut wstecz**. Jeśli takiej chwili nie ma przez tydzień, restart następuje w najbliższym momencie, gdy nie trwa żadna partia. Panel jest niedostępny ok. 1–2 minut.
4. Po restarcie nowa wersja musi przejść **test zdrowia**; jeśli nie przejdzie, urządzenie samo wraca do poprzedniej wersji, a **ta wersja jest odtąd pomijana** — kolejna próba czeka na nowsze wydanie. Nieudana instalacja jest ponawiana po 6 godzinach.
5. Każdy krok trafia do Zdarzeń i do historii maszyny z panelem; przy włączonych powiadomieniach e-mail informuje, że panel sam się zaktualizował.

**Wstrzymaj wszystko** (Ustawienia) wstrzymuje też samoaktualizację. **Ustawienia → Wersja** pokazuje wersję zainstalowaną i najnowszą, stan (instalacja, zainstalowana i na co czeka restart, restart, ostatnia próba nieudana) i przycisk **„Sprawdź teraz”**. **Przycisku instalacji już nie ma**; menu konsoli maszyny (3 — Aktualizacja systemu) nadal pozwala ręcznie sprawdzić, zainstalować, zrestartować albo wrócić do poprzedniej wersji.

### Czemu panel ufa

- Lista plików aktualizacji (`SHA256SUMS`) jest **podpisana OpenPGP**; każdy plik jest z nią porównywany, a zainstalowana wersja jest sprawdzana blok po bloku z jej podpisanym skrótem (dm-verity), zanim zostanie uruchomiona.
- Zanik zasilania w trakcie aktualizacji nie rusza działającej wersji.
- Dane i ustawienia zostają na zaszyfrowanej partycji danych.

Nowa wersja bramki wymaga potem zatwierdzenia na hostach (Infrastruktura → Zatwierdź wersję).

---
← [Dziennik techniczny](PL-Dziennik-techniczny.md) · [Spis treści](PL-Start.md) · [Bezpieczeństwo](PL-Bezpieczenstwo.md) →
