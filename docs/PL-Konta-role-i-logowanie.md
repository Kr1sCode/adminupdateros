# Konta, role i logowanie

Panel ma **jedną listę kont** (Ustawienia → **Konta**). Każde konto ma **źródło** — kto sprawdza hasło — i **rolę** — co wolno mu robić.

### Źródło konta

- **Konto panelu** (lokalne): hasło (min. 10 znaków, PBKDF2) i TOTP z dowolnej aplikacji (Aegis, Google Authenticator…) z 10 jednorazowymi kodami odzyskiwania. Jedyne źródło, gdy nie ma Proxmoksa — np. same hosty Hyper-V i panel w Dockerze.
- **Konto Proxmoksa**: nazwa z realmem dokładnie jak w Proxmoksie (np. `root@pam`, `anna@pve`). Hasło (i TFA, jeśli jest ustawione w Proxmoksie) sprawdza Proxmox ustawiony w Zasadach logowania; panel nie przechowuje hasła, a certyfikat tego hosta jest przypięty (hasło nie trafi do innego serwera). Konto bez TFA w Proxmoksie może mieć **TOTP panelu** (z kodami odzyskiwania) — wtedy po haśle Proxmoksa panel prosi o swój kod.

Oba źródła działają jednocześnie — np. `root@pam` do codziennej pracy i lokalne konto zapasowe, gdyby Proxmox był niedostępny.

### Role

- **Administrator** — wszystko: ustawienia, konta, dostęp do hostów, harmonogramy.
- **Operator** — sprawdzanie aktualizacji, aktualizacja teraz, migawki, potwierdzanie błędów; bez ustawień, kont, hostów i usuwania migawek.
- **Tylko odczyt** — podgląd całego panelu, bez żadnych zmian (przyciski akcji są ukryte).

Uprawnienia sprawdza serwer, nie tylko interfejs. Każdy, bez względu na rolę, zmienia własne hasło i TOTP oraz zarządza swoimi sesjami. Zawsze musi zostać co najmniej jeden aktywny administrator.

### Zarządzanie kontami (administrator)

- **Dodaj konto**: źródło, login, rola, a dla konta panelu hasło. Panel pokaże raz **kod aktywacji TOTP** — przekaż go tej osobie inną drogą niż hasło (osobiście, telefonicznie). Wpisze go przy pierwszym ustawianiu TOTP.
- W tabeli: zmiana roli, nowe hasło (konto panelu), **Resetuj TOTP** (np. po zgubieniu telefonu — konto zostaje wylogowane, a Ty dostajesz nowy kod aktywacji), **Kod aktywacji** (nowy, gdy poprzedni wygasł), wyłączenie/włączenie konta, usunięcie. Wyłączone konto jest wylogowywane od razu.
- Każda zmiana kont i zasad wymaga ponownego podania **Twojego** hasła (i kodu TOTP) — przejęta, otwarta sesja nie wystarczy. Wszystko trafia do dziennika (audyt).

### Zasady logowania (administrator)

- **Wyloguj po bezczynności**: od 2 do 100 minut, domyślnie **5**. Minutę przed końcem na środku ekranu pojawia się okno z odliczaniem i przyciskiem „Zostań zalogowany”. Liczy się tylko Twoja aktywność (mysz, klawiatura) — automatyczne odświeżanie panelu nie przedłuża sesji, a sesja wygasa także na serwerze. Praca w jednej karcie utrzymuje pozostałe karty. Najdłużej sesja trwa 12 h.
- **TOTP wymagany dla administratorów i operatorów**: konto bez drugiego składnika po zalogowaniu może tylko ustawić TOTP panelu (z 10 kodami odzyskiwania) — reszta panelu jest zablokowana, dopóki tego nie zrobi. Konto Proxmoksa z TFA w Proxmoksie spełnia zasadę tym TFA; konto Proxmoksa bez TFA dostaje TOTP panelu. Konta lokalne (np. sama flota Hyper-V) mają TOTP **zawsze** — każda rola, niezależnie od tej zasady; pierwsze logowanie kończy się ustawieniem TOTP i zapisaniem kodów odzyskiwania. Zasada jest domyślnie włączona.
- **Kod aktywacji**: pierwsze ustawienie wymaganego TOTP potrzebuje oprócz hasła jednorazowego kodu aktywacji (ważny 72 h) — samo hasło, np. wykradzione hasło root@pam, nie wystarczy, by przypiąć własny telefon. Kod daje administrator panelu (przy tworzeniu konta, resecie TOTP albo przyciskiem „Kod aktywacji”), instalator (na końcu instalacji), strona pierwszej konfiguracji albo konsola panelu: `adminupdater user enroll NAZWA`. Sesja przed ustawieniem TOTP może wyłącznie je ustawić (nie zmieni hasła, nie zobaczy sesji); po ustawieniu dostaje nowy identyfikator sesji. Kod z aplikacji przy logowaniu ma 3 próby, potem znowu hasło.
- **Host Proxmoksa do logowania**: adres i port; przy zmianie panel pokazuje odcisk certyfikatu do potwierdzenia i dopiero wtedy go przypina. Puste = brak kont Proxmoksa.
- **Dziennik audytu → syslog / SIEM** i **retencja** (12–120 mies.) — zob. niżej.

### Moje konto i sesje

- Ustawienia → Konta → **Moje konto**: zmiana hasła, włączenie TOTP (dostaniesz 10 kodów odzyskiwania — panel pokazuje je raz), nowe kody, przeniesienie TOTP na nowy telefon (obowiązkowego TOTP nie da się wyłączyć; po zgubieniu telefonu użyj kodu odzyskiwania albo poproś administratora o reset — wtedy ustawisz TOTP przy następnym logowaniu).
- Zgubiony telefon: przy logowaniu wpisz kod odzyskiwania zamiast 6 cyfr; każdy działa raz.
- **Sesje**: gdzie i kiedy jesteś zalogowany (adres, przeglądarka, ostatnia aktywność); możesz zakończyć dowolną albo „Wyloguj moje pozostałe sesje”. Administrator widzi sesje wszystkich kont.

### Dziennik audytu

Osobny plik, tylko dopisywany; każdy wpis zawiera skrót poprzedniego, więc zmiana, wstawienie albo usunięcie wpisu przerywa łańcuch. Zapisuje: logowania (także nieudane i zablokowane), wylogowania i wygaśnięcia sesji, ponowne podanie hasła, zmiany kont i zasad, odmowy z braku uprawnień, odrzucone żądania z obcych stron i wszystkie akcje w panelu. Nie jest przycinany (archiwa gzip, usuwane po okresie retencji); kopia trafia do lokalnego sysloga i — gdy ustawiono — do zewnętrznego serwera (UDP albo TCP). Podgląd i stan łańcucha: Ustawienia → Konta → Dziennik audytu; w kontenerze `adminupdater audit verify`.

### Logowanie po HTTP

Hasła przyjmowane są tylko przez HTTPS (bezpośrednio albo przez zaufane proxy); wyjątek — samo urządzenie. Starsze panele bez HTTPS i bez proxy działają po aktualizacji jak dotąd, dopóki administrator nie przełączy tego w Ustawienia → Połączenie. Awaryjnie w kontenerze: `adminupdater tls allow-http on`.

### Instalacja i przejście ze starszej wersji

- Pierwszego administratora tworzysz na stronie pierwszego uruchomienia jednorazowym kodem konfiguracji z konsoli maszyny (Dostęp do panelu); TOTP jest wymagane od początku.
- Przy aktualizacji do 3.5 dotychczasowe ustawienia same zamieniają się w konta: dopuszczone konta Proxmoksa (np. `root@pam`) → konta Proxmoksa z rolą Administrator, konta lokalne → konta panelu z rolą Administrator. Nikt nie traci dostępu.
- Awaryjnie: konsola maszyny → Dostęp do panelu (nowe hasło albo nowy kod aktywacji TOTP konta); przez SSH awaryjne, jako root: `adminupdater user list`, `user add NAZWA [--role …] [--source local|pve]`, `user passwd`, `user totp-off` (wypisze nowy kod aktywacji), `user enroll NAZWA`, `user role NAZWA admin`, `user enable`, `auth policy --idle 10 --require-totp off`.

---
← [Infrastruktura: hosty i lokalizacje](PL-Infrastruktura-hosty-i-lokalizacje.md) · [Spis treści](PL-Start.md) · [Powiadomienia](PL-Powiadomienia.md) →
