# Konta, role i logowanie

Ustawienia → **Konta** to jedna lista kont; każde ma **źródło** (kto sprawdza hasło) i **rolę** (co wolno mu robić), a każde logowanie wymaga drugiego składnika.

## Źródła kont

| Źródło | Hasło sprawdza | Drugi składnik |
|---|---|---|
| **Konto panelu** (lokalne) | panel (min. 10 znaków) | **TOTP** panelu (Aegis, Google Authenticator…) z 10 jednorazowymi kodami odzyskiwania — zawsze włączone |
| **Konto Proxmoksa** (np. `root@pam`, `anna@pve`) | host Proxmox ustawiony w zasadach logowania; panel nie przechowuje hasła i przypina certyfikat tego hosta | TFA Proxmoksa albo TOTP panelu, jeśli konto nie ma TFA |

Oba źródła działają jednocześnie, np. `root@pam` na co dzień i lokalne konto zapasowe na wypadek niedostępnego Proxmoksa.

## Role

| Rola | Może |
|---|---|
| **Administrator** | wszystko: ustawienia, konta, hosty, harmonogramy |
| **Operator** | sprawdzanie, aktualizacja teraz, migawki, potwierdzanie błędów — bez ustawień, kont, hostów i usuwania migawek |
| **Tylko odczyt** | podgląd wszystkiego; przyciski akcji ukryte |

Role pilnuje serwer. Każdy zmienia własne hasło i TOTP oraz zarządza swoimi sesjami. Zawsze zostaje co najmniej jeden aktywny administrator.

## Pierwszy administrator

Tworzony **wyłącznie w instalatorze** (nazwa, hasło, TOTP sprawdzone kodem z aplikacji) — zob. [AdminUpdaterOS](PL-AdminUpdaterOS.md#instalacja). Nie ma strony pierwszego uruchomienia ani kodu konfiguracji. Panel bez administratora (np. po przywróceniu ustawień fabrycznych) trzeba zainstalować ponownie z pliku `.iso`.

## Zarządzanie kontami (administrator)

- **Dodaj konto:** źródło, login, rola, hasło dla konta panelu. Panel pokazuje raz **kod aktywacji TOTP** — przekaż go tej osobie inną drogą niż hasło.
- W tabeli: zmiana roli, nowe hasło, **Resetuj TOTP** (wylogowuje konto, daje nowy kod aktywacji), **Kod aktywacji** (nowy, gdy poprzedni wygasł), wyłączenie/włączenie (wyłączenie wylogowuje od razu), usunięcie.
- Każda zmiana kont i zasad wymaga ponownego podania **Twojego** hasła i kodu TOTP. Wszystko trafia do audytu.

## Zasady logowania (administrator)

- **Wyloguj po bezczynności:** 2–100 minut, domyślnie **5**; minutę wcześniej odliczanie z przyciskiem „Zostań zalogowany”. Liczy się tylko Twoja mysz i klawiatura. Sesja trwa najwyżej 12 h.
- **TOTP wymagany dla administratorów i operatorów** (domyślnie włączone): konto bez drugiego składnika może tylko ustawić TOTP, dopóki tego nie zrobi. Konta lokalne mają TOTP zawsze.
- **Kod aktywacji:** pierwsze ustawienie TOTP wymaga oprócz hasła jednorazowego kodu (72 h), więc samo wykradzione hasło nie wystarczy do przypięcia telefonu. Kod daje administrator, konsola (**1 Panel access**) albo `adminupdater user enroll NAZWA`. Kod z aplikacji przy logowaniu ma 3 próby, potem znowu hasło.
- **Host Proxmoksa do logowania:** adres i port; przy zmianie panel pokazuje odcisk certyfikatu do potwierdzenia i dopiero wtedy go przypina. Puste = brak kont Proxmoksa.
- **Dziennik audytu → syslog / SIEM** i **retencja** (12–120 mies.).

## Moje konto i sesje

- **Moje konto:** zmiana hasła, ustawienie albo przeniesienie TOTP na nowy telefon, nowe kody odzyskiwania (pokazywane raz). Wymaganego TOTP nie da się wyłączyć.
- **Zgubiony telefon:** wpisz kod odzyskiwania zamiast 6 cyfr (każdy działa raz) albo poproś administratora o reset TOTP.
- **Sesje:** gdzie i kiedy jesteś zalogowany; zakończ dowolną albo „Wyloguj moje pozostałe sesje”. Administrator widzi sesje wszystkich kont.

## Dziennik audytu

Dziennik tylko do dopisywania, z wykrywaniem manipulacji: logowania (także nieudane i zablokowane), wylogowania i wygaśnięcia, ponowne podanie hasła, zmiany kont i zasad, odmowy, odrzucone żądania z obcych stron i każda akcja w panelu. Nie jest przycinany przed końcem retencji; kopia trafia do lokalnego sysloga i, jeśli ustawiono, do zewnętrznego serwera (UDP albo TCP). Podgląd i spójność: Ustawienia → Konta → Dziennik audytu albo `adminupdater audit verify`.

## Logowanie po HTTP

Hasła są przyjmowane tylko przez HTTPS (bezpośrednio albo przez zaufane proxy). Starsze instalacje bez HTTPS działają, dopóki administrator nie przełączy tego w Ustawienia → Połączenie; awaryjnie `adminupdater tls allow-http on` przez SSH awaryjne.

## Dostęp awaryjny

- Konsola → **1 Panel access**: nowe hasło albo nowy kod aktywacji TOTP dla konta.
- Przez SSH awaryjne jako root: `adminupdater user list`, `user add NAZWA [--role …] [--source local|pve]`, `user passwd`, `user totp-off` (wypisze nowy kod aktywacji), `user enroll NAZWA`, `user role NAZWA admin`, `user enable`, `auth policy --idle 10 --require-totp off`.

Przy aktualizacji do 3.5 dotychczasowe ustawienia same zamieniły się w konta (dopuszczone konta Proxmoksa i konta lokalne → rola Administrator); nikt nie stracił dostępu.

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Bezpieczeństwo i NIS2](PL-Bezpieczenstwo.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)

---
[Spis treści](PL-Start.md)
