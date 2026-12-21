# Zdarzenia i Wymaga uwagi

Strona **Zdarzenia** pokazuje, co się stało i co wymaga Twojej reakcji: na górze **Wymaga uwagi**, niżej lista zdarzeń z filtrami.

## Menu

| Grupa | Pozycje |
|---|---|
| Monitoring | **Pulpit**, **Zdarzenia**, **Maszyny** |
| Zarządzanie | **Harmonogram**, **Hosty Proxmox**, **Hosty Hyper-V**, **Infrastruktura**, **Kopie zapasowe** |
| Ustawienia | **Konta**, **Powiadomienia**, **Dziennik** |
| Pomoc | **Dokumentacja** |

Liczba otwartych pozycji Wymaga uwagi jest przy **Zdarzeniach**. Pulpit pokazuje kafelki (np. Oczekujące: „N pakietów, w tym X bezpieczeństwa (Y maszyn)”) i, do ukończenia, „Pierwsze kroki: N z 5”; nie ma na nim listy zdarzeń.

## Wymaga uwagi

Na górze Zdarzeń. Każda pozycja mówi, co jest nie tak; **Otwórz** prowadzi tam, gdzie to naprawisz. Pojawiają się tam:

- nieudane przebiegi;
- maszyny bez udanej aktualizacji od 30 dni;
- nieudane sprawdzenia;
- brak QEMU Guest Agenta;
- wyłączone maszyny, które mają harmonogram;
- brak świeżej kopii;
- maszyny, których aktualizacja czeka na niższy [pierścień](PL-Maszyny.md#pierścienie-aktualizacji);
- [poprawki bezpieczeństwa](PL-Maszyny.md#poprawki-bezpieczeństwa) czekające na maszynach tylko monitorowanych albo takich, których następna aktualizacja jest za więcej niż 7 dni;
- hosty ze zmienionym kluczem SSH, odrzuconym kluczem panelu albo bramką czekającą na zatwierdzenie;
- źródła Veeama, które przestały odpowiadać;
- wycofana aktualizacja panelu;
- nieustawiona poczta e-mail;
- licencja wygasająca w ciągu 30 dni.

Przyciski przy każdej pozycji:

| Przycisk | Działanie |
|---|---|
| **Otwórz** | Przechodzi do maszyny, hosta albo ustawienia. |
| **Potwierdź** | Dla nieudanego przebiegu — jak na stronie maszyny ([Maszyny](PL-Maszyny.md#potwierdzanie-błędu)). |
| **Sprawdź ponownie** | Ponawia sprawdzenie — użyj go po usunięciu przyczyny. |
| **Ignoruj przez 7 dni** | Ukrywa pozycję; zapisane w audycie. Ukryte wracają przez „ukryte: N — pokaż”. |

Od trzech pozycji na górze są dwa przyciski dla całej listy: **„Przyjmij wszystkie do wiadomości”** (wszystkie nieudane przebiegi) i **„Zignoruj wszystkie na 7 dni”** — każdy to jeden wpis w audycie.

Konta tylko do odczytu widzą listę bez przycisków.

## Lista zdarzeń

- **Filtry:** tekst, poziom, maszyna, wynik, węzeł, zakres dat od–do, typy, **„ukryj rutynowe udane sprawdzenia”**, **„Wyczyść filtry”**.
- **Kolumny:** przycisk **☰** w nagłówku tabeli wybiera kolumny; przeciągnięcie krawędzi zmienia szerokość.
- **Eksport CSV** eksportuje to, co pokazują filtry.
- **Zdarzenia w czasie** (tu i na Pulpicie): przełącznik **1 d / 3 dni / 7 dni / 30 dni** obok legendy ustawia okres, tak samo jak wybór u góry.

**Zobacz też:** [Maszyny](PL-Maszyny.md) · [Powiadomienia i raport okresowy](PL-Powiadomienia.md) · [Dziennik techniczny](PL-Dziennik-techniczny.md)

---
[Spis treści](PL-Start.md)
