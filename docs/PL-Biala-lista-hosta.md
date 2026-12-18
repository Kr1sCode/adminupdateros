# Biała lista hosta (usunięta)

**Białej listy hosta już nie ma** (od wersji 0.4.4). Host nie trzyma listy maszyn, których panel może dotknąć: nowy host pozwala panelowi sięgnąć do wszystkich swoich maszyn, a o tym, **które maszyny są aktualizowane, decydujesz tylko w panelu**.

### Jak teraz wybierasz maszyny

- **Maszyny** → zaznacz maszyny → **„Włącz aktualizacje”** / **„Wyłącz aktualizacje”** — albo kreator **Pierwsze kroki** (Ustawienia → Pierwsze kroki → „Uruchom kreator ponownie”).
- Maszyny bez włączonych aktualizacji są tylko pokazywane i codziennie sprawdzane; nic się z nimi nie dzieje.
- Nowe maszyny domyślnie trafiają od razu do harmonogramu; Ustawienia → **Nowe maszyny** (oraz kolumna **Nowe maszyny** przy każdym hoście w Infrastrukturze) mogą zamiast tego mówić „tylko monitoruj” — patrz [Maszyny](PL-Maszyny.md).

### Hosty dodane przed 0.4.4

Host dodany wcześniej może mieć jeszcze ograniczenie maszyn. Wtedy w Infrastrukturze i na stronie maszyny pokazuje się **„Zezwól na wszystkie maszyny…”**: raz zatwierdzasz to na hoście (komenda do wklejenia) i ograniczenie znika. Do tego czasu host odrzuca zadania dla maszyn spoza starej listy („Odrzucone przez host”).

### Co nadal zostaje na hoście

Na hoście nadal działa bramka: przyjmuje tylko nazwane czynności (migawka, aktualizacja, restart…) i tylko własną, zatwierdzoną wersję — nigdy dowolnych poleceń. Te ustawienia zostają we wpisie klucza na hoście, a ich zmiana wymaga zgody hosta (Infrastruktura → Ustawienia… → Zaawansowane):

- `allow_power_on` — czy panel może **włączyć** wyłączoną maszynę na czas aktualizacji: `off` (domyślnie), `on` albo numery. Chroni repliki DR i zapasowe kontrolery domeny przed przypadkowym startem.
- `max_managed_snapshots` (domyślnie 10, na maszynę i prefiks) — przy limicie host usuwa najstarszą migawkę panelu z tym prefiksem przed zrobieniem nowej; `snapshot_min_interval_min` (domyślnie 5) — host odmawia migawki (i czyszczenia) zbyt szybko po poprzedniej; najwyżej 50 zadań tworzących migawki w jednej partii.
- `snapshot_prefixes` — które migawki panel może tworzyć i usuwać (domyślnie `preupd`, `auto`); cudze migawki są nietykalne.
- zgoda na aktualizację i restart samego hosta ([Aktualizacja i restart hostów](PL-Aktualizacja-i-restart-hostow.md)).

Skrypt hosta przed zapisem wypisuje **zmiany ustawień (było → będzie)**. Wpis klucza musi mieć ograniczenie do adresu panelu (`from=`) — bez niego host odmawia instalacji.

---
← [Polityka i harmonogram maszyny](PL-Polityka-i-harmonogram-maszyny.md) · [Spis treści](PL-Start.md) · [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md) →
