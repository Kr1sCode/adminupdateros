# Infrastruktura: hosty i grupy

Infrastruktura to lista hostów Proxmox i Hyper-V, którymi panel zarządza po SSH. **Lokalizacji nie ma już czym zarządzać** (od wersji 0.5.2): panel sam grupuje hosty.

### Grupy

- Hosty są grupowane **automatycznie według klastra Proxmoksa**: nowy host trafia do własnej grupy, a po pierwszym kontakcie dołącza do grupy pozostałych węzłów swojego klastra (tylko jeśli ten klaster naprawdę ma go na liście węzłów — dwa klastry o tej samej nazwie nie są łączone).
- **Samodzielny host** (i każdy host Hyper-V) jest osobną grupą.
- Grupa jest pokazywana pod **nazwą klastra** („klaster …”) albo **nazwą hosta** — w Infrastrukturze, w Maszynach (kolumna „Klaster / host”), w Harmonogramie i gdzie indziej.
- Każda grupa ma własną numerację maszyn (dwa klastry mogą mieć maszynę 102), polityki, historię i okno serwisowe.

### Dodanie hosta

Infrastruktura → **Dodaj host Proxmox** (albo **Dodaj host Hyper-V**). Kreator pyta tylko o **adres** i **sposób wejścia**:

1. **Adres.** Panel sam pobiera klucz hosta (do 20 s) i pokazuje jego odcisk. Porównaj go z hostem (Proxmox → węzeł → Shell: `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub`) i zaznacz „odcisk się zgadza” — potwierdzasz go **raz**, zanim cokolwiek zostanie wysłane. Gdy pobranie się nie uda: panel łączy się z portem 22 hosta ze swojego adresu, więc routing i zapory po drodze (np. przez VPN) muszą przepuszczać ruch panel → host:22.
2. **Sposób wejścia:**
   - **Pobierz i wklej skrypt na hoście** (zalecane) — skopiuj albo pobierz skrypt i wklej go w Proxmox → węzeł → Shell jako root. **Host nie musi widzieć panelu w sieci**; potem panel sam łączy się z hostem po SSH.
   - **Login i hasło roota** — panel loguje się raz i resztę robi sam; hasło nie jest nigdzie zapisywane. **Nie działa**, gdy SSH hosta wymaga kodu TOTP albo nie przyjmuje hasła. Powtarzane nieudane logowania mogą sprawić, że narzędzia takie jak CrowdSec czy fail2ban **zablokują** adres panelu — w razie wątpliwości użyj skryptu.
   - **Inne sposoby:** **krótka komenda** — host pobiera skrypt z panelu (jednorazowa, ważna 30 min, ze sprawdzeniem SHA-256; działa tylko, gdy host widzi panel w sieci); **klucz już jest na hoście** — np. kolejny węzeł klastra, w którym `authorized_keys` roota jest wspólny.
3. **Dodaj host** → „Uruchomione — sprawdź połączenie”. Pierwsza inwentaryzacja i zadania pojawią się w ciągu minuty. W klastrze panel proponuje **pozostałe węzły** i dodaje je jednym kliknięciem.

Aktualizacja i restart samego hosta oraz pozostałe ustawienia hosta są w kreatorze w części **Zaawansowane** (później: Ustawienia… przy hoście).

### Tabela hostów

Kolumny: host, klaster / grupa, adres, węzeł, stan, **Nowe maszyny**, bramka, teraz, klucz hosta. Przycisk **☰** na końcu wiersza nagłówka wybiera kolumny; przeciągnięcie krawędzi kolumny zmienia jej szerokość (zapamiętane w tej przeglądarce, osobno dla każdego użytkownika). Strona **Hosty Proxmox** pokazuje wszystkie hosty naraz; **Hosty Hyper-V** są zawsze w menu.

- **Nowe maszyny** — co panel robi z maszyną, która pojawi się na tym hoście: od razu do harmonogramu, tylko monitoruj albo **jak w ustawieniach** (Ustawienia → Nowe maszyny). Zmiana działa od razu, bez potwierdzania na hoście.
- **Zatwierdź wersję** — nowa wersja panelu może przynieść nową bramkę; hosty używają zatwierdzonej, dopóki nie zatwierdzisz nowej.
- **Ustawienia… → Zaawansowane** — ustawienia zapisane na hoście: włączanie wyłączonych maszyn na czas aktualizacji, dozwolone prefiksy i limity migawek (Hyper-V: najwięcej RAM dla aktualizacji, rezerwa RAM hosta, czas na restart gościa, punkt kontrolny Standard). Puste pole zostawia wartość hosta; zapis wymaga zgody hosta.
- **Zezwól na wszystkie maszyny…** — tylko dla hostów dodanych przed 0.4.4, które mają jeszcze ograniczenie maszyn ([Biała lista hosta (usunięta)](PL-Biala-lista-hosta.md)).
- **Test**, **Włącz / Wyłącz**, **Nowy klucz…** (zmieniony klucz hosta blokuje połączenie, dopóki go nie zaakceptujesz), **Wpuść ponownie…** (host zgubił wpis klucza, np. po dołączeniu do klastra).
- **Usuń z panelu** zdejmuje klucz panelu z hosta (w klastrze dopiero z ostatnim węzłem). Host, który nie odpowiada, można mimo to usunąć z panelu — wtedy usuń wpis ręcznie z `/root/.ssh/authorized_keys`.

### Połączenie panelu z hostami (zaawansowane)

Zwinięta sekcja na dole: klucz SSH panelu i jego odcisk, **Ogranicz do adresu panelu** (`from=` we wpisie klucza, np. `10.0.0.5`; bez tego nowy host odmówi instalacji) i **adres panelu widziany z hostów**.

---
← [Panel i jego repliki](PL-Panel-i-jego-repliki.md) · [Spis treści](PL-Start.md) · [Konta, role i logowanie](PL-Konta-role-i-logowanie.md) →
