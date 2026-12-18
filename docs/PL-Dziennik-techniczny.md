# Dziennik techniczny

Ustawienia → **Dziennik** (osobna strona w menu, tylko administratorzy): wszystko, co panel robi — połączenia z hostami i serwerami Veeam, zadania i ich wyniki, błędy, działania administratorów. Służy do ustalenia, co się stało; [dziennik audytu](PL-Konta-role-i-logowanie.md) jest osobny i nigdy nie jest przycinany.

### Wyszukiwanie

- **Szukaj** po słowach (każde słowo musi być w linii, wielkość liter bez znaczenia) albo wyrażeniem regularnym między ukośnikami, np. `/rc=1\d\d/`.
- **Poziom**: wszystkie poziomy, błędy, ostrzeżenia albo działania administratorów.
- Daty **od / do** oraz liczba pokazywanych linii (od 500 do 20 000).
- Najnowsze linie są na górze; nad listą: ile linii pasuje i jaki rozmiar ma cały dziennik.
- **Eksportuj cały** pobiera cały dziennik jako plik tekstowy (eksport trafia do dziennika audytu).

### Retencja

- **Przechowuj** N dni (1–3650, domyślnie 30) i **najwyżej** N MB (5–5000, domyślnie 50).
- Dziennik jest przycinany **raz dziennie**: najpierw znikają linie starsze niż limit, potem najstarsze linie, aż plik zmieści się w limicie rozmiaru.
- **„Zapisz i przytnij teraz”** od razu stosuje nową retencję i podaje, ile starych linii usunięto (zapisane w dzienniku audytu).

---
← [Ustawienia](PL-Ustawienia.md) · [Spis treści](PL-Start.md) · [Aktualizacja panelu](PL-Aktualizacja-panelu.md) →
