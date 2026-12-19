# Maszyny

Strona Maszyny pokazuje każdy kontener LXC i maszynę wirtualną widziane przez panel, z ich stanem, oczekującymi aktualizacjami i harmonogramem; strona maszyny zawiera jej historię oraz **politykę i harmonogram**.

## Tabela

- **Kolumny:** stan, ostatni przebieg, oczekujące aktualizacje, harmonogram, następny termin, wiek kopii, liczba migawek. **☰** na końcu nagłówka wybiera kolumny (np. „Klaster / host”); przeciągnięcie krawędzi zmienia szerokość — oba zapamiętane w tej przeglądarce, osobno dla każdego użytkownika.
- **Stany:** Problem (ostatni przebieg nieudany), Oczekują aktualizacje, Aktualna, Nieznany (jeszcze niesprawdzana — kolumna mówi dlaczego), Replika panelu.
- **Zakładki filtrów:** wszystkie, problemy, oczekujące, **Bezpieczeństwo**, aktualne, zarządzane, tylko monitorowane, nowe, bez kopii, wyłączone.
- **Akcje grupowe:** sprawdź aktualizacje, migawka, aktualizuj teraz, włącz/wyłącz aktualizacje, ustaw politykę (także pierścień), potwierdź błędy, usuń migawki.
- **W każdym wierszu:** sprawdź, aktualizuj, migawka i ikona kalendarza (harmonogram maszyny).
- **Oczekujące:** wynik codziennego sprawdzenia, np. `4 🛡2 ⟳` — 4 aktualizacje, w tym 2 bezpieczeństwa, ⟳ aktualizacja jądra (potrzebny restart); po najechaniu widać pakiety bezpieczeństwa. Sprawdzenie bez odpowiedzi jest ponawiane w ciągu godziny; wyłączone maszyny są sprawdzane raz dziennie.
- **Znaczniki i plakietki:** **Test** / **Pilot** (pierścień), **⏸ czeka na pierścień** (z powodem), **nowa**, **appliance** (maszyna z tym panelem — aktualizuje się sama, bez aktualizacji pakietów i bez ostrzeżenia o braku agenta), **ten panel**, **replika panelu** ([Aktualizacja panelu](PL-Aktualizacja-panelu.md#maszyna-panelu-i-jej-repliki)).
- **Kopie:** skan inwentarza, który widzi maszyny, ale nie widzi kopii (zadanie kopii dla całego klastra, wolna lista PBS), jest przyjmowany; ostatnie znane dane o kopiach zostają.

## Nowe maszyny

Maszyna utworzona w Proxmoksie albo na Hyper-V pojawia się sama (inwentarz co kilka minut) z plakietką **nowa**:

- **od razu do harmonogramu** (domyślnie) — dostaje wolny termin;
- **tylko monitoruj** — codziennie sprawdzana, nieaktualizowana do „Włącz aktualizacje”.

Domyślny wybór jest w Ustawienia → Nowe maszyny; kolumna **Nowe maszyny** w Infrastrukturze zmienia go dla każdego hosta. Ponad limit licencji nowa maszyna zostaje tylko monitorowana.

## Polityka i harmonogram

Na stronie maszyny (przycisk „Harmonogram”) albo dla wielu maszyn naraz (akcja grupowa „Ustaw politykę”):

| Ustawienie | Wartości |
|---|---|
| Aktualizacje według harmonogramu | wyłączone = tylko monitoring |
| Tryb | kalendarz (dni + godziny) albo odstęp (co N godzin) |
| **Pierścień aktualizacji** | Test / Pilot / **Produkcja** (domyślnie) |
| Poprawki systemu | włączone/wyłączone; Windows: wszystkie albo tylko bezpieczeństwa |
| Aktualizacja aplikacji | nazwa przepisu z hosta (`/etc/proxmox-adminupdater/recipes/<nazwa>.sh` lub `.ps1`) albo `auto` (community-scripts, LXC) |
| Migawki | migawka przed aktualizacją, zachowaj N, usuwaj starsze niż |
| Test działania | automatyczny, usługa systemd albo adres HTTP |
| Restart po aktualizacji | gdy wymagany albo zawsze |
| Gdy maszyna jest wyłączona | pomiń, włącz-zaktualizuj-wyłącz, włącz i zostaw |
| Więcej RAM (LXC) | tymczasowo na czas kompilacji |
| Migawki według harmonogramu | osobny zegar, prefiks `auto`, retencja, tryb próbny |

Termin w oknie kopii albo na zajętej godzinie wywołuje ostrzeżenie (można zapisać mimo to).

## Pierścienie aktualizacji

- **Produkcja** jest domyślna, więc nic się nie zmienia, dopóki nie przypiszesz maszyn do **Testu** albo **Pilota**.
- **Zaplanowana** aktualizacja w wyższym pierścieniu rusza tylko wtedy, gdy maszyna z niższego pierścienia została pomyślnie zaktualizowana **co najmniej N godzin wcześniej** (Ustawienia → „Odstęp między pierścieniami aktualizacji”, domyślnie 24 h, 1–168) i **w ciągu ostatnich 7 dni**. Nocny pilot działa: wczorajszy przebieg poręcza za dzisiejszy.
- Nieudana aktualizacja w niższym pierścieniu (błąd, wycofanie, niepotwierdzony restart) **wstrzymuje wyższe pierścienie, dopóki nie zostanie potwierdzona**. Pominięty termin albo mało miejsca na dysku ich nie wstrzymuje.
- **„Aktualizuj teraz” nigdy nie czeka** na pierścień.
- Wstrzymana maszyna pokazuje **„⏸ czeka na pierścień”** z powodem i jest w [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md); dziennik zapisuje to najwyżej co 6 h.

## Poprawki bezpieczeństwa

Poprawki bezpieczeństwa wśród oczekujących aktualizacji są ustalane lokalnie — bez numerów CVE, nic nie jest nigdzie wysyłane.

| System | Jak |
|---|---|
| Debian / Ubuntu | po pochodzeniu `*-security` każdego pakietu |
| Windows | po tytułach aktualizacji: Security, Cumulative, Security Monthly Quality Rollup, Servicing Stack = bezpieczeństwo; definicje Defendera „Security Intelligence” liczone osobno |
| Alpine, Arch, Fedora/RHEL | system ich nie oznacza → pokazywane jako nieznane, nigdy zgadywane |

Aktualizacje jądra mają znak **⟳** (potrzebny restart). Strona maszyny pokazuje poprawki bezpieczeństwa na początku listy, z linią podsumowania.

## Potwierdzanie błędu

Nieudany ostatni przebieg (błąd, wycofanie, odrzucenie przez host, pominięty termin…) jest **problemem**, dopóki kolejny się nie uda. Jeśli błąd jest znany i akceptowany, kliknij **„Potwierdź (odhacz)”** na stronie maszyny (albo akcja grupowa „Potwierdź błędy”, albo w Wymaga uwagi):

- maszyna znika z Problemów i z Wymaga uwagi; „Ostatni przebieg” zachowuje wynik ze znakiem ✓ (kto, kiedy, notatka);
- dotyczy **tego jednego przebiegu** — nowy błąd przywraca problem; zwalnia też wyższe [pierścienie](#pierścienie-aktualizacji);
- **„Wyłącz też aktualizacje”** zdejmuje maszynę z harmonogramu (domyślnie zaznaczone przy „Odrzucone przez host”);
- zapisane w audycie; **„Cofnij potwierdzenie”** na stronie maszyny.

## Strona maszyny

Zakładki: **Przegląd** (ostatni przebieg krok po kroku, szczegóły, oczekujące aktualizacje — najpierw bezpieczeństwa), **Historia zdarzeń**, **Polityka i harmonogram**. Na maszynie z tym panelem strona wyjaśnia, że aktualizuje się ona sama.

**Zobacz też:** [Zdarzenia i Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md) · [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md) · [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md)

---
[Spis treści](PL-Start.md)
