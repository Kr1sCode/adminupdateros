# Umowa licencyjna

AdminUpdaterOS i panel AdminUpdater są udostępniane na poniższej licencji — **bezpłatnie do każdego zastosowania, także komercyjnego, dla 1 hosta i 5 maszyn**; większe floty: roczna licencja dla firm, zob. [Licencja i wersje](PL-Licencja.md). Ta wersja polska jest wiążąca dla klientów w Polsce; wersja angielska: [License](License.md).

Obraz zawiera też pakiety Debiana na ich własnych wolnych licencjach. Każde wydanie zawiera `SOURCES.txt` (każdy składnik i jego pakiet źródłowy), `SOURCE-OFFER.txt` (pisemną ofertę udostępnienia źródeł GPL/LGPL) i SBOM, a jego `build.json` wskazuje stan archiwum [snapshot.debian.org](https://snapshot.debian.org), z którego zostało zbudowane. Części układu obrazu pochodzą z ParticleOS — zob. [License-ParticleOS](License-ParticleOS.md).

Instalator zapisuje, którą wersję warunków zaakceptowano; po aktualizacji do wersji z nowymi warunkami panel prosi administratora o ich akceptację (Ustawienia → Licencja).

**Wcześniejsze wersje panelu** publikowane jako obrazy Docker (0.4.x i starsze) nie są już udostępniane ani wspierane; obowiązują je warunki, na których je opublikowano.

```
Licencja AdminUpdater
Wersja 2.2 — 21 grudnia 2026

Copyright (c) 2026 Kr1sCode (www.krzysztofgawkowski.pl)
Wszelkie prawa zastrzeżone, z wyjątkiem wyraźnie udzielonych poniżej.

------------------------------------------------------------------------
Streszczenie (niewiążące)
------------------------------------------------------------------------
AdminUpdater (dostarczany jako appliance AdminUpdaterOS) jest bezpłatny do
każdego zastosowania — prywatnego, domowego laboratorium, edukacji i
KOMERCYJNEGO — dla 1 hosta i 5 maszyn (wersja Free). Większe floty wymagają
rocznej licencji (Pro 5, Pro 20, Unlimited) dla jednej instalacji,
sprzedawanej wyłącznie przedsiębiorcom. Jedna instalacja może zarządzać
infrastrukturą wielu klientów dostawcy usług IT; limity planu liczą to
wszystko łącznie. Instalując lub używając oprogramowania, akceptujesz te
warunki; appliance zapisuje, którą wersję zaakceptowano. Oprogramowanie nie
jest otwartym oprogramowaniem: bez odsprzedaży, bez zmienionych kopii, bez
obchodzenia sprawdzania licencji i limitów. Aktualizacje bezpieczeństwa są
dostarczane co najmniej do 31 grudnia 2031. Autor nie odpowiada za szkody
wynikłe z instalacji lub używania, w granicach dopuszczonych przez prawo;
konsumenci zachowują swoje ustawowe uprawnienia. Wiążące warunki są poniżej;
wersja angielska jest publikowana w dokumentacji.

------------------------------------------------------------------------
Warunki
------------------------------------------------------------------------

1. Definicje.
   „Oprogramowanie” — AdminUpdater i obrazy appliance AdminUpdaterOS
   (instalacyjny obraz ISO, aktualizacje systemu) publikowane przez
   uprawnionego, programy, które Oprogramowanie wysyła na Twoje hosty lub
   na nich zapisuje, aby nimi sterować (bramki hostów, skrypty konfiguracji
   hostów i gości oraz kolektor Veeam), a także ich dokumentacja. „Ty” —
   osoba lub podmiot używający Oprogramowania. „Konsument” — osoba fizyczna
   używająca Oprogramowania w celu niezwiązanym bezpośrednio z jej
   działalnością gospodarczą lub zawodową. „Organizacja” — podmiot prawny
   wraz z podmiotami, które kontroluje lub które go kontrolują. „Dostawca
   Usług” — Organizacja świadcząca usługi IT na rzecz osób trzecich
   („Klientów”). „Instalacja” — jeden appliance AdminUpdaterOS,
   identyfikowany wyświetlanym przez niego kodem instalacji (Ustawienia →
   Licencja). „Host” — jeden węzeł Proxmox VE albo jeden host Hyper-V.
   „Maszyna” — maszyna wirtualna lub kontener z włączonym harmonogramem
   aktualizacji lub migawek albo aktualizowana lub migawkowana przez
   Oprogramowanie ręcznie. „Plik Licencji” — licencja wystawiona i podpisana
   przez uprawnionego dla jednej Instalacji. „Uprawniony” — Kr1sCode, autor
   Oprogramowania, dostępny przez www.krzysztofgawkowski.pl.

2. Akceptacja.
   Instalując, uruchamiając lub używając Oprogramowania — także przez
   zaznaczenie pola akceptacji w instalatorze albo akceptację warunków w
   panelu — zgadzasz się na te warunki. Instalacja zapisuje wersję
   zaakceptowanych warunków, sumę kontrolną ich tekstu, czas i osobę, która
   je zaakceptowała (Ustawienia → Licencja). Jeśli się nie zgadzasz, nie
   instaluj i nie używaj Oprogramowania. Akceptując w imieniu Organizacji,
   potwierdzasz, że jesteś do tego umocowany.

3. Wersja Free.
   Uprawniony udziela Ci nieodpłatnej, niewyłącznej, niezbywalnej licencji,
   bez ograniczenia terytorialnego, na czas nieoznaczony, na instalowanie i
   używanie Oprogramowania w dowolnym celu, także komercyjnym, z co najwyżej
   1 Hostem i 5 Maszynami na Instalację. Licencja obejmuje instalację
   Oprogramowania, jego uruchamianie oraz sporządzanie kopii do tego
   potrzebnych (w tym kopii zapasowych ustawień Instalacji). Wersja Free
   jest przeznaczona dla jednej Organizacji (a w przypadku Dostawcy Usług —
   dla infrastruktury jednego Klienta): zob. pkt 5 lit. e).

4. Licencja płatna.
   a) Używanie ponad limity z pkt 3 wymaga Pliku Licencji. Plik Licencji
      określa plan (Pro 5: 5 Hostów / 100 Maszyn; Pro 20: 20 Hostów / 500
      Maszyn; Unlimited: bez limitu), jest ważny przez wskazany w nim okres
      (zwykle rok) i dla jednej Instalacji, której kod wskazuje.
   b) W ramach planu i okresu Plik Licencji udziela Ci niewyłącznej,
      niezbywalnej licencji, bez ograniczenia terytorialnego, na używanie
      Oprogramowania w tej Instalacji w dowolnym celu, także komercyjnym, w
      zakresie opisanym w pkt 3.
   c) Pliki Licencji są sprzedawane wyłącznie przedsiębiorcom, do użytku
      związanego z ich działalnością. Cenę, płatność, fakturowanie,
      odnowienie i zwroty określa zamówienie albo odrębne warunki sprzedaży;
      w razie sprzeczności, w zakresie używania Oprogramowania pierwszeństwo
      mają niniejsze warunki.
   d) Dostawca Usług może używać jednej Instalacji do zarządzania
      infrastrukturą wielu Klientów. Hosty i Maszyny wszystkich Klientów
      liczą się łącznie do limitów planu; Dostawca Usług odpowiada za
      używanie przez swoich Klientów i informuje ich o tych warunkach, gdy
      mają styczność z Oprogramowaniem.
   e) Po wygaśnięciu Pliku Licencji Oprogramowanie działa jeszcze przez
      30-dniowy okres przejściowy, a następnie wraca do limitów z pkt 3.
      Żadne dane nie są usuwane.
   f) Gdy Instalacja zostaje zastąpiona (nowy appliance, ponowna
      instalacja, przywrócenie ustawień fabrycznych), uprawniony na wniosek
      wystawia ponownie Plik Licencji dla nowego kodu instalacji na
      pozostały okres.

5. Ograniczenia. Nie wolno Ci:
   a) sprzedawać, wynajmować, wydzierżawiać, sublicencjonować ani w inny
      sposób udostępniać Oprogramowania lub Pliku Licencji osobom trzecim
      jako własnego produktu, z wyjątkiem uruchamiania Oprogramowania w
      ramach usług IT świadczonych własnym klientom na Instalacjach
      licencjonowanych na tych warunkach;
   b) rozpowszechniać zmienionych kopii Oprogramowania ani usuwać lub
      zmieniać informacji o autorstwie, prawach autorskich lub licencji;
   c) obchodzić, wyłączać ani ingerować w sprawdzanie licencji, Plik
      Licencji, podpis obrazu systemu lub limity z pkt 3 i 4, ani pomagać w
      tym innym;
   d) dokonywać inżynierii wstecznej, dekompilacji ani deasemblacji
      Oprogramowania, z wyjątkiem zakresu, w jakim obowiązujące prawo
      wyraźnie na to zezwala mimo tego zakazu (w szczególności w celu
      uzyskania współdziałania — art. 75 ustawy o prawie autorskim i prawach
      pokrewnych, art. 6 dyrektywy 2009/24/WE);
   e) instalować kilku Instalacji obok siebie ani dzielić Hostów i Maszyn
      jednej Organizacji (lub jednego Klienta) między kilka Instalacji po
      to, aby zmieścić się w limitach wersji Free lub planu. Odrębne
      Instalacje, które nie służą obchodzeniu limitów — laboratorium
      testowe, zapas utrzymywany na wypadek awarii albo Instalacje różnych
      Klientów Dostawcy Usług — są dozwolone.
   Wolno udostępniać oficjalny link do pobrania oraz przechowywać kopie
   oficjalnego, niezmienionego obrazu ISO instalatora dla własnych
   Instalacji. Nic w tym punkcie nie ogranicza tego, na co licencje
   komponentów stron trzecich pozwalają w odniesieniu do tych komponentów
   (pkt 7).

6. Własność.
   Prawa autorskie i wszelkie inne prawa własności intelektualnej do
   Oprogramowania, jego dokumentacji, obrazów appliance, narzędzi
   licencyjnych i nazwy „AdminUpdater” należą wyłącznie do uprawnionego. Nie
   przechodzi na Ciebie żadna własność: otrzymujesz wyłącznie udzieloną tu
   licencję, a wszelkie prawa nieudzielone wyraźnie są zastrzeżone. Sugestie
   i zgłoszenia błędów, które przesyłasz, uprawniony może wykorzystywać
   swobodnie i bez zobowiązań.

7. Komponenty stron trzecich.
   Obraz appliance zawiera oprogramowanie stron trzecich (pakiety Debiana i
   części zaadaptowane z ParticleOS) na ich własnych licencjach, które mają
   pierwszeństwo w odniesieniu do tych komponentów: można je używać,
   badać, zmieniać i rozpowszechniać tak, jak pozwalają te licencje (dla
   bibliotek na licencji LGPL obejmuje to zmiany i inżynierię wsteczną
   potrzebne do używania zmienionej wersji biblioteki). Każde wydanie
   wymienia te komponenty i ich pakiety źródłowe (SOURCES.txt oraz SBOM)
   oraz wskazuje stan archiwum snapshot.debian.org, z którego zostało
   zbudowane i gdzie publikowane są odpowiadające im źródła. Przez co
   najmniej trzy lata od wydania uprawniony udostępnia także na żądanie
   odpowiadający kod źródłowy komponentów na licencjach GPL i LGPL, za
   opłatą nie wyższą niż koszt jego dostarczenia (SOURCE-OFFER.txt w każdym
   wydaniu). Zob. stronę dokumentacji „License-ParticleOS”.

8. Prywatność i dane osobowe.
   Oprogramowanie działa w całości w Twoim środowisku. Nie łączy się z
   serwerem licencji i nie wysyła telemetrii; Plik Licencji jest sprawdzany
   lokalnie. Z własnej inicjatywy appliance łączy się wyłącznie z: GitHubem
   (github.com i jego serwerami pobierania), aby sprawdzić i pobrać własne
   aktualizacje; serwerami czasu (NTP) i nazw (DNS) ustawionymi w jego
   sieci, a gdy żadnych nie podano — publicznymi, wymienionymi w
   dokumentacji („Bezpieczeństwo”, połączenia wychodzące). Wszystkie inne
   połączenia ustawiasz Ty: Twoje hosty, Twój serwer poczty, Twój SIEM,
   Twój serwer Veeam. Połączenia te mogą ujawnić adres sieciowy Instalacji
   ich odbiorcom. Uprawniony nie otrzymuje, nie przechowuje ani nie
   przetwarza danych z Twojej Instalacji ani danych osobowych Twoich
   użytkowników, administratorów, Klientów czy systemów i nie ma dostępu do
   Twojej Instalacji; nie jest więc podmiotem przetwarzającym te dane w
   rozumieniu RODO. Sam decydujesz, co przekazujesz uprawnionemu (np.
   zgłoszenie błędu, fragment dziennika, prośbę o wsparcie), i powinieneś
   usunąć z tego dane osobowe i poufne; to, co przesyłasz, służy wyłącznie
   do udzielenia odpowiedzi. Dane kontaktowe i rozliczeniowe podane przy
   zamówieniu lub prośbie o Plik Licencji (imię i nazwisko, organizacja,
   adres e-mail, kod instalacji) uprawniony przetwarza jako administrator w
   celu wystawienia, ponownego wystawienia i obsługi licencji oraz
   wypełnienia obowiązków rachunkowych, przez okres wymagany prawem.

9. Wsparcie i aktualizacje bezpieczeństwa.
   a) Wsparcie nie jest częścią tej licencji; opisują je odrębne Warunki
      wsparcia publikowane z dokumentacją.
   b) Aktualizacje bezpieczeństwa Oprogramowania (w tym systemu bazowego
      appliance) są publikowane kanałem aktualizacji co najmniej do 31
      grudnia 2031 (koniec okresu wsparcia), a dla każdej linii wydań co
      najmniej przez okres podany w dokumentacji. Poprawki trafiają do
      najnowszego wydania; aktualizowanie Instalacji należy do Ciebie.
      Koniec okresu wsparcia jest ogłaszany w dokumentacji co najmniej rok
      wcześniej.
   c) Podatności są obsługiwane zgodnie z polityką bezpieczeństwa
      publikowaną z dokumentacją („Bezpieczeństwo”), w tym z poufnym
      zgłaszaniem.

10. Znaki towarowe.
    Te warunki nie dają prawa do używania nazw, logo ani znaków towarowych
    uprawnionego, poza opisem pochodzenia Oprogramowania. Proxmox jest
    zarejestrowanym znakiem towarowym Proxmox Server Solutions GmbH; Hyper-V
    i Windows są znakami towarowymi Microsoft Corporation; Veeam jest znakiem
    towarowym Veeam Software; Debian jest zarejestrowanym znakiem towarowym
    Software in the Public Interest, Inc. Oprogramowanie nie jest z nimi
    powiązane ani przez nie wspierane; nazwy te służą wyłącznie opisowi, z
    czym Oprogramowanie współpracuje.

11. Brak gwarancji.
    W GRANICACH DOPUSZCZONYCH PRZEZ PRAWO OPROGRAMOWANIE JEST DOSTARCZANE
    „TAKIE, JAKIE JEST”, BEZ JAKICHKOLWIEK GWARANCJI, WYRAŹNYCH LUB
    DOROZUMIANYCH, W TYM PRZYDATNOŚCI HANDLOWEJ, PRZYDATNOŚCI DO OKREŚLONEGO
    CELU I NIENARUSZANIA PRAW; wobec przedsiębiorcy odpowiedzialność z
    tytułu rękojmi za wady (art. 556 i nast. Kodeksu cywilnego) jest
    wyłączona. Instalujesz i używasz Oprogramowania na własne ryzyko.
    Odpowiadasz za testowanie aktualizacji, wykonywanie kopii zapasowych i
    przeglądanie ustawionych harmonogramów i zasad.

12. Ograniczenie odpowiedzialności.
    W GRANICACH DOPUSZCZONYCH PRZEZ PRAWO UPRAWNIONY NIE ODPOWIADA ZA ŻADNE
    SZKODY WYNIKŁE Z INSTALACJI LUB UŻYWANIA OPROGRAMOWANIA ALBO Z
    NIEMOŻNOŚCI JEGO UŻYWANIA — W TYM UTRATĘ DANYCH, USZKODZENIE LUB
    PRZERWĘ W DZIAŁANIU HOSTÓW, MASZYN WIRTUALNYCH, KONTENERÓW, MIGAWEK,
    KOPII ZAPASOWYCH LUB INNYCH SYSTEMÓW AKTUALIZOWANYCH LUB ZARZĄDZANYCH
    PRZEZ OPROGRAMOWANIE, NIEUDANE LUB NIEPEŁNE PRZYWRÓCENIA, UTRATĘ ZYSKÓW
    LUB INTERESÓW ORAZ SZKODY POŚREDNIE I WTÓRNE. Dla wersji Free całkowita
    odpowiedzialność uprawnionego jest wyłączona w granicach dopuszczonych
    przez prawo; dla licencji płatnej jest ograniczona do kwoty zapłaconej
    za dany Plik Licencji w ciągu 12 miesięcy przed zgłoszeniem roszczenia.
    Nic tu nie ogranicza odpowiedzialności, której prawo nie pozwala
    ograniczyć (w szczególności za szkodę wyrządzoną umyślnie).

13. Konsumenci.
    Jeśli jesteś Konsumentem, pkt 11 i 12 stosuje się tylko w zakresie, w
    jakim pozwala na to prawo właściwe dla umów z konsumentami, i nic w tych
    warunkach nie ogranicza Twoich ustawowych uprawnień. Pliki Licencji nie
    są oferowane Konsumentom (pkt 4 lit. c); Konsument może używać wersji
    Free.

14. Rozwiązanie.
    Każde naruszenie pkt 5 lub 6 powoduje automatyczne wygaśnięcie
    udzielonych tu uprawnień. Po wygaśnięciu musisz zaprzestać używania
    Oprogramowania. Uprawniony może przywrócić uprawnienia na piśmie.

15. Zmiany warunków.
    Uprawniony może publikować nowe wersje tych warunków. Nowa wersja ma
    zastosowanie do wersji Oprogramowania opublikowanych po niej, z chwilą
    jej akceptacji (po aktualizacji panel prosi administratora o
    akceptację); dla ważnego Pliku Licencji warunki zaakceptowane przy jego
    wystawieniu obowiązują do jego wygaśnięcia, chyba że zaakceptujesz
    nowe. Każda wersja jest numerowana i datowana.

16. Postanowienia ogólne.
    Te warunki podlegają prawu Rzeczypospolitej Polskiej. Spory rozstrzyga
    sąd powszechny właściwy dla miejsca zamieszkania lub siedziby
    uprawnionego — w sprawach własności intelektualnej sąd właściwy dla
    takich spraw — chyba że bezwzględnie obowiązujące przepisy o ochronie
    konsumentów stanowią inaczej. Warunki są publikowane po angielsku i po
    polsku; dla klientów w Polsce rozstrzyga wersja polska, w pozostałych
    przypadkach wersja angielska. Jeśli któreś postanowienie jest nieważne
    lub niewykonalne, pozostałe pozostają w mocy.
```

---
[Spis treści](PL-Start.md) · [Contents](README.md)
