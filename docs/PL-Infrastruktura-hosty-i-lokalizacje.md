# Infrastruktura: hosty i grupy

Infrastruktura to lista hostów Proxmox i Hyper-V, którymi panel zarządza po SSH; grupuje je według klastra i przechowuje dostęp oraz ustawienia każdego hosta. W menu: **Infrastruktura → Hosty Proxmox** (pokazuje wszystkie hosty) i **Infrastruktura → Hosty Hyper-V**.

## Wymagania

- Port TCP 22 z adresu panelu do każdego hosta; zapory i VPN po drodze muszą go przepuszczać.
- Proxmox: dostęp roota do konsoli węzła (Proxmox → węzeł → Shell) albo hasło roota.
- Hyper-V: zob. [Hosty Hyper-V](PL-Hosty-Hyper-V.md#wymagania).

## Grupy

- Hosty Proxmox są grupowane **automatycznie według klastra**: nowy host zaczyna we własnej grupie i po pierwszym kontakcie dołącza do grupy swojego klastra.
- Samodzielny host i każdy host Hyper-V to osobna grupa.
- Grupa jest pokazywana pod nazwą klastra albo hosta (Infrastruktura, kolumna „Klaster / host” w Maszynach, Harmonogram).
- Każda grupa ma własną numerację maszyn, polityki, historię i okno serwisowe.
- Puste grupy są ukryte.

## Dodanie hosta

Infrastruktura → **Dodaj host Proxmox** (dla Hyper-V zob. [Hosty Hyper-V](PL-Hosty-Hyper-V.md)).

1. **Adres.** Panel pobiera klucz hosta. Porównaj odcisk z tym na hoście i potwierdź go **raz**. Na hoście (Proxmox → węzeł → Shell):
   `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`
2. **Sposób wejścia:**

   | Sposób | Kiedy |
   |---|---|
   | **Pobierz i wklej skrypt na hoście** (zalecane) | Wklej w Proxmox → węzeł → Shell jako root. Host nie musi widzieć panelu. |
   | **Login i hasło roota** | Użyte raz, nigdzie niezapisywane. Nie działa, gdy SSH wymaga TOTP albo nie przyjmuje haseł. Powtarzane błędy mogą zablokować panel (CrowdSec, fail2ban) — wtedy użyj skryptu. |
   | **Krótka komenda** | Jednorazowa linia, ważna krótko; host pobiera skrypt z panelu, więc musi go widzieć. |
   | **Klucz już jest** | Np. kolejny węzeł tego samego klastra (`authorized_keys` roota jest wspólny); panel tylko testuje połączenie. |

3. **Dodaj host** → „Uruchomione — sprawdź połączenie”. Pierwszy inwentarz pojawi się mniej więcej w ciągu minuty; pozostałe węzły klastra panel proponuje dodać jednym kliknięciem.

## Tabela hostów

Kolumny: host, klaster / grupa, adres, węzeł, stan, **Nowe maszyny**, bramka, teraz, klucz hosta (☰ wybiera kolumny, przeciągnięcie zmienia szerokość).

| Akcja | Co robi |
|---|---|
| **Nowe maszyny** | Co dzieje się z maszynami, które pojawią się na tym hoście: od razu do harmonogramu, tylko monitoruj albo jak w ustawieniach. Działa od razu. |
| **Zatwierdź wersję** | Zatwierdza nową wersję bramki na hoście, który nie przyjmuje nowych wersji sam (zob. `gate_auto` niżej). |
| **Ustawienia… → Zaawansowane** | Ustawienia hosta (niżej); zapis wymaga zatwierdzenia na hoście. |
| **Test**, **Włącz / Wyłącz** | Test połączenia; wstrzymanie albo wznowienie hosta. |
| **Nowy klucz…** | Akceptuje zmieniony klucz hosta (do tego czasu połączenie jest zablokowane). Najpierw sprawdź odcisk na hoście. |
| **Wpuść ponownie…** | Host zgubił wpis klucza panelu (np. po dołączeniu do klastra) albo zmienił się adres panelu. |
| **Zezwól na wszystkie maszyny…** | Tylko dla hostów dodanych przed 0.4.4, które mają jeszcze ograniczenie maszyn ([Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)). |
| **Usuń z panelu** | Zdejmuje klucz panelu z hosta (w klastrze: z ostatnim węzłem). Host, który nie odpowiada, też można usunąć — wtedy usuń linię panelu z `/root/.ssh/authorized_keys` ręcznie. |

## Ustawienia hosta

Ustawienia są zapisane **na hoście**; panel może tylko poprosić o zmianę. Aby ją wprowadzić, zatwierdź ją na hoście, uruchamiając ponownie skrypt hosta (wypisuje „było → będzie”), albo przez SSH poleceniem `adminupdater host-script --set klucz=wartość`.

| Ustawienie | Domyślnie | Znaczenie |
|---|---|---|
| `allow_power_on` | `off` | Czy panel może **włączyć** wyłączoną maszynę na czas aktualizacji: `off`, `on` albo lista numerów maszyn. Zostaw wyłączone dla replik DR i zapasowych kontrolerów domeny. |
| `snapshot_prefixes` | `preupd,auto` | Które migawki panel może tworzyć i usuwać; pozostałych nigdy nie rusza. |
| `max_managed_snapshots` | 10 | Na maszynę i prefiks; przy limicie najpierw usuwana jest najstarsza migawka panelu. |
| `snapshot_min_interval_min` | 5 | Host odmawia nowej migawki (i czyszczenia) wcześniej niż po tylu minutach od poprzedniej. |
| aktualizacja / restart hosta | wyłączone | Zgoda na aktualizację i restart samego hosta ([Plan tygodnia](PL-Plan-tygodnia-i-planer.md#aktualizacja-i-restart-hostów)). |
| `gate_auto` (Nowe wersje bramki) | `on` | `on` = host sam przyjmuje nowsze wersje bramki wydane przez autora ([Klucze](Keys.md)). `off` = nowa wersja dopiero po zatwierdzeniu (**Zatwierdź wersję**, potem skrypt hosta). Każda nowa wersja jest odnotowana w syslogu (Proxmox) albo w Dzienniku zdarzeń Windows, dziennik Aplikacja (Hyper-V, źródło **AdminUpdater**). |

Hosty Hyper-V mają kilka dodatkowych (dodawanie RAM, czas na restart gościa, punkty kontrolne Standard, poświadczenia gości z panelu) — zob. [Hosty Hyper-V](PL-Hosty-Hyper-V.md#ustawienia-hosta).

## Połączenie panelu z hostami (zaawansowane)

**Ustawienia zaawansowane** (przycisk obok przycisków dodawania hostów) otwiera okno z kluczem SSH panelu, jego odciskiem i dwoma polami:

- **Ogranicz do adresu panelu** — puste oznacza własne, wykryte adresy panelu. Wpisz inny tylko wtedy, gdy hosty widzą panel pod innym adresem (np. przez NAT).
- **Adres panelu widziany z hostów.**

Po zmianie tych pól użyj na hostach **Wpuść ponownie…**.

## Rozwiązywanie problemów

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| Dodanie hosta: nie da się pobrać klucza hosta | Port 22 zablokowany między panelem a hostem albo sshd nie działa. | Sprawdź routing, zapory i VPN dla ruchu panel → host:22. |
| Dodanie hosta: hasło roota nie działa | SSH wymaga TOTP albo nie przyjmuje haseł; albo adres panelu jest zablokowany. | Użyj „Pobierz i wklej skrypt na hoście”; zdejmij ewentualną blokadę adresu panelu w CrowdSec/fail2ban. |
| Krótka komenda nie działa na hoście | Host nie widzi panelu. | Użyj pobranego skryptu. |
| „host odrzucił klucz panelu” | Wpis klucza zniknął (np. host dołączył do klastra) albo zmienił się adres panelu. | **Wpuść ponownie…** |
| Połączenie zablokowane, kolumna klucza hosta pokazuje zmianę | Host przeinstalowano albo zmienił się jego klucz SSH. | Sprawdź odcisk na hoście, potem **Nowy klucz…** |
| „Odrzucone przez host” | Prefiks migawek nie jest dozwolony na hoście albo stare ograniczenie maszyn (hosty dodane przed 0.4.4). | Sprawdź `snapshot_prefixes`; **Zezwól na wszystkie maszyny…** i zatwierdź na hoście. |
| Zmiana ustawienia nie działa | Nie została jeszcze zatwierdzona na hoście. | Uruchom skrypt hosta na hoście i potwierdź zmianę. |
| Wersja bramki czeka na zatwierdzenie | Na tym hoście `gate_auto` jest wyłączone. | **Zatwierdź wersję** i uruchom skrypt hosta. |
| Wyłączona maszyna nie jest aktualizowana | `allow_power_on` jest wyłączone. | Włącz maszynę samodzielnie albo zezwól na jej włączanie. |
| Nowy węzeł klastra się nie pojawia | Nie został jeszcze dodany. | Dodaj go z propozycji po pierwszym inwentarzu albo przez **Dodaj host Proxmox** → **Klucz już jest**. |

Więcej: [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md).

**Zobacz też:** [Hosty Hyper-V](PL-Hosty-Hyper-V.md) · [Maszyny](PL-Maszyny.md) · [Bezpieczeństwo i NIS2](PL-Bezpieczenstwo.md)

---
[Spis treści](PL-Start.md)
