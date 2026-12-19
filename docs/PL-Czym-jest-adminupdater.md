# Czym jest adminupdater

adminupdater aktualizuje według harmonogramu całą flotę **Proxmox VE i Hyper-V** — maszyny LXC, QEMU i Hyper-V, z Linuksem i Windows — z jednego panelu, który działa jako zamknięte urządzenie [AdminUpdaterOS](PL-AdminUpdaterOS.md).

## Funkcje

| Obszar | Co dostajesz |
|---|---|
| Aktualizacje | Poprawki systemu (apt, apk, pacman, dnf, Windows Update) i przepisy aplikacji; najpierw **migawka / punkt kontrolny Production**, potem **test działania**, opcjonalnie **powrót** (nigdy automatycznie dla kontrolera domeny); więcej RAM na czas aktualizacji, ochrona miejsca na dysku, codzienne sprawdzanie oczekujących; aktualizacja i restart hostów, jeśli host na to pozwala. |
| Wdrażanie | **Pierścienie aktualizacji** Test → Pilot → Produkcja: zaplanowana aktualizacja w wyższym pierścieniu czeka na udaną w niższym. |
| Poprawki bezpieczeństwa | Oczekujące **poprawki bezpieczeństwa** oznaczone przy każdym pakiecie (Debian/Ubuntu, Windows), ustalane bez wysyłania danych; aktualizacje jądra oznaczone. |
| Planowanie | **Plan tygodnia** z oknami kopii (vzdump/PBS, **Veeam**), oknem serwisowym i pracami hosta; **planer**, który układa terminy poza nimi; migawki według harmonogramu; nowe maszyny trafiają od razu do harmonogramu albo są tylko monitorowane. |
| Nadzór | **Zdarzenia** z listą **Wymaga uwagi**, powiadomienia e-mail przez Twój serwer SMTP, **okresowy raport PDF** z sekcją NIS2. |
| Bezpieczeństwo | Na hostach nic nie jest instalowane; MFA dla każdego konta (pierwszego administratora tworzy instalator); role; dziennik audytu tylko do dopisywania, z wykrywaniem manipulacji, wysyłany do syslogu/SIEM; podpisane wydania i podpisane urządzenie, które samo się aktualizuje. |

## Jak to działa

- Panel łączy się z każdym hostem po **SSH** przez **jeden ograniczony wpis klucza**, tylko z adresu panelu. Na hoście nic nie jest instalowane jako program.
- Host uruchamia tylko zatwierdzoną przez siebie wersję **bramki**; nową wersję zatwierdzasz jednym kliknięciem w Infrastrukturze („Zatwierdź wersję”). Panel wysyła tylko nazwane czynności (np. „aktualizuj”, „migawka”), nigdy dowolne polecenia.
- Zgody i limity hosta (włączanie maszyn, aktualizacja i restart hosta, limity migawek) są zapisane **na hoście** — panel może poprosić, nigdy wymusić.
- Zadania biegną na hoście w tle, jedna partia naraz na host. Zerwane połączenie niczego nie psuje; panel zbiera wynik przy następnej wizycie.
- Co minutę panel zbiera wyniki, odświeża inwentarz i stan hostów oraz przekazuje bezczynnym hostom kolejne zadania.

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Pierwsze kroki](PL-Pierwsze-kroki.md) · [Bezpieczeństwo i NIS2](PL-Bezpieczenstwo.md)

---
[Spis treści](PL-Start.md)
