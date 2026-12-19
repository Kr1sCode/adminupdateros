# Powiadomienia i raport okresowy

Panel wysyła e-maile **sam** przez Twój serwer SMTP — wyniki zadań, zdarzenia i okresowy raport PDF (Ustawienia → **Powiadomienia**, administratorzy); hosty niczego nie wysyłają.

## Serwer poczty (SMTP)

| Pole | Uwagi |
|---|---|
| Wysyłanie | włączone / wyłączone |
| Serwer, port | nazwa albo adres IP |
| Szyfrowanie | STARTTLS (587), SSL/TLS (465) albo bez (25); certyfikat serwera jest sprawdzany |
| Login, hasło | pusty login = bez logowania; hasło zostaje na zaszyfrowanym dysku i nigdy nie wraca do przeglądarki |
| Nadawca, odbiorcy | odbiorcy po przecinku |

**Wyślij test** zapisuje i od razu wysyła, pokazując odpowiedź serwera SMTP. Poczta wychodzi w tle; wolny serwer SMTP nigdy nie wstrzymuje zadań; nieudane wysyłki trafiają do [dziennika technicznego](PL-Dziennik-techniczny.md). Nieustawiona poczta jest w [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md).

## Co wysyłać

- **Wyniki zadań:** tylko problemy (domyślnie), wszystkie albo nic; **jeden e-mail na przebieg** albo **na maszynę**; HTML albo tekst.
- **Zdarzenia** (zaznacz): aktualizacje maszyn · aktualizacja i restart hostów · pominięte terminy · migawki (domyślnie wyłączone) · utrata hosta (15 min bez kontaktu, raz na awarię) i powrót · urządzenie samo się zaktualizowało.

## Raport okresowy (PDF)

Ustawienia → Powiadomienia → **Raport okresowy (PDF)**. Tylko administratorzy (zawiera podsumowanie audytu); generowany na urządzeniu.

**Zawartość:**

- podsumowanie floty;
- maszyny w okresie: grupa, maszyna, pierścień, udane / nieudane aktualizacje, ostatnia udana, oczekujące z liczbą poprawek bezpieczeństwa;
- co się nie udało albo zostało wstrzymane i dlaczego;
- oczekujące poprawki bezpieczeństwa;
- logowania, nieudane logowania, odmowy dostępu, zmiany administracyjne;
- wynik sprawdzenia spójności dziennika audytu;
- sekcja **NIS2 art. 21 ust. 2** z dowodami z okresu: (e) obsługa podatności, (c) ciągłość działania, (i)(j) kontrola dostępu i uwierzytelnianie, rejestrowanie zdarzeń.

**Pobierz teraz:** poprzedni miesiąc, ten miesiąc, poprzedni tydzień, ostatnie 30 dni, ostatnie 7 dni.

**Automatyczny e-mail:**

| Ustawienie | Wartości |
|---|---|
| Częstotliwość | co miesiąc (dzień 1–28) albo co tydzień (dzień tygodnia), o wybranej godzinie |
| Odbiorcy | własna lista; puste = odbiorcy powiadomień |
| Nazwa na raporcie | firma albo klient |
| Język | polski albo angielski |

**Wyślij teraz e-mailem** sprawdza całą ścieżkę.

**Zobacz też:** [Zdarzenia i Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md) · [Ustawienia](PL-Ustawienia.md) · [Bezpieczeństwo i NIS2](PL-Bezpieczenstwo.md)

---
[Spis treści](PL-Start.md)
