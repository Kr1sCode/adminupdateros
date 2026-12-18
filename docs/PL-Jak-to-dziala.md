# Jak to działa

Proxmox nie ma API do uruchamiania poleceń w kontenerze, dlatego panel łączy się z każdym hostem po **SSH** i wywołuje tam `pct`/`qm`. Robi to przez jeden wpis w `authorized_keys` roota, który potrafi tylko jedno:

- uruchomić **bramkę** — program, który panel przesyła przy każdym połączeniu, ale host wykona go **tylko wtedy**, gdy jego suma SHA-256 zgadza się z wersją zatwierdzoną na hoście;
- bez powłoki, przekierowań i innych poleceń (`restrict`), opcjonalnie tylko z adresu panelu (`from=`);
- ustawienia hosta (zgoda na włączanie maszyn oraz aktualizację i restart hosta, limity migawek) też siedzą w tym wpisie — **panel nie może ich zmienić sam**.

Panel wysyła tylko **nazwę akcji** (np. „aktualizuj”, „migawka”), numer maszyny i nazwę przepisu; polecenia buduje bramka na hoście. Zadania biegną na hoście jako odłączona jednostka systemd (jedna partia naraz na host) — przerwane połączenie niczego nie psuje, panel zbiera wynik przy następnej wizycie.

**Poller** panelu co minutę: zbiera wyniki, odświeża inwentarz i stan hostów, przekazuje bezczynnym hostom kolejne zadania.

---
← [Czym jest adminupdater](PL-Czym-jest-adminupdater.md) · [Spis treści](PL-Start.md) · [Pierwsze kroki](PL-Pierwsze-kroki.md) →
