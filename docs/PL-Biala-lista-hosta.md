# Biała lista hosta

Biała lista to **główne zabezpieczenie**: zapisana na hoście decyduje, których maszyn panel może dotknąć. Gdyby ktoś przejął panel, może on tylko **poprosić** — host odmówi każdemu zadaniu dla maszyny spoza listy. Zmiana listy wymaga zgody hosta (hasło roota albo komenda na hoście).

Tryby (Infrastruktura → przy hoście „Ustawienia…”):

- **żadna** — tylko podgląd;
- **wybrane** — konkretne numery; każdą nową maszynę dopisujesz ręcznie;
- **według tagu Proxmoksa** (zalecane) — np. tag `au`: nową maszynę dopuszczasz, nadając jej ten tag w Proxmoksie (maszyna → Opcje → Tagi). Bramka czyta tag z konfiguracji w `/etc/pve`; panel nie ma jak go ustawić. Zaznaczone numery są dopuszczone dodatkowo;
- **wszystkie (*)** — host ufa panelowi; przejęty panel mógłby ruszyć każdą maszynę.

Najszybciej dopiszesz maszynę z jej strony: Polityka i harmonogram → „Dopisz do białej listy hosta…”. W klastrze lista jest wspólna dla wszystkich węzłów.

### Pozostałe ustawienia hosta (też zapisane na hoście)

- `allow_power_on` — czy panel może **włączyć** wyłączoną maszynę na czas aktualizacji: `off` (domyślnie), `on` albo numery. Chroni repliki DR i zapasowe kontrolery domeny przed przypadkowym startem.
- `max_managed_snapshots` (domyślnie 10, na maszynę i prefiks) — przy limicie host usuwa najstarszą migawkę panelu z tym prefiksem, zanim zrobi nową; `snapshot_min_interval_min` (domyślnie 5) — host odmówi migawki (i usuwania migawek) zbyt szybko po poprzedniej, pamiętając czas także po ich usunięciu; w jednej paczce najwyżej 50 zadań tworzących migawki.
- `snapshot_prefixes` — jakie migawki panel może tworzyć i usuwać (domyślnie `preupd`, `auto`); cudze migawki są nietykalne.
- `notify_recipients` — dopuszczeni odbiorcy raportów; bez nich host wysyła tylko na adres ustawiony w Proxmoksie (najwyżej 30 wiadomości na godzinę).

Skrypt dla hosta przed zapisem wypisuje **zmiany ustawień (było → będzie)**; samo zatwierdzenie nowej wersji bramki ich nie zmienia. Wpis klucza musi mieć ograniczenie adresu panelu (`from=`) — bez niego host odmówi instalacji.

---
← [Polityka i harmonogram maszyny](PL-Polityka-i-harmonogram-maszyny.md) · [Spis treści](PL-Start.md) · [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md) →
