# Historia zmian

**Numery wersji zaczynają się od `0.` od 0.3.5.1** (przed 1.0). Wcześniejsze wydania przenumerowano: 3.0.0 → 0.3.0.0, 3.0.1 → 0.3.0.1, 3.1.0 → 0.3.1.0, 3.1.1 → 0.3.1.1, 3.4.2 → 0.3.4.2, 3.4.3 → 0.3.4.3, 3.5.0 → 0.3.5.0.

Pełne opisy i obrazy: [Wydania](https://github.com/Kr1sCode/adminupdateros/releases). Od 0.4.0 wydania to obrazy systemu AdminUpdaterOS (jeden numer wersji dla systemu i panelu, sumy kontrolne podpisane OpenPGP); urządzenie instaluje tylko podpisane obrazy. Wcześniejsze wydania (0.4.0.4 i starsze) były paczkami panelu podpisanymi Ed25519.

## 0.7.4 — 2026-12-19
- **Panel dostarczany w postaci skompilowanej**: obraz urządzenia nie zawiera już panelu w czytelnej postaci. Działanie bez zmian; cały zestaw testów przy każdej zmianie biegnie też na skompilowanym panelu.
- **Dokumentacja** przebudowana: 17 par stron EN/PL w pięciu kategoriach (Start, Codzienna praca, Administracja, Bezpieczeństwo i zgodność, Pomoc), krótsze strony, aktualne dla tej wersji. Strona Dokumentacja w panelu odsyła do nich i zachowuje offline „Pierwsze kroki” i „Rozwiązywanie problemów”.

## 0.7.3.1 — 2026-12-19
- **Raport okresowy (PDF)** — Ustawienia → Powiadomienia → Raport okresowy: co zaktualizowano (per maszyna i pierścień), co się nie udało albo zostało odłożone i dlaczego, oczekujące poprawki bezpieczeństwa, logowania i łańcuch dziennika audytu oraz dowody do NIS2 art. 21. **Pobierz teraz** za wybrany okres (poprzedni/bieżący miesiąc, poprzedni tydzień, ostatnie 7/30 dni) albo **wysyłka e-mailem** co miesiąc lub co tydzień w wybrany dzień i o wybranej godzinie, do własnych odbiorców, z nazwą firmy lub klienta, po polsku albo po angielsku. Generowany w appliance (reportlab i czcionki DejaVu są teraz w obrazie).
- **Powiadomienia** przeniesione w menu pod Ustawienia.
- **Wymaga uwagi** przeniesione z Pulpitu do **Zdarzeń** (licznik w menu też); lista ostatnich zdarzeń zniknęła z Pulpitu — wszystko jest w Zdarzeniach.
- **Zdarzenia**: filtry po wyniku, węźle i zakresie dat, „Wyczyść filtry”, wybór kolumn i zmiana ich szerokości, wyraźniejszy przycisk eksportu CSV.

## 0.7.3 — 2026-12-18
- **Poprawki bezpieczeństwa wśród oczekujących aktualizacji** (offline — bez bazy CVE, nic nie wychodzi z appliance). Debian i Ubuntu: po źródle pakietu (*-security); Windows: po tytułach aktualizacji (definicje Defendera liczone osobno). Alpine, Arch i Fedora/RHEL nie oznaczają poprawek bezpieczeństwa na swoich listach: pokazywane jako nieznane, nigdy zgadywane. Aktualizacje jądra są oznaczone (wymagają restartu).
- Maszyny: liczba poprawek bezpieczeństwa i znacznik jądra w kolumnie Oczekujące, filtr **Bezpieczeństwo**; strona maszyny pokazuje poprawki bezpieczeństwa na górze listy. Pulpit: liczba poprawek bezpieczeństwa na kaflu Oczekujące; „Wymaga uwagi” pokazuje maszyny tylko monitorowane z poprawkami bezpieczeństwa i maszyny, których najbliższa aktualizacja jest za ponad 7 dni.

## 0.7.2 — 2026-12-18
- **Pierścienie aktualizacji: Test → Pilot → Produkcja.** Polityka każdej maszyny (także zmiana grupowa) ma pierścień; domyślnie Produkcja, więc nic się nie zmienia, dopóki nie przypiszesz maszyn do Testu albo Pilota. Zaplanowana aktualizacja w wyższym pierścieniu czeka, aż maszyna z niższego pierścienia zostanie zaktualizowana pomyślnie co najmniej N godzin wcześniej (Ustawienia → „Opóźnienie między pierścieniami”, domyślnie 24 h; sukces musi być z ostatnich 7 dni). Nieudana aktualizacja w niższym pierścieniu wstrzymuje wyższe, dopóki nie przyjmiesz jej do wiadomości. „Aktualizuj teraz” nigdy nie czeka. Wstrzymane maszyny mają znacznik „czeka na pierścień” z powodem, są w „Wymaga uwagi” i trafiają do dziennika najwyżej co 6 godzin.

## 0.7.1 — 2026-12-18
- **Kreator pierwszych kroków** rozbudowany: na appliance sprawdzenie sieci i zegara (DNS, HTTPS do GitHuba, synchronizacja czasu) ze wskazówką, gdzie w konsoli ustawić DNS; **pierwsza aktualizacja testowa** jednej maszyny prosto z kreatora (migawka przed, test działania po), śledzona na stronie aż do końca; **powiadomienia** z e-mailem testowym; pasek postępu („4 z 6 kroków”) i **autotest** na końcu: „wszystko działa” albo lista tego, co zostało, razem z krytycznymi pozycjami z „Wymaga uwagi”. Kroki są odczytywane z danych panelu, więc kreator można przerwać i wrócić.
- Pulpit pokazuje administratorowi **„Pierwsze kroki: N z 5”**, dopóki kreator nie zostanie zakończony albo ukryty.

## 0.7.0 — 2026-12-18
- **Wymaga uwagi** na górze Pulpitu: jedna lista tego, co wymaga człowieka — nieudane przebiegi, maszyny bez udanej aktualizacji od 30 dni, nieudane sprawdzenia, brak QEMU Guest Agenta, wyłączone maszyny z harmonogramem, brak świeżej kopii, hosty ze zmienionym kluczem albo odrzuconym kluczem panelu, źródła Veeama, które przestały odpowiadać, wycofana aktualizacja panelu, nieustawione e-maile, licencja. Przy każdej pozycji: **Otwórz**, **Przyjąłem do wiadomości** (nieudany przebieg), **Sprawdź ponownie**, **Zignoruj 7 dni** (zapisywane w audycie; ukryte pozycje wracają jednym kliknięciem).
- **Spokojniejszy dziennik techniczny**: powtórzenia zwijane do jednej linii na godzinę z licznikiem (nigdy wyniki różnych maszyn ani działania administratorów); problemy z połączeniem i skanem zapisywane, gdy się zaczynają i gdy mijają; domyślny widok pokazuje błędy, ostrzeżenia i audyt.
- Inwentarz: skan, który widzi maszyny, ale nie widzi kopii (zadanie kopii całego klastra, wolne listowanie PBS), nie jest już odrzucany co minutę — zostają ostatnie znane dane o kopiach.

## 0.6.0 — 2026-12-18
- **Strona Dokumentacja**: krótki opis i odnośniki do każdego rozdziału tej dokumentacji na GitHubie; „Pierwsze kroki” i „Rozwiązywanie problemów” zostają w panelu dla maszyn bez internetu.
- **Zgłoś błąd** (Dziennik techniczny): otwiera nowe zgłoszenie na GitHubie z wpisaną wersją panelu i kopiuje fragment dziennika z zamaskowanymi adresami IP, nazwami hostów, kontami, domenami i e-mailami. Panel niczego nie wysyła; zgłoszenie przeglądasz i wysyłasz ze swojego konta GitHub.
- Instalator i konsola: adres strony autora po prawej stronie górnego paska.

## 0.5.9 — 2026-12-18
- **Skrypt bramki Veeam**: wklejany raz do PowerShella jako Administrator na serwerze VBR. Instaluje serwer OpenSSH, jeśli go nie ma, otwiera port 22 tylko dla adresu panelu, zapisuje skrypt odczytu i jeden ograniczony wpis klucza (tylko odczyt, bez powłoki, tylko z panelu), przy każdym kroku pisze OK albo powód błędu, robi próbny odczyt zadań i pokazuje odcisk klucza hosta. Panel sam wykrywa swój adres z trasy do serwera VBR.
- Instalator i konsola: czarno-szare z zielonym zaznaczeniem zamiast niebieskiego.
- Dziennik techniczny: karta Retencja o połowę węższa.

## 0.5.8 — 2026-12-18
- **Puste grupy hostów są ukryte.** Appliance, który zarządza tylko Hyper-V, nie pokazuje już pustej grupy „AdminUpdaterOS” w przełączniku hostów; pierwszy host dowolnej platformy przejmuje pustą grupę domyślną świeżej instalacji.

## 0.5.7 — 2026-12-18
- **Administratora zakłada się tylko w instalatorze**: konto, hasło i TOTP (kod QR na ekranie, kod z aplikacji jest sprawdzany). Nie da się tego pominąć, a panel nie ma już strony pierwszego uruchomienia w przeglądarce.
- **Tylko angielski** w instalatorze i na konsoli (czcionka konsoli w Hyper-V nie ma polskich liter).
- Instalator i konsola odrzucają adres sieci i adres rozgłoszeniowy podsieci (np. .39 w /29).

## 0.5.6 — 2026-12-18
- **Hyper-V: pierwszy start już nie wisi** na „Preparing the encrypted data disk”. Obraz startowy zawiera teraz sterowniki Hyper-V (magistrala VM, dysk SCSI, sieć, klawiatura), więc system widzi własny dysk. Sprawdzone od instalacji do startu na Hyper-V (2. generacja, TPM włączony, Secure Boot wyłączony). Maszyna bez TPM dostaje czytelny komunikat zamiast samego kursora.

## 0.5.5 — 2026-12-18
- **Hyper-V: Secure Boot wyłączony, TPM włączony.** Obraz jest podpisany własnym kluczem Secure Boot projektu, który szablony Microsoftu w Hyper-V odrzucają („The image's hash and certificate are not allowed”). Instalator mówi o tym na pierwszym ekranie i zatrzymuje się, gdy maszyna nie ma TPM 2.0 (bez niego zainstalowany system nie wystartuje). Zob. [AdminUpdaterOS](PL-AdminUpdaterOS.md) i [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md).
- **Instalator**: domyślnie po angielsku; czcionka konsoli ładowana ponownie po starcie sterownika ekranu (w Hyper-V rozjeżdżały się polskie znaki).
- **Pomoc w panelu** przepisana dla 0.5.x: kopie zapasowe (Veeam), powiadomienia e-mail, dziennik techniczny, automatyczna aktualizacja panelu, grupy według klastra, kreator dodawania hosta.
- Wycofana automatyczna aktualizacja wysyła alert e-mail; usunięte resztki (pole odbiorców per host, okno nowej lokalizacji).

## 0.5.4 — 2026-12-18
- **E-maile wysyła sam panel** przez serwer SMTP ustawiony w panelu (serwer, port, STARTTLS / SSL-TLS / bez szyfrowania, login, nadawca, odbiorcy), z wyborem, co i kiedy wysyłać, oraz **Wyślij test**. Hosty nie wysyłają już poczty. Nowe alerty: utrata i powrót hosta, aktualizacja samego panelu. Zob. [Powiadomienia](PL-Powiadomienia.md).
- **Dziennik techniczny** to osobna strona (Ustawienia → Dziennik): wyszukiwanie po słowach albo `/wyrażeniu/`, poziom, daty, eksport, retencja w dniach i MB, przycinanie raz dziennie. Zob. [Dziennik techniczny](PL-Dziennik-techniczny.md).
- Tabele maszyn i hostów: **wybór kolumn (☰)** i zmiana szerokości przeciąganiem; lista maszyn sięga do stopki. Strona Hosty Proxmox pokazuje wszystkie hosty naraz; Hosty Hyper-V są zawsze w menu.
- Grupy wszędzie pod nazwą klastra albo hosta; maszyna z panelem ma plakietkę **appliance** (bez ostrzeżenia o braku agenta); klucz SSH panelu przeniesiony do zwiniętej sekcji zaawansowanej; przejrzystsze Ustawienia; kafelek „Następny termin” otwiera tę maszynę.
- Nieudana migawka „snapshot feature is not available” dostaje podpowiedź: punkt montowania katalogu hosta albo magazyn bez migawek ([Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)); Ustawienia → Wersja: stan „restart” sprzed ostatniego uruchomienia nie kręci się już bez końca.
- Poprawki: samoaktualizacja nigdy nie instaluje ponownie wycofanej wersji i restartuje tylko, gdy nie trwa żadna partia; host dołącza do grupy klastra tylko zaraz po dodaniu i tylko, jeśli ten klaster ma go na liście; e-maile wychodzą w tle (martwy serwer SMTP nie wstrzymuje zadań); alert o utracie hosta raz na awarię; Veeam: jednodniowe harmonogramy przez PowerShell, ręczne dopasowania używane przy sprawdzeniu na żywo, „wszystko w lokalizacji” ograniczone do grup zadania.

## 0.5.3 — 2026-12-18
- **Lokalizacji nie ma czym zarządzać**: kreator dodawania hosta pyta tylko o adres i sposób wejścia; hosty są grupowane według klastra Proxmoksa automatycznie i pokazywane pod nazwą klastra (albo hosta). Zob. [Infrastruktura: hosty i grupy](PL-Infrastruktura-hosty-i-lokalizacje.md).

## 0.5.2 — 2026-12-18
- **Jeden ciemny wygląd**; szablony kolorów i przełącznik jasny / ciemny / systemowy zniknęły; strony logowania i konfiguracji wyglądają tak samo.
- Dodanie hosta: dwa sposoby na wierzchu — **pobierz i wklej skrypt na hoście** (zalecane; host nie musi widzieć panelu) albo login i hasło roota; krótka komenda pobierająca skrypt z panelu przeniesiona do „Inne sposoby”; sposoby widać od razu, a klucz hosta panel pobiera sam i potwierdzasz go raz.
- „Pobierz klucz hosta” pokazuje, że trwa łączenie (do 20 s), i zostawia błąd w kreatorze z tym, co sprawdzić.
- **Nowe maszyny trafiają od razu do harmonogramu** domyślnie (Ustawienia i każdy host mogą nadal mówić „tylko monitoruj”).
- Kolumna Oczekujące: sprawdzenie bez odpowiedzi jest ponawiane w ciągu godziny, a nie następnego dnia.

## 0.5.1 — 2026-12-18
- **AdminUpdaterOS aktualizuje się sam**: co godzinę sprawdza GitHuba, nową wersję od razu instaluje na drugą kopię A/B, restart robi w wolnej chwili (żadna partia na hostach, żaden termin 30 min naprzód / 15 min wstecz); „Wstrzymaj wszystko” to wstrzymuje. Przyciski instalacji i restartu zniknęły; Ustawienia → Wersja pokazuje stan. Zob. [Aktualizacja panelu](PL-Aktualizacja-panelu.md).

## 0.5.0 — 2026-12-18
- **Veeam przez PowerShell / SSH** — każda wersja, także Community Edition: jednorazowa komenda instalacyjna na serwerze VBR, osobny klucz SSH panelu, który może uruchomić tylko skrypt odczytu.
- Veeam REST sprawdzony z VBR 13.2: łańcuchy „po zadaniu”, maszyny zadań Proxmoksa czytane z ich kopii, obiekty Hyper-V dopasowywane po VMId, harmonogramy „co N dni”, wystarcza rola Backup Viewer; „License restrictions apply” z Community Edition dostaje jasny komunikat.

## 0.4.6 — 2026-12-17
- Poprawka: po wejściu w Ustawienia kliknięcie gdziekolwiek mogło przenosić z powrotem do Ustawień.

## 0.4.5 — 2026-12-17
- **Strona Kopie zapasowe — Veeam Backup & Replication** przez REST (VBR 12/13, rola Backup Viewer, przypięty certyfikat): zadania stają się oknami tygodnia (harmonogram, łańcuchy „po zadaniu”, inaczej nauka z historii; długość p90 + 10 min), dopasowanie maszyn (potwierdź / przypnij / nie nasza), zakres dla każdego zadania, sprawdzenie na żywo odkładające aktualizację, gdy Veeam pracuje na maszynie, dziennik komunikacji, okna Veeama na zielono na wykresie tygodnia. Zob. [Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md).
- Planer: **cały spodziewany przebieg** musi ominąć każde okno kopii i prace hosta; **kaskada jest domyślna**; maszyny znalezione w jednym skanowaniu nie dostają wspólnego terminu; kreator Pierwsze kroki układa harmonogram zaraz po „Zapisz wybór”.
- AdminUpdaterOS: aktualizacje systemu trafiają do historii maszyny z panelem, a jej kolumna Oczekujące pokazuje czekającą wersję.
- Kolumna Oczekujące mówi, dlaczego stan jest nieznany.
- Ustawienia → Wersja: instalacja nowej wersji systemu z panelu (do 0.5.0; od 0.5.1 automatycznie).

## 0.4.4 — 2026-12-17
- **Bez białej listy hosta**: nowy host pozwala panelowi sięgnąć do wszystkich swoich maszyn; o tym, które są aktualizowane, decydujesz tylko w panelu. Starsze hosty pokazują jednorazowe „Zezwól na wszystkie maszyny…”. Zob. [Biała lista hosta (usunięta)](PL-Rozwiazywanie-problemow.md).
- Kreator **Pierwsze kroki** po pierwszym zalogowaniu (host, maszyny, okno serwisowe z ułożonym harmonogramem, licencja); „Uruchom kreator ponownie” w Ustawieniach.
- Dodanie hosta: jasne potwierdzenie „dodany i połączony”; host, który wymaga kodu TOTP, od razu kończy się jasnym komunikatem.
- Instalator: sieć (statyczna albo DHCP) i pierwszy administrator z TOTP jako kodem QR. Konsola: zablokowana hasłem administratora + TOTP (albo kluczem odzyskiwania dysku), wylogowanie po 5 minutach bezczynności; osobna pozycja „Serwery DNS”.
- Pierwszy start: partycja danych nie jest już zapisywana w całości (dużo szybciej na wolnych dyskach), z postępem na konsoli.
- Jeden numer wersji: panel w AdminUpdaterOS ma wersję systemu.

## 0.4.0 — 2026-12-17 (pierwsze wydanie AdminUpdaterOS)
- **[AdminUpdaterOS](PL-AdminUpdaterOS.md)**, zamknięta maszyna wirtualna dla Proxmox VE i Hyper-V z tym panelem, z własnymi wydaniami: [Kr1sCode/adminupdateros](https://github.com/Kr1sCode/adminupdateros/releases).
- **Tryb urządzenia**: panel nigdy nie instaluje własnych paczek — aktualizowany jest cały podpisany obraz systemu (A/B, samoczynny powrót).
- **[Licencja](PL-Licencja.md)**: za darmo dla 1 hosta i 5 maszyn; roczne licencje (Pro 5, Pro 20, Unlimited) sprawdzane offline.

## 0.4.0.4 — 2026-12-15 (utwardzenie Dockera)
- **W działającym kontenerze nie ma procesu root**: woluminy przygotowuje root, potem `setpriv` przełącza na `adminupdater` i dopiero wtedy startuje `tini` jako PID 1 (wcześniej PID 1 zostawał rootem z 5 uprawnieniami).
- Test obrazu z CI w labie: podpis cosign, utwardzony compose (tylko odczyt, `cap_drop: ALL`), HTTPS + odcisk w logu, pierwsze konto → kod aktywacji TOTP, dane po restarcie, zatrzymanie w 1 s, 6/6 procesów jako `adminupdater`.

## 0.4.0.3 — 2026-12-15 (Hyper-V, przetestowane na prawdziwym gościu Windows)
- **Naprawiony skrypt poświadczeń gości**: brak BOM UTF-8 → Windows PowerShell 5.1 nie umiał go przeczytać. Teraz z BOM, pilnuje test.
- **Skrypt instalacyjny hosta dostarcza `adminupdater-guestcred.ps1`** do `C:\ProgramData\AdminUpdater\` (kontrola SHA-256, tylko Administratorzy/SYSTEM), odświeżany przy każdym „Zatwierdź wersję”.
- **Wysyłka hasłem przez standardowe wejście** — bez limitu 32 767 znaków wiersza poleceń.
- Dokumentacja: rozdział [Hosty Hyper-V](PL-Hosty-Hyper-V.md) opisuje całą mechanikę.
- Lab na prawdziwym gościu Windows Server 2025: pełna aktualizacja z punktem kontrolnym, podniesieniem RAM w biegu, aktualizacją zbiorczą, restartem, testem działania i powrotem RAM — 10/10.

## 0.4.0.2 — 2026-12-15 (poprawki bezpieczeństwa logowania)
Po niezależnym przeglądzie zmian logowania z 0.4.0.1:
- **Pierwszy TOTP wymaga jednorazowego kodu aktywacji** oprócz hasła (od administratora przy tworzeniu/resecie konta, z instalatora, ze strony pierwszej konfiguracji albo `adminupdater user enroll NAZWA`; 72 h, jednorazowy) — samo hasło nie pozwala już przypiąć cudzego telefonu.
- Sekret TOTP w trakcie konfiguracji zostaje na serwerze; po aktywacji identyfikator sesji jest zmieniany.
- Sesja bez wymaganego TOTP może tylko go ustawić; wyzwania logowania są jednorazowe (3 próby kodu); krok hasła trafia do audytu.
- **Resetuj TOTP** i **Kod aktywacji** w Ustawienia → Konta; instalator podaje `https://` i kod aktywacji; panel przeładowuje się po pierwszej aktywacji.
- Aktualizacja: konto, które musi mieć TOTP, a go nie ma, potrzebuje `adminupdater user enroll NAZWA`.

## 0.4.0.1 — 2026-12-15 (MFA wymuszone)
- **Konta lokalne** (np. sama flota Hyper-V) mają TOTP **zawsze** — każda rola, niezależnie od zasad; pierwsze logowanie kończy się ustawieniem TOTP i 10 kodami odzyskiwania. Obowiązkowego TOTP nie da się wyłączyć, można go tylko przenieść na nowy telefon (albo administrator go zresetuje).
- **Konta Proxmoksa**: z TFA w Proxmoksie logują się nim; bez niego administratorzy i operatorzy muszą ustawić TOTP panelu (z kodami odzyskiwania), o który panel pyta po haśle Proxmoksa.
- Zasada „TOTP wymagany” jest **domyślnie włączona**; zmiany TOTP wymagają ponownego uwierzytelnienia.

## 0.4.0.0 — 2026-12-15 (utwardzona, NIS2)
Po dwóch niezależnych przeglądach bezpieczeństwa wszystkich części (panel, instalator, łańcuch dostaw, obie bramki) wszystkie znaleziska poprawione i przetestowane w laboratorium (klaster Proxmox + Windows Server 2025 z Hyper-V).
- **Najmniejsze uprawnienia**: panel działa jako zwykły użytkownik `adminupdater` z izolacją systemd; pomocnik z prawami roota tylko instaluje sprawdzone aktualizacje. Docker: bez roota, bez uprawnień jądra, system plików tylko do odczytu.
- **Łańcuch dostaw**: podpisany manifest wiąże wersję z paczką (bez cofania wersji); instalator sprawdza podpisy (bez obejścia) i buduje skrypt hosta z podpisanej paczki na hoście; podpisany `install.sh`; obraz Docker tylko z podpisanej paczki, z SBOM, pochodzeniem i podpisem cosign; przypięte akcje CI.
- **Dostęp**: logowanie tylko przez HTTPS (nowe instalacje z HTTPS od startu), nagłówki bezpieczeństwa, limit prób, którego nie da się wyzerować, drugi krok TFA Proxmoksa powiązany z kontem, zasada MFA także dla administratorów Proxmoksa, ponowne hasło przy zmianach TOTP i zasad.
- **Dziennik audytu** z łańcuchem SHA-256, bez przycinania, retencja 12–120 mies., wysyłka do syslog/SIEM (`adminupdater audit verify`).
- **Bramka Proxmoksa 0.3.3**: zamknięta lista zadań, prefiksy migawek pilnowane wszędzie, rotacja i odstęp migawek, ograniczone wyjście poleceń, włączanie maszyn tylko za zgodą hosta (`allow_power_on`), bez przekaźnika poczty, bezpieczna blokada restartu w klastrze, obowiązkowe `from=`, wydruk zmian ustawień przed zatwierdzeniem.
- **Bramka Hyper-V 0.2.1**: chroniony katalog roboczy i sprawdzanie skrótu przy starcie zadania (zamknięta ścieżka z lokalnego użytkownika do SYSTEM), dokładny `revoke`, powiązanie z GUID, punkty kontrolne Production, RAM na czas aktualizacji, test działania, aktualizacje w gościach Windows przez PowerShell Direct z poświadczeniami na hoście (nigdy w dziennikach).
- Nowy wbudowany rozdział **NIS2: środki i analiza ryzyka**.

## 0.3.5.1 — 2026-12-15
- Poprawka bezpieczeństwa: ponowne hasło na serwerze przy zasadach logowania, zaufaniu HTTPS/proxy i aktualizacji panelu; potwierdzenie certyfikatu hosta Proxmoksa przed przypięciem.

## 3.5.0 — 2026-12-15
- **Jeden model kont**: konta panelu i konta Proxmoksa (np. `root@pam`) obok siebie, każde z rolą — **Administrator**, **Operator**, **Tylko odczyt** — pilnowaną przez serwer. Ustawienia → **Konta**: moje konto, sesje, konta, zasady logowania.
- **Wylogowanie po bezczynności** (2–100 min, domyślnie 5) liczone na serwerze, z oknem odliczania minutę wcześniej; opcjonalnie **TOTP wymagany dla administratorów**.
- Aktualizacja sama zamienia dawny tryb logowania na konta — nikt nie traci dostępu.

## 3.4.3 — 2026-12-15
- Logo panelu jako ikona karty przeglądarki na każdej stronie; tytuł strony *AdminUpdater - Scheduled updates for a whole Proxmox and Hyper-V fleet*.

## 3.4.2 — 2026-12-15
- **Hosty Hyper-V (wersja wstępna)** obok Proxmoksa, przez wbudowany OpenSSH Windows Server, w tym samym modelu: zatwierdzona wersja bramki, biała lista na hoście, żadnych zapisanych haseł. Inwentarz, tagi z notatek maszyn, punkty kontrolne. Menu **Hosty Hyper-V**; Infrastruktura → **Dodaj host Hyper-V**.
- **Logowanie:** instalator LXC proponuje własne konto panelu (hasło ustawiane w instalatorze); TOTP z **10 jednorazowymi kodami odzyskiwania**; `adminupdater auth local|pve`.
- **Potwierdzanie błędu** — przestaje być problemem (opcjonalnie z wyłączeniem aktualizacji maszyny).
- Panel rozpoznaje **swój kontener i jego repliki** i aktualizuje się sam, osobno.
- Nowy **plan tygodnia**, biała lista **według tagu Proxmoksa**, wbudowana **dokumentacja** (PL/EN).

## 3.1.1 — 2026-12-14
- Cały panel **po polsku albo angielsku** (Ustawienia → Język), łącznie z komunikatami serwera i bramki.
- Harmonogram łatwo dostępny przy każdej maszynie; ostrzeżenie, gdy maszyny nie ma na białej liście hosta.

## 3.1.0 — 2026-12-14
- Utwardzenie bezpieczeństwa: sesje po stronie serwera, ponowne hasło przy zmianach kont, ochrona przed CSRF, wspólny limit logowań, przypięty certyfikat Proxmoksa, **podpisane wydania**.
- **Ustawienia → Połączenie**: zaufanie reverse proxy jednym kliknięciem albo własny **HTTPS self-signed** panelu.
- Bramka 2.9: bezpieczniejsze testy działania, brak wycofania przed jakąkolwiek zmianą, restart hosta jako ostatnie zadanie z blokadą w klastrze.

## 3.0.1 — 2026-12-13
- Długie aktualizacje Windows: koniec pętli ponownej instalacji, cierpliwe restarty (nigdy twarde wyłączenie), cierpliwy agent gościa.
- Kontrolery domeny nigdy nie są wycofywane automatycznie; test `auto` rozpoznaje rolę DC.
- Trwające zadania pokazują fazę i czas.

## 3.0.0 — 2026-12-13
- Pierwsze wydanie „tylko SSH”: jeden panel dla dowolnej liczby hostów i klastrów Proxmox, **nic nie jest instalowane na hostach**.
- Instalator LXC i obraz Docker; cztery sposoby wpuszczenia panelu na host; samoaktualizacja z automatycznym powrotem.

---
[Spis treści](PL-Start.md)
