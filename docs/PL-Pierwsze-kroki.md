# Pierwsze kroki

Kreator **Pierwsze kroki** prowadzi od pustego panelu do pierwszej sprawdzonej aktualizacji. Otwiera się sam przy pierwszym logowaniu administratora, dopóki nie zostanie ukończony. Aby uruchomić go ponownie: Ustawienia → Pierwsze kroki → „Uruchom kreator ponownie”.

## Korzystanie z kreatora

- Możesz wyjść w każdej chwili; kreator wróci tam, gdzie skończyłeś.
- Pasek postępu pokazuje **„N z M kroków”**. Końcowy **Autotest** mówi „wszystko działa” albo wypisuje, co zostało, w tym krytyczne pozycje z [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md).
- Pulpit pokazuje **„Pierwsze kroki: N z 5”** (host · maszyny · harmonogram · aktualizacja testowa · powiadomienia) z przyciskami **Kontynuuj** i **Ukryj do ukończenia**.

## Kroki

| Krok | Co zrobić |
|---|---|
| **Sieć i zegar** (urządzenie) | Sprawdza DNS, dostęp HTTPS do github.com i synchronizację zegara. |
| **Host** | „Dodaj host”: podaj adres, raz porównaj odcisk klucza hosta, potem wybierz sposób wejścia — **pobierz i wklej skrypt** (zalecane) albo jednorazowo **hasło roota**. Pozostałe węzły klastra dodasz jednym kliknięciem. Szczegóły: [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md). |
| **Które maszyny aktualizować** | Zaznacz je i kliknij „Zapisz wybór”. Pozostałe są tylko pokazywane i sprawdzane. |
| **Kiedy** | Ustaw okno serwisowe (np. 01:30–05:00), noce i tempo, potem „Zapisz i ułóż harmonogram”. Maszyny trafiają w terminy poza kopiami i pracami hosta. |
| **Pierwsza aktualizacja testowa** | Wybierz działającą maszynę i kliknij **„Aktualizuj teraz”**: migawka przed, test działania po. Strona pokazuje postęp. |
| **Powiadomienia** | Ustaw SMTP i wyślij e-mail testowy ([Powiadomienia](PL-Powiadomienia.md)). |
| **Licencja** | Bez licencji: 1 host, 5 maszyn. Skopiuj kod instalacji, zamów licencję, potem „Wgraj licencję…” ([Licencja](PL-Licencja.md)). |

## Gdy krok się nie udaje

| Objaw | Co zrobić |
|---|---|
| Nie działa DNS | Konsola → 2 Network and certificate → DNS servers. |
| Nie przechodzi HTTPS do github.com | Zezwól na wychodzący HTTPS (443) z urządzenia w zaporze lub proxy. |
| Zegar niezsynchronizowany | Uruchom test sieci na konsoli (menu 5); ostatni wiersz mówi, co naprawić najpierw. |
| Nie da się dodać hosta | Zob. [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md) i [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md). |
| Aktualizacja testowa się nie udaje | Otwórz zdarzenie w [Zdarzeniach](PL-Zdarzenia-i-wymaga-uwagi.md); zob. [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md). |

Później, w razie potrzeby: serwer [Veeam](PL-Kopie-zapasowe-Veeam.md), [pierścienie aktualizacji](PL-Maszyny.md), kolejne [konta](PL-Konta-role-i-logowanie.md).

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Maszyny](PL-Maszyny.md) · [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md)

---
[Spis treści](PL-Start.md)
