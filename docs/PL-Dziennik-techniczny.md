# Dziennik techniczny

Ustawienia → **Dziennik** (administratorzy) pokazuje wszystko, co robi panel — połączenia z hostami i serwerami Veeam, zadania i wyniki, błędy, działania administratorów — i pozwala zgłosić błąd z zamaskowanym fragmentem; [dziennik audytu](PL-Konta-role-i-logowanie.md#dziennik-audytu) jest osobny.

## Co jest zapisywane

- **Powtórzenia są zwijane** do jednej linii na godzinę z „(×N w ostatniej godzinie)” — nigdy wyniki różnych maszyn, nigdy działania administratorów.
- Problemy z połączeniem i skanem są zapisywane, gdy się **zaczynają** i gdy się **kończą**.
- Ponowne sprawdzenie z tym samym wynikiem nie jest zapisywane drugi raz.

## Wyszukiwanie

- **Widok:** domyślnie „ważne (błędy, ostrzeżenia, audyt)”; **„wszystko”** jednym kliknięciem.
- **Szukaj** po słowach (wszystkie muszą być w linii, wielkość liter bez znaczenia) albo wyrażeniem regularnym między ukośnikami, np. `/rc=1\d\d/`.
- **Poziom** (wszystkie, błędy, ostrzeżenia, działania administratorów), daty **od / do**, liczba linii (500–20 000). Najnowsze na górze; widać liczbę trafień i rozmiar dziennika.
- **Eksportuj cały** pobiera cały dziennik (zapisane w audycie).

## Retencja

- **Przechowuj** N dni (1–3650, domyślnie 30) i **najwyżej** N MB (5–5000, domyślnie 50); przycinanie raz dziennie, od najstarszych linii.
- **„Zapisz i przytnij teraz”** stosuje to od razu i podaje, ile linii usunięto (zapisane w audycie).

## Zgłoś błąd

| Przycisk | Co robi |
|---|---|
| **Kopiuj zamaskowany fragment** | Kopiuje ostatnie 60 linii bieżącego widoku i pokazuje je. Maskowane: adresy IP, IPv6, e-maile, nazwy hostów (→ host1, host2…), konta (→ user1 / `<user>`) i domeny. |
| **Zgłoś błąd na GitHubie** | Otwiera nowe zgłoszenie w [Kr1sCode/adminupdateros](https://github.com/Kr1sCode/adminupdateros/issues) z wypełnioną wersją panelu, przeglądarką i szablonem. |

Panel sam niczego nie wysyła. **Zgłoszenie jest publiczne — przeczytaj tekst przed wysłaniem**; maskowanie może coś przeoczyć.

**Zobacz też:** [Ustawienia](PL-Ustawienia.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md) · [Zdarzenia i Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md)

---
[Spis treści](PL-Start.md)
