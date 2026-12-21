# Powiadomienia i raport okresowy

Panel wysyła e-maile przez Twój serwer SMTP: wyniki zadań, zdarzenia i okresowy raport PDF. Hosty niczego nie wysyłają. Ustawienia → **Powiadomienia** (administratorzy).

## Ustawienie serwera poczty (SMTP)

| Pole | Uwagi |
|---|---|
| Wysyłanie | włączone / wyłączone |
| Serwer, port | nazwa albo adres IP |
| Szyfrowanie | STARTTLS (587), SSL/TLS (465) albo bez (25); certyfikat serwera musi być ważny |
| Login, hasło | zostaw pusty login, jeśli serwer nie wymaga logowania; hasło jest przechowywane w postaci zaszyfrowanej na urządzeniu i nie jest już nigdy pokazywane |
| Nadawca, odbiorcy | odbiorcy po przecinku |

Kliknij **Wyślij test**: zapisuje ustawienia, wysyła wiadomość i pokazuje odpowiedź serwera SMTP. Wysyłka nigdy nie wstrzymuje zadań aktualizacji. Nieudane wysyłki trafiają do [dziennika technicznego](PL-Dziennik-techniczny.md). Nieustawiona poczta jest widoczna w [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md).

## Co wysyłać

- **Wyniki zadań:** tylko problemy (domyślnie), wszystkie albo nic; **jeden e-mail na przebieg** albo **na maszynę**; HTML albo tekst.
- **Zdarzenia** (zaznacz potrzebne): aktualizacje maszyn · aktualizacja i restart hostów · pominięte terminy · migawki (domyślnie wyłączone) · utrata hosta (raz na awarię) i jego powrót · urządzenie samo się zaktualizowało.

## Raport okresowy (PDF)

Ustawienia → Powiadomienia → **Raport okresowy (PDF)**. Tylko administratorzy, bo raport zawiera podsumowanie audytu.

**Co zawiera raport:**

- podsumowanie floty;
- maszyny w okresie: grupa, maszyna, pierścień, udane / nieudane aktualizacje, ostatnia udana, oczekujące aktualizacje z liczbą poprawek bezpieczeństwa;
- co się nie udało albo zostało wstrzymane i dlaczego;
- oczekujące poprawki bezpieczeństwa;
- logowania, nieudane logowania, odmowy dostępu, zmiany administracyjne;
- wynik sprawdzenia spójności dziennika audytu;
- sekcję **NIS2 art. 21 ust. 2** z dowodami z okresu: (e) obsługa podatności, (c) ciągłość działania, (i)(j) kontrola dostępu i uwierzytelnianie, rejestrowanie zdarzeń.

**Pobierz teraz:** poprzedni miesiąc, ten miesiąc, poprzedni tydzień, ostatnie 30 dni, ostatnie 7 dni.

**Automatyczna wysyłka e-mailem:**

| Ustawienie | Wartości |
|---|---|
| Częstotliwość | co miesiąc (dzień 1–28) albo co tydzień (dzień tygodnia), o wybranej godzinie |
| Odbiorcy | własna lista; puste = odbiorcy powiadomień |
| Nazwa na raporcie | Twoja firma albo klient |
| Język | polski albo angielski |

**Wyślij teraz e-mailem** sprawdza, czy działa cała ścieżka.

## Gdy e-maile nie przychodzą

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| **Wyślij test** pokazuje błąd | zły serwer, port, szyfrowanie albo login | Przeczytaj odpowiedź SMTP, popraw wskazane pole i wyślij test ponownie. |
| Test działa, e-maile z zadań nie przychodzą | wyniki zadań ustawione na „nic” albo wysyłane są tylko problemy | Sprawdź **Wyniki zadań**. |
| Nic nie przychodzi, brak błędu | filtr antyspamowy albo zły odbiorca | Sprawdź listę odbiorców i folder spamu; poszukaj nieudanych wysyłek w [dzienniku technicznym](PL-Dziennik-techniczny.md). |

**Zobacz też:** [Zdarzenia i Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md) · [Ustawienia](PL-Ustawienia.md) · [Bezpieczeństwo i NIS2](PL-Bezpieczenstwo.md)

---
[Spis treści](PL-Start.md)
