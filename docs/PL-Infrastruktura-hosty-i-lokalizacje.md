# Infrastruktura: hosty i grupy

Infrastruktura to lista hostów Proxmox i Hyper-V, którymi panel zarządza po SSH; grupuje je według klastra i przechowuje sposób wejścia oraz ustawienia każdego hosta.

## Grupy

- Hosty są grupowane **automatycznie według klastra Proxmoksa**: nowy host zaczyna we własnej grupie i po pierwszym kontakcie dołącza do grupy swojego klastra (tylko jeśli klaster naprawdę ma go na liście węzłów — dwa klastry o tej samej nazwie nie są łączone).
- Samodzielny host i każdy host Hyper-V to osobna grupa.
- Grupa jest pokazywana pod nazwą klastra albo hosta (Infrastruktura, kolumna „Klaster / host” w Maszynach, Harmonogram).
- Każda grupa ma własną numerację maszyn, polityki, historię i okno serwisowe.
- **Puste grupy są ukryte** w przełączniku grup, w Maszynach i w Infrastrukturze. Pierwszy host dowolnej platformy zajmuje pustą grupę domyślną świeżej instalacji (urządzenie z samymi hostami Hyper-V nie pokazuje pustej grupy „AdminUpdaterOS”).

## Dodanie hosta

Infrastruktura → **Dodaj host Proxmox** (Hyper-V: [Hosty Hyper-V](PL-Hosty-Hyper-V.md)).

1. **Adres.** Panel pobiera klucz hosta (do 20 s). Porównaj odcisk z hostem (Proxmox → węzeł → Shell: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) i potwierdź go **raz**. Panel łączy się z portem 22 ze swojego adresu — zapory i VPN po drodze muszą przepuszczać ruch panel → host:22.
2. **Sposób wejścia:**

   | Sposób | Kiedy |
   |---|---|
   | **Pobierz i wklej skrypt na hoście** (zalecane) | Wklej w Proxmox → węzeł → Shell jako root. Host nie musi widzieć panelu. |
   | **Login i hasło roota** | Użyte raz, nigdzie niezapisywane. Nie działa, gdy SSH wymaga TOTP albo nie przyjmuje hasła; powtarzane błędy mogą zablokować panel (CrowdSec, fail2ban) — wtedy użyj skryptu. |
   | **Krótka komenda** | Jednorazowa linia (30 min); host pobiera skrypt z panelu, więc musi go widzieć. |
   | **Klucz już jest** | Np. kolejny węzeł tego samego klastra (`authorized_keys` roota jest wspólny); panel tylko testuje połączenie. |

3. **Dodaj host** → „Uruchomione — sprawdź połączenie”. Pierwszy inwentarz pojawi się w ciągu minuty; pozostałe węzły klastra panel proponuje dodać jednym kliknięciem.

## Tabela hostów

Kolumny: host, klaster / grupa, adres, węzeł, stan, **Nowe maszyny**, bramka, teraz, klucz hosta (☰ wybiera kolumny, przeciągnięcie zmienia szerokość). **Hosty Proxmox** pokazują wszystkie hosty naraz; **Hosty Hyper-V** są zawsze w menu.

| Akcja | Co robi |
|---|---|
| **Nowe maszyny** | Od razu do harmonogramu, tylko monitoruj albo jak w ustawieniach — dla maszyn, które pojawią się na tym hoście. Działa od razu. |
| **Zatwierdź wersję** | Nowe wydanie panelu może przynieść nową bramkę; hosty używają zatwierdzonej, dopóki nie zatwierdzisz nowej. |
| **Ustawienia… → Zaawansowane** | Ustawienia hosta (niżej); zapis wymaga zgody hosta. |
| **Test**, **Włącz / Wyłącz** | Test połączenia; wstrzymanie albo wznowienie hosta. |
| **Nowy klucz…** | Zmieniony klucz hosta blokuje połączenie, dopóki go nie zaakceptujesz. |
| **Wpuść ponownie…** | Host zgubił wpis klucza panelu (np. po dołączeniu do klastra) albo zmienił się adres panelu. |
| **Zezwól na wszystkie maszyny…** | Tylko dla hostów dodanych przed 0.4.4, które mają jeszcze ograniczenie maszyn ([Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)). |
| **Usuń z panelu** | Zdejmuje klucz panelu z hosta (w klastrze z ostatnim węzłem). Host, który nie odpowiada, też można usunąć — wtedy usuń linię panelu z `/root/.ssh/authorized_keys` ręcznie. |

## Ustawienia hosta

Zapisane **na hoście**; panel może tylko poprosić. Zmiana wymaga zgody hosta (skrypt wypisuje „było → będzie”) albo `adminupdater host-script --set klucz=wartość` przez SSH awaryjne.

| Ustawienie | Domyślnie | Znaczenie |
|---|---|---|
| `allow_power_on` | `off` | Czy panel może **włączyć** wyłączoną maszynę na czas aktualizacji: `off`, `on` albo numery maszyn. Chroni repliki DR i zapasowe kontrolery domeny. |
| `snapshot_prefixes` | `preupd,auto` | Które migawki panel może tworzyć i usuwać; pozostałe są nietykalne. |
| `max_managed_snapshots` | 10 | Na maszynę i prefiks; przy limicie najpierw znika najstarsza migawka panelu. |
| `snapshot_min_interval_min` | 5 | Host odmawia migawki (i czyszczenia) wcześniej niż po tylu minutach od poprzedniej. |
| aktualizacja / restart hosta | wyłączone | Zgoda na aktualizację i restart samego hosta ([Plan tygodnia](PL-Plan-tygodnia-i-planer.md#aktualizacja-i-restart-hostów)). |

Hosty Hyper-V mają kilka dodatkowych (limity RAM, czas na restart gościa, punkt kontrolny Standard) — zob. [Hosty Hyper-V](PL-Hosty-Hyper-V.md#ustawienia-hosta).

## Połączenie panelu z hostami (zaawansowane)

Zwinięta sekcja na dole: klucz SSH panelu i jego odcisk, **Ogranicz do adresu panelu** (wymagane — bez tego nowy host odmówi instalacji) i **adres panelu widziany z hostów**.

**Zobacz też:** [Hosty Hyper-V](PL-Hosty-Hyper-V.md) · [Maszyny](PL-Maszyny.md) · [Bezpieczeństwo i NIS2](PL-Bezpieczenstwo.md)

---
[Spis treści](PL-Start.md)
