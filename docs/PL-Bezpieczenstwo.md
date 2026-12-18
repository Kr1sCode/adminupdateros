# Bezpieczeństwo

### Na hostach

- Wszystkie zgody i limity (aktualizacja i restart hosta, włączanie maszyn, prefiksy i limity migawek) zapisane **na hoście**; panel może tylko prosić. O tym, które maszyny są aktualizowane, decyduje panel (białą listę hosta usunięto w 0.4.4).
- Host uruchamia tylko zatwierdzoną wersję bramki (SHA-256); przez sieć nie idą polecenia, tylko nazwy akcji; nieznany rodzaj zadania jest odrzucany.
- Wpis klucza panelu: wymuszona komenda, `restrict`, obowiązkowe ograniczenie adresu (`from=`), Python w trybie izolowanym.
- Hyper-V: chroniony katalog roboczy (tylko SYSTEM i Administratorzy), ponowne sprawdzenie skrótu przy starcie zadania, zapora otwarta tylko dla adresu panelu, poświadczenia gości zaszyfrowane na hoście.

### Panel

- Działa jako zwykły użytkownik `adminupdater` z izolacją systemd (system plików tylko do odczytu poza własnymi katalogami, filtr wywołań systemowych, brak dodatkowych uprawnień jądra); root tylko w małym pomocniku aktualizacji. Docker: bez roota, bez uprawnień jądra, z systemem plików tylko do odczytu.
- Pliki danych 0600, katalogi 0700; hasła PBKDF2-SHA256 (600 000 iteracji), kody odzyskiwania tylko jako skróty.
- Hasło SMTP i hasło konta Veeama leżą we własnych plikach 0600 na zaszyfrowanym dysku danych i nigdy nie wracają do przeglądarki. Veeam przez PowerShell używa **osobnego** klucza SSH, który może uruchomić tylko skrypt odczytu; Veeam przez REST ufa tylko przypiętemu certyfikatowi.
- Konta z rolami pilnowanymi przez serwer; ponowne hasło przy zmianach kont, zasad, HTTPS i aktualizacji; MFA wymagane opcjonalnie także dla kont Proxmoksa; limit prób logowania, którego nie da się wyzerować.
- Logowanie tylko przez HTTPS (nowe instalacje: własny certyfikat od startu); nagłówki bezpieczeństwa (CSP, zakaz ramek, HSTS); ochrona przed CSRF; sesje po stronie serwera z wylogowaniem po bezczynności.
- Dziennik audytu z łańcuchem skrótów, wysyłka do syslog/SIEM.
- Przypięte klucze SSH hostów i przypięty certyfikat Proxmoksa; wyniki z hostów filtrowane (host nie nadpisze stanu panelu).

### Łańcuch dostaw

- Wydania podpisane Ed25519 (paczka, manifest z wersją, instalator); instalator nie zainstaluje niepodpisanej paczki i generuje skrypt hosta z podpisanej paczki na samym hoście.
- **Obrazy AdminUpdaterOS** budowane są w CI z przypiętej migawki Debiana i podpisanej paczki panelu; obraz systemu jest podpisany dla Secure Boot, a jego `/usr` chroni dm-verity, paczki aktualizacji mają sumy SHA-256, akcje CI są przypięte do commitów, a każde wydanie wymaga ręcznego zatwierdzenia.

Więcej: rozdział „NIS2: środki i analiza ryzyka”.

---
← [Aktualizacja panelu](PL-Aktualizacja-panelu.md) · [Spis treści](PL-Start.md) · [NIS2: środki i analiza ryzyka](PL-NIS2-srodki-i-analiza-ryzyka.md) →
