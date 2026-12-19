# Pierwsze kroki

Kreator **Pierwsze kroki** prowadzi od pustego panelu do pierwszej sprawdzonej aktualizacji; otwiera się sam przy pierwszym logowaniu administratora, dopóki nie zostanie ukończony (ponownie: Ustawienia → Pierwsze kroki → „Uruchom kreator ponownie”).

## Jak działa kreator

- Każdy krok czyta dane panelu, więc możesz w każdej chwili wyjść i wrócić tam, gdzie skończyłeś.
- Pasek postępu pokazuje **„N z M kroków”**; końcowy **Autotest** mówi „wszystko działa” albo wypisuje, co zostało, w tym krytyczne pozycje z [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md).
- Pulpit pokazuje **„Pierwsze kroki: N z 5”** (host · maszyny · harmonogram · aktualizacja testowa · powiadomienia) z przyciskami **Kontynuuj** i **Ukryj do ukończenia**.

## Kroki

| Krok | Co zrobić |
|---|---|
| **Sieć i zegar** (urządzenie) | Sprawdza, czy działa DNS, czy przechodzi HTTPS do github.com i czy zegar jest zsynchronizowany. Gdy DNS nie działa: konsola → 2 Network and certificate → DNS servers. |
| **Host** | „Dodaj host”: adres (raz porównaj odcisk pobranego klucza) i sposób wejścia — **pobierz i wklej skrypt** (zalecane) albo jednorazowo **hasło roota**. Pozostałe węzły klastra jednym kliknięciem. Szczegóły: [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md#dodanie-hosta). |
| **Które maszyny aktualizować** | Zaznacz je i „Zapisz wybór”; pozostałe są tylko pokazywane i sprawdzane. |
| **Kiedy** | Okno serwisowe (np. 01:30–05:00), noce i tempo; „Zapisz i ułóż harmonogram” układa maszyny poza kopiami i pracami hosta. |
| **Pierwsza aktualizacja testowa** | Wybierz działającą maszynę i kliknij **„Aktualizuj teraz”**: migawka przed, test działania po; strona śledzi przebieg co 15 s. |
| **Powiadomienia** | Ustaw SMTP i wyślij e-mail testowy ([Powiadomienia](PL-Powiadomienia.md)). |
| **Licencja** | Bez licencji: 1 host, 5 maszyn. Skopiuj kod instalacji, zamów licencję, potem „Wgraj licencję…” ([Licencja](PL-Licencja.md)). |

Później, w razie potrzeby: serwer [Veeam](PL-Kopie-zapasowe-Veeam.md), [pierścienie aktualizacji](PL-Maszyny.md#pierścienie-aktualizacji), kolejne [konta](PL-Konta-role-i-logowanie.md).

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Maszyny](PL-Maszyny.md) · [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md)

---
[Spis treści](PL-Start.md)
