# Aktualizacja panelu

Wydania sprawdzane są na GitHubie (tylko `https://`). Wydanie panelu jest zaufane wyłącznie wtedy, gdy:

- **podpisany manifest** (nazwa, wersja, SHA-256, rozmiar) ma ważny podpis Ed25519 klucza wydań wbudowanego w panel — wiąże numer wersji z paczką, więc starej podpisanej paczki nie da się podsunąć jako „nowej”;
- wersja jest **nowsza** od działającej (ochrona przed cofnięciem do podatnej wersji);
- paczka zgadza się ze skrótem i rozmiarem z manifestu i ma własny ważny podpis.

Na **[AdminUpdaterOS](PL-AdminUpdaterOS.md)** panel nigdy nie aktualizuje się sam (mówi o tym Ustawienia → Wersja): przychodzi razem z całym podpisanym obrazem systemu. Urządzenie sprawdza nowy obraz i instaluje go z konsoli (Aktualizacja) do drugiego slotu; restartuje się do nowego, a jeśli nowy nie wstanie, samo wraca do poprzedniego. Dane i ustawienia zostają na zaszyfrowanej partycji danych. Nowa wersja bramki wymaga potem zatwierdzenia na hostach (Infrastruktura).

---
← [Ustawienia](PL-Ustawienia.md) · [Spis treści](PL-Start.md) · [Bezpieczeństwo](PL-Bezpieczenstwo.md) →
