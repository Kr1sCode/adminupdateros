# Maszyny

Strona **Maszyny** pokazuje każdy kontener LXC i maszynę wirtualną widziane przez panel: stan, oczekujące aktualizacje i harmonogram. Po otwarciu maszyny widzisz jej historię i ustawiasz jej **politykę i harmonogram**.

## Tabela

- **Kolumny:** stan, ostatni przebieg, oczekujące aktualizacje, harmonogram, następny termin, wiek kopii, liczba migawek. **☰** na końcu nagłówka wybiera kolumny; przeciągnięcie krawędzi zmienia szerokość. Oba ustawienia są zapamiętane dla Ciebie w tej przeglądarce.
- **Stany:** **Problem** (ostatni przebieg nieudany), **Oczekują aktualizacje**, **Aktualna**, **Nieznany** (jeszcze niesprawdzana; kolumna mówi dlaczego), **Replika panelu**.
- **Zakładki filtrów:** wszystkie, problemy, oczekujące, **Bezpieczeństwo**, aktualne, zarządzane, tylko monitorowane, nowe, bez kopii, wyłączone.
- **Akcje grupowe:** sprawdź aktualizacje, migawka, aktualizuj teraz, włącz/wyłącz aktualizacje, ustaw politykę (także pierścień), potwierdź błędy, usuń migawki. Maszyny, dla których akcja się udała, są odznaczane; te z błędem zostają zaznaczone.
- **W każdym wierszu:** sprawdź, aktualizuj, migawka i ikona kalendarza (harmonogram maszyny).
- **Oczekujące:** np. `4 🛡2 ⟳` oznacza 4 aktualizacje, w tym 2 poprawki bezpieczeństwa, ⟳ aktualizację jądra (potrzebny restart). Po najechaniu widać pakiety bezpieczeństwa.
- **Plakietki:** **Test** / **Pilot** (pierścień aktualizacji), **⏸ czeka na pierścień** (z powodem), **nowa**, **appliance** (maszyna z panelem; aktualizuje się sama), **ten panel**, **replika panelu** ([Aktualizacja panelu](PL-Aktualizacja-panelu.md#maszyna-panelu-i-jej-repliki)).

## Nowe maszyny

Maszyna utworzona w Proxmoksie albo na Hyper-V pojawia się sama z plakietką **nowa**. Co dalej, zależy od Twojego wyboru:

- **od razu do harmonogramu** (domyślnie): dostaje wolny termin;
- **tylko monitoruj**: jest codziennie sprawdzana, ale nieaktualizowana, dopóki nie klikniesz **„Włącz aktualizacje”**.

Domyślny wybór ustawiasz w **Ustawienia → Nowe maszyny**; kolumna **Nowe maszyny** w Infrastrukturze zmienia go dla danego hosta. Ponad limit licencji nowa maszyna zostaje tylko monitorowana.

## Polityka i harmonogram

Otwórz maszynę → **„Harmonogram”** albo zaznacz kilka maszyn → akcja grupowa **„Ustaw politykę”**.

| Ustawienie | Co oznacza dla Ciebie |
|---|---|
| Aktualizacje według harmonogramu | Wyłączone = maszyna jest tylko monitorowana. |
| Tryb | **Kalendarz** (wybrane dni i godziny) albo **odstęp** (co N godzin). |
| **Pierścień aktualizacji** | Test / Pilot / **Produkcja** (domyślnie). Zob. [Pierścienie aktualizacji](#pierścienie-aktualizacji). |
| Poprawki systemu | Włączone/wyłączone. Windows: wszystkie aktualizacje albo tylko bezpieczeństwa. |
| Aktualizacja aplikacji | Przepis umieszczony przez Ciebie na hoście w `/etc/proxmox-adminupdater/recipes/` (`<nazwa>.sh` lub `.ps1`) albo `auto` dla kontenerów LXC z community-scripts. |
| Migawki | Migawka przed aktualizacją; zachowaj N najnowszych i/lub usuwaj starsze niż podany wiek. |
| Test działania | Automatyczny, usługa systemd albo adres HTTP, który musi odpowiedzieć po aktualizacji. |
| Restart po aktualizacji | Tylko gdy wymagany albo zawsze. |
| Gdy maszyna jest wyłączona | Pomiń, włącz-zaktualizuj-wyłącz albo włącz i zostaw włączoną. |
| Więcej RAM (LXC) | Tymczasowo więcej pamięci na czas aktualizacji, dla aplikacji, które się kompilują. |
| Migawki według harmonogramu | Migawki według własnego harmonogramu, z retencją i trybem próbnym. |

Jeśli wybrana godzina wypada w oknie kopii albo na zajętym terminie, zobaczysz ostrzeżenie. Mimo to możesz zapisać.

## Pierścienie aktualizacji

Pierścienie pozwalają najpierw zaktualizować maszyny testowe, a produkcję dopiero, gdy wszystko poszło dobrze.

- **Produkcja** jest domyślna, więc nic się nie zmienia, dopóki nie przypiszesz maszyn do **Testu** albo **Pilota**.
- **Zaplanowana** aktualizacja w wyższym pierścieniu rusza tylko wtedy, gdy maszyna z niższego pierścienia została pomyślnie zaktualizowana co najmniej **N godzin** wcześniej i w ciągu ostatnich 7 dni. N ustawiasz w **Ustawienia → „Odstęp między pierścieniami aktualizacji”** (domyślnie 24 h).
- Nieudana aktualizacja w niższym pierścieniu (błąd, wycofanie, niepotwierdzony restart) **wstrzymuje wyższe pierścienie, dopóki jej nie potwierdzisz**. Pominięty termin albo mało miejsca na dysku ich nie wstrzymuje.
- **„Aktualizuj teraz” nigdy nie czeka** na pierścień.
- Wstrzymana maszyna pokazuje **„⏸ czeka na pierścień”** z powodem i trafia do [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md).

## Poprawki bezpieczeństwa

Panel oznacza, które oczekujące aktualizacje są poprawkami bezpieczeństwa. Nic nie jest w tym celu wysyłane na zewnątrz.

| System | Co liczy się jako poprawka bezpieczeństwa |
|---|---|
| Debian / Ubuntu | pakiety z repozytorium bezpieczeństwa |
| Windows | aktualizacje zabezpieczeń i zbiorcze, aktualizacje stosu obsługi; definicje Defendera liczone osobno |
| Alpine, Arch, Fedora/RHEL | system ich nie oznacza, więc panel pokazuje „nieznane” |

Aktualizacje jądra mają znak **⟳** (potrzebny restart). Strona maszyny pokazuje poprawki bezpieczeństwa na początku listy.

## Potwierdzanie błędu

Nieudany ostatni przebieg (błąd, wycofanie, odrzucenie przez host, pominięty termin…) pozostaje **problemem**, dopóki kolejny się nie uda. Jeśli znasz przyczynę i ją akceptujesz:

1. Kliknij **„Potwierdź (odhacz)”** na stronie maszyny (albo akcja grupowa „Potwierdź błędy”, albo w Wymaga uwagi).
2. Opcjonalnie dodaj notatkę. Zaznacz **„Wyłącz też aktualizacje”**, aby zdjąć maszynę z harmonogramu (domyślnie zaznaczone przy „Odrzucone przez host”).

Skutek:

- maszyna znika z Problemów i z Wymaga uwagi; „Ostatni przebieg” zachowuje wynik ze znakiem ✓ (kto, kiedy, notatka);
- dotyczy **tylko tego jednego przebiegu**; nowy błąd przywraca problem;
- zwalnia wyższe [pierścienie](#pierścienie-aktualizacji);
- jest zapisane w audycie; **„Cofnij potwierdzenie”** jest na stronie maszyny.

## Strona maszyny

Zakładki: **Przegląd** (ostatni przebieg krok po kroku, szczegóły, oczekujące aktualizacje z poprawkami bezpieczeństwa na początku), **Historia zdarzeń**, **Polityka i harmonogram**.

**Zobacz też:** [Zdarzenia i Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md) · [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md) · [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md)

---
[Spis treści](PL-Start.md)
