# Historia zmian

Wymienione są tylko ostatnie wersje. Wydania: [Wydania](https://github.com/Kr1sCode/adminupdateros/releases).

## 0.9.22
**Monitorowanie**
- Wyłap oprogramowanie, które nigdy nie zostanie załatane: AdminUpdater oznacza teraz pakiety na maszynie z Linuksem, które nie mają źródła aktualizacji — `.deb` lub `.rpm` doinstalowany ręcznie albo pochodzący z repozytorium, które później zniknęło. Menedżer pakietów po cichu pomija je przy każdej aktualizacji, więc podatna wersja może tam tkwić niezauważona; teraz każda taka maszyna pojawia się w „Wymaga uwagi" z dokładną listą, a Ty decydujesz (dograj repozytorium, podmień na utrzymywany pakiet albo zaakceptuj ryzyko). Pakiety świadomie wstrzymane też są pokazane, osobno, jako zamierzony stan. Domyślnie włączone, per maszyna, dla kontenerów i maszyn wirtualnych z Linuksem.

## 0.9.21
**Monitorowanie**
- Oś czasu wydajności aktualizacji przeniosła się na maszynę, której dotyczy: wejdź w maszynę → „Historia zdarzeń", a pod listą zdarzeń masz teraz wykres procesora / pamięci / dysku dla każdej aktualizacji kontenera, z rozwijanym wyborem przebiegu. Osobnej pozycji „Historia zdarzeń" w menu głównym już nie ma — wydajność maszyny jest tam, gdzie reszta jej danych. Wykres dopasowuje się do motywu panelu (ciemny przy ciemnym), a eksport PNG/PDF pozostaje jasny, żeby ładnie wyszedł na wydruku w raporcie.

## 0.9.20
**Monitorowanie**
- Wysyłka dziennika do zewnętrznego kolektora / SIEM: AdminUpdater może teraz przekazywać swoją aktywność do Wazuha, OpenObserve albo zwykłego serwera syslog. Dwa strumienie, każdy włączany osobno — zdarzenia operacyjne (wyniki aktualizacji, brak pamięci, zapełnienie dysku, pominięte okna, nowo wykryte maszyny, aktualizacje hosta) oraz dziennik audytu (kto, co i kiedy). Wiadomości to standardowy syslog (RFC 5424) z treścią JSON, przez UDP, TCP lub TLS, więc SIEM rozpoznaje je od razu. Adres odbiorcy ustawisz w Ustawienia → SIEM / dziennik zewnętrzny, z przyciskiem „Testuj" i filtrem minimalnej ważności, żeby duża flota wysyłała tylko to, co istotne; zdarzenia nie zawierają sekretów. Zastępuje to dawne pole „dziennik audytu → syslog" (dotychczasowe ustawienia działają dalej).

## 0.9.19
**Monitorowanie**
- Nowa zakładka „Historia zdarzeń”: po każdej aktualizacji kontenera LXC AdminUpdater pokazuje, jak bardzo obciążyła ona maszynę — wykres procesora, pamięci i dysku od chwili przed migawką aż po test działania, ze znacznikami poszczególnych etapów (migawka, aktualizacja, test). Widać na nim np. skok zużycia pamięci albo długie zapisy na dysk podczas instalacji poprawek, co ułatwia wyłapanie maszyny, która „ledwo daje radę”. Panel trzyma ostatnie 10 przebiegów każdej maszyny, a wykres można pobrać jako PNG lub PDF (np. do raportu). Odczyt jest host-side, więc nic nie uruchamia się w kontenerze.

**Aktualizacje**
- Rozpoznawanie braku dostępu do repozytoriów: jeśli maszyna nie może pobrać list pakietów (brak internetu/DNS, padnięte lustro), aktualizacja kończy się teraz czytelnym „brak dostępu do repozytoriów / internetu — aktualizacja wstrzymana” zamiast mylącego błędu. Co ważne, sama aktualizacja w ogóle nie rusza (nic nie jest instalowane ani cofane), więc nie obciąża maszyny po próżnicy. Dotyczy apt/dnf/zypper/apk na Linuksie oraz Windows Update.

## 0.9.18
**Proxmox / LXC**
- Nowe pilnowanie zapełnienia dysku w kontenerach LXC: AdminUpdater sprawdza, jak bardzo zapełniony jest główny system plików kontenera, i ostrzega w „Wymaga uwagi”, zanim się zapełni — przy 90% (pilniej przy 95%). Dzięki temu powoli rosnący dysk (logi, puchnąca baza, aplikacja pisząca więcej niż trzeba) jest wychwycony, zanim zablokuje usługi albo aktualizację. Odczyt jest host-side z API Proxmoksa, więc nic nie uruchamia się w kontenerze. Włączone domyślnie dla każdego LXC, można wyłączyć per maszyna w jej ustawieniach.

## 0.9.17
**Proxmox / LXC**
- Nowe wykrywanie braku pamięci (OOM) w kontenerach LXC: po aktualizacji i na bieżąco między aktualizacjami AdminUpdater sprawdza, czy jądro nie zabija procesów w kontenerze z braku pamięci — np. po wadliwej aktualizacji aplikacji, która zaczęła przeciekać (typowa przyczyna usługi, która co jakiś czas pada). Taka sytuacja pojawia się w „Wymaga uwagi” z krótką podpowiedzią (podnieś limit RAM albo poszukaj wycieku). Włączone domyślnie dla każdego LXC, można wyłączyć per maszyna w jej ustawieniach.

**Wygląd**
- Poprawki układu na szerokich monitorach (2K/4K) i przy powiększonej czcionce („Aaa”): karty „Moje konto” i „Sesje” wypełniają całą szerokość, przyciski dni tygodnia w harmonogramie zawijają się zamiast wychodzić na sąsiedni panel, a lista maszyn sięga do stopki niezależnie od skali. Dodatkowo w ustawieniach żadna karta nie rozcina się między kolumnami.

## 0.9.16
**Ustawienia**
- Nowa „Historia zmian” (pod Ustawieniami): każdy zapis ustawień — globalnych, powiadomień i zasad logowania — jest zapisywany: co, kto i kiedy, z możliwością przywrócenia do wybranego punktu w czasie jednym kliknięciem. Samo przywrócenie też trafia do historii i jest odwracalne. Host logowania Proxmoksa (z odciskiem certyfikatu) i hasło SMTP są celowo poza historią i przywracaniem.

## 0.9.15
**Czas / NTP (nowość)**
- Można teraz ustawić serwer czasu (NTP) i strefę czasową — przy instalacji, w konsoli maszyny (Sieć → Czas / NTP) i w panelu (Ustawienia → Czas / NTP). Poprawny zegar jest potrzebny do TOTP i certyfikatu. W sieci bez dostępu do publicznej puli NTP podaj własny serwer; domyślnie zostaje automatyczny (DHCP / pula).

**Panel**
- Pasek górny i stopka (www.krzysztofgawkowski.pl) są teraz na stałe — przewija się tylko obszar treści — więc stopka nie ucieka już na dół długiej strony i jest zawsze widoczna, także przy powiększonej skali interfejsu.

## 0.9.14
**Panel**
- Panel wypełnia teraz całą szerokość ekranu (także na szerokich monitorach i 4K), zamiast trzymać się lewej krawędzi; karty układają się responsywnie od telefonu po 4K.
- Nowa kontrolka „A− / A+” na górnym pasku zmienia wielkość całego interfejsu (zapamiętana przy koncie; dwuklik przywraca domyślną).
- Pulpit można teraz układać samemu: „Edytuj układ” pozwala przeciągać widgety, rozciągać je na szerszą lub węższą kolumnę i chować niepotrzebne; „Domyślny” przywraca pierwotny układ. Układ i wielkość interfejsu są zapisane przy koncie i wędrują z Tobą na każde urządzenie.
- Pole logowania nie miga już „root@pam” przy odświeżeniu strony.

## 0.9.13
**Goście Windows na Hyper-V**
- Dodano obsługę Windows LAPS: maszynę Windows można teraz obsługiwać kontem, którego hasłem zarządza LAPS w Active Directory, zamiast stałego hasła zapisanego na hoście — bramka odczytuje aktualne hasło w chwili zadania, więc rotacja hasła przez LAPS nie odcina dostępu. Wybierasz to w oknie „Dostęp do gościa” na stronie maszyny (albo jako domyślne dla hosta).
- LAPS można czytać dedykowanym kontem czytającym w AD (zalecane — host Hyper-V nie potrzebuje wtedy dodatkowych uprawnień) albo uprawnieniami samego hosta. Dotychczasowa metoda ze stałym hasłem działa dalej bez zmian. Żadne hasło gościa nie jest przechowywane.
- Wymaga Windows LAPS (Windows Server 2019 lub nowszy) i jego modułu na hoście.

## 0.9.12
**Panel**
- Potwierdzenie zapisu albo błąd miga teraz na pasku stopki na całą szerokość (zielono przy zapisie, czerwono przy błędzie), zamiast łatwego do przeoczenia komunikatu w rogu.
- Maszyna, której poprawki się zainstalowały i zostały, a nie przeszedł tylko test działania po aktualizacji, jest pokazywana na pomarańczowo jako „Aktualne · sprawdź HC”, a nie jako czerwony problem — aktualizacja się udała, trzeba tylko zajrzeć w test działania. Maszyna wycofana albo taka, gdzie padła sama aktualizacja, dalej jest problemem.
- Etykieta systemu znów pokazuje „Windows”, bez dopisku „· kontroler domeny” (sama ochrona kontrolera domeny bez zmian).

## 0.9.11
**Hyper-V**
- Wyłączona maszyna jest włączana na czas aktualizacji, gdy host na to pozwala („Włączanie wyłączonych maszyn”), a ustawienie maszyny „Gdy maszyna jest wyłączona” tego wymaga. W trybie *włącz, zaktualizuj, wyłącz* po aktualizacji jest z powrotem wyłączana, także gdy aktualizacja się nie uda. Maszyna Windows nigdy nie jest wyłączana na twardo.
- Goście Windows mają przed aktualizacją sprawdzane wolne miejsce na dysku, tak jak goście Linux.
- Limit punktów kontrolnych przyjmuje ten sam zakres co panel (do 1000; sam Hyper-V trzyma najwyżej 50 punktów na maszynę).
- Aktualizacja hosta, restart hosta i powiadomienia nie są oferowane dla hostów Hyper-V (nie są tam obsługiwane).

**Panel**
- Usuwanie migawek jest dostępne tylko dla administratora.
- Zaawansowane ustawienia hosta są takie same dla Proxmoksa i Hyper-V; rezerwa pamięci hosta przy tymczasowym zwiększeniu RAM działa teraz także na Proxmoksie.
- Uzupełnione brakujące komunikaty po angielsku.

**Bezpieczeństwo**
- Zapora urządzenia otwiera tylko port 443.
- Instalator nigdy nie przekazuje hasła administratora w linii poleceń.
- Bramka Hyper-V 0.2.13, bramka Proxmox 0.3.8.

## 0.9.10
**Goście Linux**
- Goście Debian i Ubuntu na Hyper-V dostają także nowe jądro; wcześniej aktualizacja zostawiała pakiety jądra i wciąż było widać tyle samo aktualizacji do zrobienia.
- Nowy wybór dla maszyny **Poprawki Linux**: *pełne* (także nowe jądro, zwykle z restartem) albo *bez nowego jądra*. Dostępny w polityce maszyny i w zmianie hurtowej.
- Więcej rozpoznawanych dystrybucji, pokazywanych z nazwy: Red Hat, Rocky Linux, AlmaLinux, Oracle Linux, Amazon Linux, SUSE / openSUSE i pochodne Debiana.

**Windows**
- Kontroler domeny jest oznaczony na liście Maszyny i na swojej stronie.
- Bramka Hyper-V 0.2.12, bramka Proxmox 0.3.7.

## 0.9.9
**Hyper-V**
- Gość Linux bez usług integracji Hyper-V dostaje przed aktualizacją zwykły punkt kontrolny (Standard), gdy spójny (Production) jest niemożliwy. Nie trzeba niczego instalować w gościu ani zmieniać ustawień hosta. Kto tego nie chce, ustawia w hoście „Punkt kontrolny Standard” na `never`.
- Taki gość jest pokazywany jako Linux, a nie Windows.

**Aktualizacja systemu**
- Urządzenie instaluje nową wersję dopiero wtedy, gdy wszystkie jej pliki są już do pobrania; wcześniej mogło trafić na niedokończone wydanie i czekać kilka godzin na ponowienie.
- Bramka Hyper-V 0.2.11.

## 0.9.8
**Poprawki**
- Hyper-V: ustawienie dostępu do gościa Linux kontem i hasłem działa (w 0.9.7 kończyło się błędem „gość nie przyjął klucza bramki”).
- Hyper-V: przycisk **Testuj** i sprawdzanie aktualizacji gości Linux znów działają (w 0.9.7 kończyły się błędem).
- Gdy klucz hosta nie zapisze się w gościu, panel mówi to wprost.
- Bramka Hyper-V 0.2.10 (instaluje się sama na hostach z automatyczną aktualizacją bramki).

## 0.9.7
**Hyper-V: goście Linux bez wysiłku**
- Dostęp do gościa Linux ustawiasz kontem i hasłem: host loguje się raz, sprawdza, że to właściwa maszyna, dodaje swój klucz i dalej używa tylko klucza. Hasło nie jest nigdzie zapisywane. Nie trzeba niczego wklejać w gościu.
- Usługi integracji Hyper-V (`hyperv-daemons`) w gościu Linux nie są już wymagane: adres jest wykrywany w sieci hosta albo wpisywany w panelu, a każde połączenie sprawdza tożsamość maszyny.
- Kilka maszyn Linux naraz: zaznacz je na liście Maszyny i ustaw dostęp jednym kontem.
- Ponowne ustawienie dostępu usuwa z gościa poprzedni klucz hosta.

**Poprawki**
- Przycisk **Testuj** dla gościa Linux na Hyper-V nie zawiesza się już na hostach Windows Server.
- Bramka Hyper-V 0.2.9 (instaluje się sama na hostach z automatyczną aktualizacją bramki).

## 0.9.6
**Bezpieczeństwo**
- Hosty odrzucają starszą bramkę, gdy przyjęły już nowszą; wpis klucza Windows zostawia więcej miejsca na ustawienia hosta. **Uruchom jeszcze raz skrypt hosta na każdym hoście** (Infrastruktura → **Ustawienia…** przy hoście → Zapisz na hoście → skrypt), aby włączyć tę ochronę; ustawienia hosta zostają bez zmian.
- Hyper-V: klucz SSH gościa Linux można ustawić z panelu tylko dla maszyny, którą sam Hyper-V zgłasza jako Linux, pod jej własnym adresem; poświadczeń zapisanych na hoście panel nigdy nie zastępuje.
- Panel pokazuje wartości zgłaszane przez hosty wyłącznie jako tekst; przywracana kopia ustawień jest sprawdzana tak jak hosty dodawane ręcznie; folder kolektora Veeam jest zabezpieczany przed zapisaniem kolektora.
- Konsola maszyny zostaje zablokowana, gdy nie da się odczytać listy kont; wyłączenie SSH awaryjnego kończy też otwarte sesje.

**Poprawki**
- Goście Debian i Ubuntu dostają też nowe pakiety jądra (dotąd były wstrzymywane, a aktualizacja nadal wisiała jako oczekująca).
- Maszyna uruchomiona tylko na czas aktualizacji jest potem poprawnie zamykana, a nie zatrzymywana.
- Blokada migawki nie jest zdejmowana, gdy Proxmox wciąż usuwa migawkę.
- Nieczytelny plik konfiguracji zatrzymuje planer z błędem, zamiast zostać zastąpiony ustawieniami domyślnymi.
- Jeden host z nietypową odpowiedzią nie zatrzymuje już planowania dla pozostałych.
- Aktualizacje systemu instaluje tylko własna aktualizacja panelu albo konsola, zawsze ze sprawdzeniem integralności; druga, niesprawdzana droga, która mogła je instalować w nocy, jest wyłączona.
- Sekcja NIS2 raportu PDF podaje to, co jest faktycznie ustawione (migawki, powrót, testy działania, TOTP).
- Bramki: Proxmox 0.3.6, Hyper-V 0.2.8 (instalują się same na hostach z automatyczną aktualizacją bramki).

**Licencja i dokumentacja**
- Warunki licencji 2.2, także po polsku; instalator zapisuje zaakceptowaną wersję, a Ustawienia → Licencja jednorazowo proszą administratora o akceptację nowych warunków.
- Każde wydanie wymienia swoje składniki (SBOM, SOURCES.txt) z pisemną ofertą udostępnienia źródeł GPL/LGPL.
- Nowe: połączenia wychodzące i zasady zgłaszania podatności na stronie Bezpieczeństwo; aktualizacje bezpieczeństwa co najmniej do 31 grudnia 2031.

## 0.9.5
- Kontrolery domeny na Hyper-V: po restarcie aktualizacji test działania czeka na SYSVOL i NETLOGON do 15 minut (po aktualizacji zbiorczej pojawiają się później), zamiast zgłaszać ich brak po 3 minutach.
- Bramka Hyper-V 0.2.7 (instaluje się sama na hostach z automatyczną aktualizacją bramki).

## 0.9.4
- Hosty Hyper-V: po uruchomieniu skryptu hosta z 0.9.2 lub nowszej panel sam łączy się ponownie; dotąd mógł tracić kontakt jeszcze przez kilka godzin, a sam panel w tym czasie zwalniał.
- Usuwanie hosta Hyper-V, który nie odpowiada, wskazuje właściwy plik klucza w Windows.

## 0.9.3
- **Poprawka do 0.9.2**: po uruchomieniu skryptu hosta Hyper-V z 0.9.2 host nie odczytywał swoich ustawień („host ma jeszcze stare ograniczenie maszyn”, automatyczne aktualizacje bramki wyłączone). Uruchom skrypt hosta jeszcze raz z 0.9.3 (Infrastruktura → **Ustawienia…** → Zapisz na hoście → skrypt). Wcześniejsze ustawienia wrócą same.

## 0.9.2
- **Hosty Hyper-V tracące kontakt co kilka minut** („brak odpowiedzi”, kod wyjścia 255): naprawione. Uruchom jeszcze raz skrypt hosta na każdym hoście Hyper-V: Infrastruktura → **Ustawienia…** przy hoście → Zapisz na hoście → skrypt, wklejony w PowerShellu jako administrator. Ustawienia hosta zostają bez zmian.
- Odrzucony klucz Hyper-V wskazuje teraz Infrastruktura → Ustawienia zaawansowane dla ograniczenia adresu.
- Bramka Hyper-V 0.2.6.
