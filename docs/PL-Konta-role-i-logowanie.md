# Konta, role i logowanie

Ustawienia → **Konta** to lista wszystkich, którzy mogą logować się do panelu. Każde konto ma **źródło** (kto sprawdza hasło) i **rolę** (co wolno mu robić). Każde konto panelu oraz każdy administrator i operator z Proxmoksa loguje się z drugim składnikiem (konta Proxmoksa tylko do odczytu nie muszą).

## Źródła kont

| Źródło | Hasło sprawdza | Drugi składnik |
|---|---|---|
| **Konto panelu** (lokalne) | panel (co najmniej 10 znaków) | aplikacja uwierzytelniająca (TOTP, np. Aegis, Google Authenticator) i jednorazowe kody odzyskiwania — zawsze włączone |
| **Konto Proxmoksa** (np. `root@pam`, `anna@pve`) | host Proxmox ustawiony w zasadach logowania; panel nie przechowuje hasła | TFA Proxmoksa albo TOTP panelu, jeśli konto nie ma TFA — wymagane dla administratorów i operatorów, gdy „TOTP wymagany” jest włączony; nie dla kont tylko do odczytu |

Możesz używać obu, np. `root@pam` na co dzień i lokalnego konta zapasowego na wypadek niedostępnego Proxmoksa.

## Role

| Rola | Może |
|---|---|
| **Administrator** | wszystko: ustawienia, konta, hosty, harmonogramy |
| **Operator** | sprawdzanie, aktualizacja teraz, migawki, potwierdzanie błędów — bez ustawień, kont, hostów i usuwania migawek |
| **Tylko odczyt** | podgląd wszystkiego; przyciski akcji są ukryte |

Każdy może zmienić własne hasło i TOTP oraz zarządzać swoimi sesjami. Panel zawsze zachowuje co najmniej jednego aktywnego administratora.

## Pierwszy administrator

Pierwszego administratora tworzy się **wyłącznie w instalatorze** — zob. [AdminUpdaterOS](PL-AdminUpdaterOS.md#instalacja). Panel bez administratora (np. po przywróceniu ustawień fabrycznych) trzeba zainstalować ponownie z pliku `.iso`.

## Dodawanie i zmiana konta (administrator)

1. Ustawienia → Konta → **Dodaj konto**: wybierz źródło, login i rolę; dla konta panelu ustaw hasło.
2. Panel raz pokazuje **kod aktywacji TOTP**. Przekaż go tej osobie inną drogą niż hasło.
3. Osoba loguje się hasłem i kodem aktywacji, a potem ustawia aplikację uwierzytelniającą.

W tabeli kont możesz też zmienić rolę, ustawić nowe hasło, **Resetuj TOTP** (wylogowuje konto i daje nowy kod aktywacji), wydać nowy **Kod aktywacji**, gdy poprzedni wygasł, wyłączyć/włączyć konto (wyłączenie wylogowuje od razu) i je usunąć.

Każda zmiana kont lub zasad logowania wymaga ponownego podania **Twojego** hasła i kodu TOTP i trafia do dziennika audytu.

## Zasady logowania (administrator)

- **Wyloguj po bezczynności:** 2–100 minut (domyślnie 5). Chwilę wcześniej pojawia się odliczanie z przyciskiem „Zostań zalogowany”.
- **TOTP wymagany dla administratorów i operatorów** (domyślnie włączone): konto bez drugiego składnika może tylko ustawić TOTP, dopóki tego nie zrobi.
- **Kod aktywacji:** pierwsze ustawienie TOTP wymaga oprócz hasła jednorazowego kodu, więc samo wykradzione hasło nie wystarczy. Kod wygasa po 72 godzinach; w razie potrzeby wydaj nowy.
- **Host Proxmoksa do logowania:** adres i port. Przy zmianie porównaj pokazany odcisk certyfikatu z odciskiem na hoście, zanim potwierdzisz. Zostaw puste, jeśli nie używasz kont Proxmoksa.
- **Dziennik audytu → syslog / SIEM** i **retencja** (12–120 miesięcy).

## Moje konto i sesje

- **Moje konto:** zmiana hasła, ustawienie TOTP albo przeniesienie go na nowy telefon, nowe kody odzyskiwania (pokazywane raz).
- **Zgubiony telefon:** wpisz kod odzyskiwania zamiast 6 cyfr (każdy kod działa raz) albo poproś administratora o reset TOTP.
- **Sesje:** zobacz, gdzie jesteś zalogowany, zakończ dowolną sesję albo użyj „Wyloguj moje pozostałe sesje”. Administratorzy widzą sesje wszystkich kont.

## Dziennik audytu

Dziennik audytu zapisuje logowania (także nieudane i zablokowane), wylogowania, zmiany kont i zasad, odmowy oraz każdą akcję w panelu. Wpisy są tylko dopisywane; łańcuch skrótów pokazuje, że wpis został zmieniony. Ktoś z pełnym dostępem do urządzenia mógłby przepisać cały plik, dlatego jako dowód wysyłaj dziennik do SIEM.

Podgląd i sprawdzenie spójności: Ustawienia → Konta → **Dziennik audytu** albo `adminupdater audit verify`.

## Logowanie po HTTP

Hasła są przyjmowane tylko przez HTTPS (bezpośrednio albo przez zaufane reverse proxy). Starsze instalacje bez HTTPS działają, dopóki administrator nie przełączy się na HTTPS w Ustawienia → Połączenie. Awaryjnie: `adminupdater tls allow-http on` przez SSH awaryjne.

## Dostęp awaryjny

- Konsola → **1 Panel access**: nowe hasło albo nowy kod aktywacji TOTP dla konta.
- Przez SSH awaryjne jako root: `adminupdater user list`, `user add NAZWA [--role …] [--source local|pve]`, `user passwd`, `user totp-off` (wypisze nowy kod aktywacji), `user enroll NAZWA`, `user role NAZWA admin`, `user enable`, `auth policy --idle 10 --require-totp off`.

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Bezpieczeństwo i NIS2](PL-Bezpieczenstwo.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)

---
[Spis treści](PL-Start.md)
