# Czym jest adminupdater

adminupdater aktualizuje według harmonogramu całą flotę **Proxmox VE i Hyper-V** — maszyny LXC, QEMU i Hyper-V, z Linuksem i Windows — z jednego panelu, który działa jako zamknięte urządzenie [AdminUpdaterOS](PL-AdminUpdaterOS.md).

## Funkcje

| Obszar | Co dostajesz |
|---|---|
| Aktualizacje | Poprawki systemu (apt, apk, pacman, dnf, Windows Update) i aktualizacje aplikacji; najpierw **migawka / punkt kontrolny Production** (domyślnie włączona), potem opcjonalny **test działania**, opcjonalnie **powrót** (oba domyślnie wyłączone; nigdy automatycznie dla kontrolera domeny); więcej RAM na czas aktualizacji, sprawdzenie miejsca na dysku, codzienne sprawdzanie oczekujących aktualizacji; aktualizacja i restart hostów, jeśli host na to pozwala. |
| Wdrażanie | **Pierścienie aktualizacji** Test → Pilot → Produkcja: zaplanowana aktualizacja w wyższym pierścieniu czeka na udaną w niższym. |
| Poprawki bezpieczeństwa | Oczekujące **poprawki bezpieczeństwa** oznaczone przy każdym pakiecie (Debian/Ubuntu, Windows); aktualizacje jądra oznaczone. |
| Planowanie | **Plan tygodnia** z oknami kopii (vzdump/PBS, **Veeam**), oknem serwisowym i pracami hosta; **planer**, który układa terminy aktualizacji poza nimi; migawki według harmonogramu; nowe maszyny trafiają od razu do harmonogramu albo są tylko monitorowane. |
| Nadzór | **Zdarzenia** z listą **Wymaga uwagi**, powiadomienia e-mail przez Twój serwer SMTP, **okresowy raport PDF** z sekcją NIS2. |
| Bezpieczeństwo | Na hostach nic nie jest instalowane jako program; MFA dla każdego konta panelu oraz administratorów i operatorów z Proxmoksa; role; dziennik audytu z łańcuchem skrótów, który pokazuje zmieniony wpis, do wysyłania do syslogu/SIEM; podpisane wydania. |

## Co warto wiedzieć

- Panel łączy się z każdym hostem po **SSH** przez **jeden ograniczony wpis klucza**, dozwolony tylko z adresu panelu. Dodajesz go przy [dodawaniu hosta](PL-Infrastruktura-hosty-i-lokalizacje.md).
- Panel może wykonać tylko te czynności, na które pozwala host. Zgody, np. na włączanie maszyn albo aktualizację i restart hosta, ustawia się **na hoście**; panel nie może ich obejść.
- Wydanie panelu może przynieść nową wersję komponentu na hoście (**bramki**). Domyślnie hosty przyjmują ją same; host z wyłączonym ustawieniem **Nowe wersje bramki: automatycznie** czeka, aż klikniesz Infrastruktura → **Zatwierdź wersję**.
- Zerwane połączenie nie psuje trwającej aktualizacji; wynik pojawi się w panelu, gdy host znów będzie osiągalny.

**Zobacz też:** [AdminUpdaterOS](PL-AdminUpdaterOS.md) · [Pierwsze kroki](PL-Pierwsze-kroki.md) · [Bezpieczeństwo i NIS2](PL-Bezpieczenstwo.md)

---
[Spis treści](PL-Start.md)
