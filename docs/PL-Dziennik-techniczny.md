# Dziennik techniczny

Ustawienia → **Dziennik** (administratorzy) pokazuje, co robi panel: połączenia z hostami i serwerami Veeam, zadania i ich wyniki, błędy oraz działania administratorów. Służy do ustalenia, dlaczego coś się nie udało, i do zgłoszenia błędu. [Dziennik audytu](PL-Konta-role-i-logowanie.md#dziennik-audytu) jest prowadzony osobno.

## Co widać w dzienniku

- Powtarzający się komunikat jest pokazywany raz na godzinę z „(×N w ostatniej godzinie)”. Wyniki różnych maszyn i działania administratorów są zawsze wypisywane osobno.
- Problemy z połączeniem i skanem pojawiają się raz, gdy się **zaczynają**, i raz, gdy się **kończą**.
- Ponowne sprawdzenie z tym samym wynikiem nie jest zapisywane drugi raz.

## Wyszukiwanie w dzienniku

- **Widok:** domyślnie „ważne (błędy, ostrzeżenia, audyt)”; przełącz na **„wszystko”**, aby zobaczyć pełne szczegóły.
- **Szukaj** po słowach (wszystkie muszą być w linii, wielkość liter bez znaczenia) albo wyrażeniem regularnym między ukośnikami, np. `/rc=1\d\d/`.
- **Poziom** (wszystkie, błędy, ostrzeżenia, działania administratorów), daty **od / do** i liczba linii (500–20 000). Najnowsze linie są na górze; widać liczbę trafień i rozmiar dziennika.
- **Eksportuj cały** pobiera cały dziennik (zapisane w audycie).

## Jak długo dziennik jest przechowywany

- **Przechowuj** N dni (1–3650, domyślnie 30) i **najwyżej** N MB (5–5000, domyślnie 50); najpierw usuwane są najstarsze linie.
- **„Zapisz i przytnij teraz”** od razu stosuje nowe limity i podaje, ile linii usunięto (zapisane w audycie).

## Zgłoś błąd

1. Ustaw widok i filtry tak, aby problem był widoczny.
2. Kliknij **Kopiuj zamaskowany fragment**. Kopiuje najnowsze linie bieżącego widoku i je pokazuje. Adresy IP, e-maile, nazwy hostów, nazwy kont i domeny są zastępowane symbolami (host1, user1…).
3. Kliknij **Zgłoś błąd na GitHubie**. Otwiera nowe zgłoszenie w [Kr1sCode/adminupdateros](https://github.com/Kr1sCode/adminupdateros/issues) z wypełnioną wersją panelu, przeglądarką i szablonem. Wklej fragment.

Panel sam niczego nie wysyła. **Zgłoszenie jest publiczne — przeczytaj tekst przed wysłaniem**; maskowanie może coś przeoczyć, np. nazwę klienta w nazwie maszyny.

**Zobacz też:** [Ustawienia](PL-Ustawienia.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md) · [Zdarzenia i Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md)

---
[Spis treści](PL-Start.md)
