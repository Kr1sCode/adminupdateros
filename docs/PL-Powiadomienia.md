# Powiadomienia

Panel wysyła e-maile **sam**, przez serwer SMTP ustawiony w panelu (menu **Powiadomienia**, administratorzy). Hosty niczego nie wysyłają i nie potrzebują konfiguracji poczty (od wersji 0.5.4).

### Serwer poczty (SMTP)

- **Wysyłanie** włączone / wyłączone.
- **Serwer** (nazwa albo adres IP) i **port**.
- **Szyfrowanie**: STARTTLS (587), SSL/TLS (465) albo bez szyfrowania (25). Certyfikat serwera jest sprawdzany.
- **Login** (puste = bez logowania) i **hasło** — hasło leży w osobnym pliku na zaszyfrowanym dysku panelu i nigdy nie wraca do przeglądarki („bez zmian”, gdy jest ustawione).
- **Nadawca** (np. `adminupdater@example.com`) i **odbiorcy** po przecinku.

### Co i kiedy wysyłać

- **Wyniki zadań**: tylko problemy (domyślnie), wszystkie albo nie wysyłaj.
- **Grupowanie**: jeden e-mail na przebieg (zestawienie całej partii) albo osobny e-mail na maszynę.
- **Format**: HTML albo tekst.
- **Zdarzenia** — zaznacz, co chcesz dostawać:
  - aktualizacje maszyn;
  - aktualizacja i restart hostów;
  - pominięte terminy;
  - migawki (domyślnie wyłączone);
  - utrata (brak kontaktu przez 15 min; raz na awarię) i powrót połączenia z hostem;
  - aktualizacja samego panelu (na [AdminUpdaterOS](PL-AdminUpdaterOS.md): e-mail, gdy panel sam się zaktualizował).

**Wyślij test** zapisuje ustawienia i od razu wysyła e-mail testowy; odpowiedź serwera SMTP (np. odrzucony login) jest pokazywana. E-maile wychodzą w tle — wolny albo martwy serwer SMTP nigdy nie wstrzymuje zadań; nieudana wysyłka trafia do [dziennika technicznego](PL-Dziennik-techniczny.md).

---
← [Konta, role i logowanie](PL-Konta-role-i-logowanie.md) · [Spis treści](PL-Start.md) · [Ustawienia](PL-Ustawienia.md) →
