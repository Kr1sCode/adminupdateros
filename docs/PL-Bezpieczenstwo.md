# Bezpieczeństwo i NIS2

Co chroni hosty, panel i aktualizacje, jak adminupdater wspiera środki z art. 21 NIS2 i co zostaje po stronie organizacji — pomoc przy analizie ryzyka, nie certyfikat zgodności.

## Na hostach

- Wszystkie zgody i limity (aktualizacja i restart hosta, włączanie maszyn, prefiksy i limity migawek) są zapisane **na hoście**; panel może tylko prosić.
- Host uruchamia tylko **zatwierdzoną przez siebie wersję bramki**; przez sieć idą tylko nazwy czynności, nigdy polecenia.
- Wpis klucza panelu jest ograniczony: bez powłoki, bez przekierowań, tylko z adresu panelu.
- Hyper-V: chroniony katalog roboczy (tylko SYSTEM i Administratorzy), zapora otwarta tylko dla adresu panelu, poświadczenia gości zaszyfrowane na hoście.

## Panel

- Podpisane urządzenie tylko do odczytu z Secure Boot; dane na dysku **zaszyfrowanym i związanym z TPM** maszyny; z sieci dostępny tylko HTTPS (443); bez powłoki i SSH poza ograniczonym w czasie SSH awaryjnym.
- Panel działa bez uprawnień, w piaskownicy; hasła zapisane tylko jako solone skróty; hasła SMTP i Veeama nigdy nie wracają do przeglądarki. Veeam przez PowerShell używa osobnego klucza, który może tylko czytać.
- Role pilnowane przez serwer; ponowne hasło przy zmianach kont, zasad, HTTPS i aktualizacji; **MFA dla każdego konta**; limit prób logowania, którego nie da się wyzerować.
- Logowanie tylko przez HTTPS, nagłówki bezpieczeństwa, ochrona przed CSRF, sesje po stronie serwera z wylogowaniem po bezczynności.
- **Dziennik audytu tylko do dopisywania, z wykrywaniem manipulacji**, wysyłany do syslog/SIEM.
- Przypięte klucze SSH hostów i certyfikat Proxmoksa; wyniki z hostów są filtrowane.

## Łańcuch dostaw

- Wydania i aktualizacje urządzenia są **podpisane**; urządzenie instaluje tylko sprawdzone aktualizacje i samo wraca, gdy nowa wersja nie wstanie.
- Każde wydanie wymaga ręcznego zatwierdzenia przez właściciela. Odciski kluczy podpisujących: [Keys](Keys.md).

## NIS2 art. 21 ust. 2 — co daje panel

| Środek | Jak |
|---|---|
| (a) analiza ryzyka, (e) bezpieczeństwo systemów, obsługa podatności | terminowe łatanie: harmonogramy, okna omijające kopie, migawka przed zmianą, test działania i wycofanie, pierścienie aktualizacji, oczekujące poprawki bezpieczeństwa, alarmy o zaległościach |
| (b) obsługa incydentów, zgłaszanie z art. 23 | dziennik audytu (kto, co, kiedy, skąd, wynik — także odmowy i nieudane logowania), wysyłka do SIEM, retencja 12–120 mies., `adminupdater audit verify` |
| (c) ciągłość działania | migawki przed aktualizacją, automatyczny powrót (poza kontrolerami domeny), repliki DR panelu nietykane |
| (d) łańcuch dostaw | podpisane wydania; niepodpisane i starsze paczki odrzucane |
| (i) kontrola dostępu | role, najmniejsze uprawnienia, ponowne uwierzytelnienie przy zmianach, wylogowanie po bezczynności, lista sesji |
| (j) MFA | TOTP z kodami odzyskiwania dla każdego konta; TFA Proxmoksa akceptowane |
| (h) kryptografia | HTTPS, podpisane wydania, przypięte certyfikaty i klucze hostów, zaszyfrowane poświadczenia gości |

[Okresowy raport PDF](PL-Powiadomienia.md#raport-okresowy-pdf) zbiera dowody dla (e), (c), (i)(j) i rejestrowania zdarzeń za każdy okres.

## Analiza ryzyka: co może przejęty panel

- **Nie może:** uruchomić dowolnego kodu na hoście, zmienić zgód ani limitów hosta, zrestartować hosta ani włączyć wyłączonej maszyny bez zgody, usunąć cudzych migawek, wysłać poczty przez host, połączyć się spoza dozwolonego adresu.
- **Może** (na hostach, na które go wpuszczono): aktualizować i restartować ich maszyny, tworzyć i usuwać migawki panelu w limitach hosta, wymusić wycofanie przez nieudany test działania. Ograniczaj to wyborem hostów, na które wpuszczasz panel, i limitami hosta.
- **Ryzyka resztkowe:** „Zatwierdź wersję” uruchamia skrypt z panelu — najpierw przeczytaj wypisane zmiany; konto z rolą Administrator jest najcenniejszym celem.

## Ochrona danych

Panel działa w całości w Twoim środowisku: bez serwera licencyjnego i bez telemetrii. Producent nie otrzymuje, nie przechowuje ani nie przetwarza Twoich danych ani danych osobowych Twoich użytkowników i systemów i nie ma dostępu do Twojej instalacji, więc umowa powierzenia przetwarzania nie jest potrzebna. Urządzenie łączy się z github.com wyłącznie po to, by sprawdzać i pobierać własne aktualizacje. To, co przesyłasz producentowi (zgłoszenie błędu, fragment dziennika), zależy od Ciebie: najpierw zamaskuj dane osobowe.

## Do zrobienia po stronie organizacji

1. Zostaw włączone „TOTP wymagany” i nadawaj najniższe potrzebne role.
2. Wysyłaj dziennik audytu do SIEM/syslog; retencja zgodna z polityką (zalecane ≥ 24 mies.).
3. Używaj panelu tylko przez HTTPS; logowanie po HTTP zablokowane.
4. `allow_power_on = off`, sensowne limity migawek, ograniczenie do adresu panelu na każdym hoście; wpuszczaj panel tylko tam, gdzie ma zarządzać.
5. Rób kopię maszyny panelu i zachowaj **klucz odzyskiwania dysku**. Przy podejrzeniu przejęcia: wyłącz panel, usuń hosty w Infrastrukturze (albo ręcznie linię klucza panelu na hostach), sprawdź `adminupdater audit verify` i dziennik audytu w SIEM.
6. Nie wyłączaj automatycznej aktualizacji (nie zostawiaj „Wstrzymaj wszystko”) i zatwierdzaj nowe wersje bramki po przeczytaniu zmian.

**Zobacz też:** [Konta, role i logowanie](PL-Konta-role-i-logowanie.md) · [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md) · [Powiadomienia i raport okresowy](PL-Powiadomienia.md)

---
[Spis treści](PL-Start.md)
