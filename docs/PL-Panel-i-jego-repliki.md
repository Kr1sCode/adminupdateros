# Panel i jego repliki

Panel rozpoznaje **swój własny kontener** po adresie MAC (plakietka **ten panel**) oraz jego **kopie**, np. replikę DR na innym węźle (plakietka **replika panelu**).

- **Replika** nigdy nie jest planowana, sprawdzana ani aktualizowana i nie liczy się jako problem.
- **Sam panel** aktualizuje się w swoim terminie, ale **sam**: rusza tylko, gdy na żadnym hoście nic nie trwa; jeśli w tym czasie jest inna praca, czeka; gdy ruszy, panel nie wysyła innych zadań, dopóki nie zbierze jego wyniku (najwyżej 3 h). Restart kontenera panelu niczego nie przerywa — zadanie działa na hoście.
- **Na AdminUpdaterOS** maszyna z panelem ma zamiast tego plakietkę **appliance**. Nie dostaje aktualizacji pakietów ani ostrzeżenia o braku agenta, a jej harmonogram nie ma znaczenia: urządzenie aktualizuje się samo (sprawdzenie co godzinę, restart w wolnej chwili — zob. [Aktualizacja panelu](PL-Aktualizacja-panelu.md)), a historia maszyny pokazuje każdą taką aktualizację.

### Skąd panel wie, co jest repliką

1. Panel zna adresy MAC własnych kart sieciowych (czyta je w swoim kontenerze, `/sys/class/net/*/address`).
2. Bramka przy skanie inwentarza podaje MAC każdej maszyny z jej konfiguracji w `/etc/pve` (linie `net0`, `net1`…: `hwaddr=` w LXC, `virtio=`/`e1000=` w VM).
3. Maszyna z tym samym MAC, która **działa**, to **ten panel**; z tym samym MAC, która **nie działa** — jego **replika**.

Działa to, bo replika DR jest kopią konfiguracji 1:1 i ma ten sam MAC, a każda inna maszyna ma własny — Proxmox nadaje nowy przy tworzeniu i klonowaniu.

- **Przełączenie DR:** gdy wyłączysz oryginał i uruchomisz replikę, role zamienią się same — uruchomiony panel uzna siebie za „ten panel”, a wyłączony oryginał za replikę.
- **Oba włączone naraz:** oba byłyby „tym panelem”; ten sam MAC dwa razy w sieci i tak oznacza konflikt — to sytuacja awaryjna.
- **Przywrócenie z kopii z zachowanym MAC** (bez opcji „unique”): wyłączona taka maszyna będzie uznana za replikę panelu. Jeśli to inna usługa, nadaj jej nowy MAC.
- **Na AdminUpdaterOS** panel nigdy nie uruchamia aktualizacji pakietów, sprawdzeń ani wycofań wewnątrz własnej maszyny: urządzenie aktualizuje się samo całym podpisanym obrazem (zob. wyżej).

---
← [Hosty Hyper-V](PL-Hosty-Hyper-V.md) · [Spis treści](PL-Start.md) · [Infrastruktura: hosty i grupy](PL-Infrastruktura-hosty-i-lokalizacje.md) →
