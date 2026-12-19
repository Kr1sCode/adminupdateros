# Historia zmian

Wymienione są tylko ostatnie wersje. Wydania: [Wydania](https://github.com/Kr1sCode/adminupdateros/releases).

## 0.7.5
- **Poprawka**: porównywanie wersji. Numer czteroczłonowy (np. 0.7.3.1) jest teraz poprawnie ustawiany między swoją wersją bazową a następnym wydaniem, więc urządzenie na takiej wersji widzi kolejną aktualizację.
- **Aktualizacja systemu nie czeka już po cichu**: nowsza wersja już zainstalowana w drugim slocie jest traktowana jako oczekująca na restart, a gdy nic nie dało się zainstalować, choć jest oferowana nowsza wersja, karta wersji i dziennik techniczny mówią o tym (z tym, co wie system) i wskazują konsolę (menu 3).

## 0.7.4
- **Panel dostarczany w postaci skompilowanej**: obraz urządzenia nie zawiera już panelu w czytelnej postaci. Działanie bez zmian; cały zestaw testów przy każdej zmianie biegnie też na skompilowanym panelu.
- **Dokumentacja** przebudowana: 17 par stron EN/PL w pięciu kategoriach (Start, Codzienna praca, Administracja, Bezpieczeństwo i zgodność, Pomoc), krótsze strony, aktualne dla tej wersji. Strona Dokumentacja w panelu odsyła do nich i zachowuje offline „Pierwsze kroki” i „Rozwiązywanie problemów”.

## 0.7.3.1
- **Raport okresowy (PDF)** — Ustawienia → Powiadomienia → Raport okresowy: co zaktualizowano (per maszyna i pierścień), co się nie udało albo zostało odłożone i dlaczego, oczekujące poprawki bezpieczeństwa, logowania i łańcuch dziennika audytu oraz dowody do NIS2 art. 21. **Pobierz teraz** za wybrany okres (poprzedni/bieżący miesiąc, poprzedni tydzień, ostatnie 7/30 dni) albo **wysyłka e-mailem** co miesiąc lub co tydzień w wybrany dzień i o wybranej godzinie, do własnych odbiorców, z nazwą firmy lub klienta, po polsku albo po angielsku. Generowany w appliance (reportlab i czcionki DejaVu są teraz w obrazie).
- **Powiadomienia** przeniesione w menu pod Ustawienia.
- **Wymaga uwagi** przeniesione z Pulpitu do **Zdarzeń** (licznik w menu też); lista ostatnich zdarzeń zniknęła z Pulpitu — wszystko jest w Zdarzeniach.
- **Zdarzenia**: filtry po wyniku, węźle i zakresie dat, „Wyczyść filtry”, wybór kolumn i zmiana ich szerokości, wyraźniejszy przycisk eksportu CSV.

## 0.7.3
- **Poprawki bezpieczeństwa wśród oczekujących aktualizacji** (offline — bez bazy CVE, nic nie wychodzi z appliance). Debian i Ubuntu: po źródle pakietu (*-security); Windows: po tytułach aktualizacji (definicje Defendera liczone osobno). Alpine, Arch i Fedora/RHEL nie oznaczają poprawek bezpieczeństwa na swoich listach: pokazywane jako nieznane, nigdy zgadywane. Aktualizacje jądra są oznaczone (wymagają restartu).
- Maszyny: liczba poprawek bezpieczeństwa i znacznik jądra w kolumnie Oczekujące, filtr **Bezpieczeństwo**; strona maszyny pokazuje poprawki bezpieczeństwa na górze listy. Pulpit: liczba poprawek bezpieczeństwa na kaflu Oczekujące; „Wymaga uwagi” pokazuje maszyny tylko monitorowane z poprawkami bezpieczeństwa i maszyny, których najbliższa aktualizacja jest za ponad 7 dni.
