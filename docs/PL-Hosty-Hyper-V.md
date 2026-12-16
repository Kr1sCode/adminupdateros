# Hosty Hyper-V

adminupdater prowadzi również hosty **Hyper-V** (Windows Server 2019 lub nowszy), w tym samym panelu co Proxmoksa. Host dodajesz w **Infrastruktura → „Dodaj host Hyper-V”**. Lokalizacja ma jedną platformę, więc pierwszy host Hyper-V tworzy lokalizację Hyper-V (kreator proponuje `hyperv`), a kolejne trafiają do niej. Gdy jest pierwsza lokalizacja Hyper-V, w menu sam pojawia się punkt **„Hosty Hyper-V”**: wersja Windows Server, oczekujące aktualizacje Windows hosta, wymagany restart, liczba maszyn i połączenie. Maszyny są na wspólnej liście „Maszyny”.

### Co trafia na host — nic nie jest instalowane jako program

Na hoście nie ma usługi, agenta ani programu adminupdater. Są tylko:

1. **Jeden wpis klucza panelu** w `C:\ProgramData\ssh\administrators_authorized_keys` (wbudowany w Windows serwer OpenSSH). Wpis ma ograniczenie do adresu panelu (`from=`, wymagane) i **wymuszone polecenie**: tym kluczem nie da się otworzyć konsoli — można tylko uruchomić bramkę. W tym samym wpisie zapisane są **ustawienia hosta** (biała lista, zgody, limity) i **skrót SHA-256 zatwierdzonej wersji bramki**.
2. **Reguła zapory** `AdminUpdater-SSH-In` — port 22 tylko z adresu panelu. Wbudowanej reguły OpenSSH skrypt nie zmienia; jeśli wpuszcza wszystkich, wypisze ostrzeżenie z gotowym poleceniem, jak ją zawęzić.
3. **Katalog roboczy** `C:\ProgramData\AdminUpdater` — właściciel Administratorzy, dostęp tylko SYSTEM i Administratorzy, sprawdzany przed każdym użyciem (obce pliki, dowiązania i złe uprawnienia są usuwane albo poprawiane). W nim: paczki zadań i wyniki, znaczniki stanu (np. podniesiony RAM), zaszyfrowane poświadczenia gości i **skrypt poświadczeń gości** `adminupdater-guestcred.ps1`.

**Bramka** (`adminupdater-gate.ps1`) **nie leży na dysku hosta jako program**: panel przesyła ją przy każdym połączeniu, a mały starter z wpisu klucza liczy jej SHA-256 i uruchamia ją **tylko**, gdy skrót zgadza się z zatwierdzonym. Zmieniony kod (np. po przejęciu panelu) zostanie odrzucony. Nowa wersja bramki działa dopiero po **„Zatwierdź wersję”**, czyli ponownym uruchomieniu skryptu instalacyjnego hosta przez jego administratora — skrypt wypisuje wtedy różnice w ustawieniach.

**Dlaczego bramka, a nie zwykłe polecenia administratora?** Panel z pełnym dostępem administratora do hostów byłby kluczem do całej floty. Bramka jest wąskim gardłem: to **host** decyduje, które maszyny wolno ruszać, jakie migawki tworzyć, ile RAM dodać, czy włączać maszyny — i wykonuje wyłącznie zatwierdzony kod. Przejęty panel nie wyjdzie poza te granice (NIS2: najmniejsze uprawnienia, kontrola zmian).

### Dodanie hosta i dostarczenie skryptu instalacyjnego

1. Infrastruktura → **Dodaj host Hyper-V** → lokalizacja, adres, konto administratora (domyślnie `Administrator`).
2. Porównaj odcisk klucza hosta: `ssh-keygen -lf $env:ProgramData\ssh\ssh_host_ed25519_key.pub` — panel przypina go i nie połączy się z innym serwerem.
3. Wpuść panel jednym z trzech sposobów (w każdym skrypt powstaje w panelu z podpisanej paczki) — opisanych niżej.

- **Hasło administratora** — użyte raz, nigdzie nie zapisane (przez prywatny potok do `sshpass`, nie w wierszu poleceń). Skrypt idzie przez standardowe wejście jako jedna linia base64; w wierszu poleceń jest tylko mały odbiornik, więc nie ma limitu długości.
- **Komenda** — jedna linia do wklejenia w PowerShellu jako Administrator: pobiera skrypt z panelu jednorazowym odnośnikiem (30 min, 3 użycia), sprawdza jego SHA-256 i dopiero wtedy uruchamia.
- **Skrypt** — plik do pobrania i uruchomienia samodzielnie.

Skrypt instalacyjny: sprawdza uprawnienia administratora i obecność Hyper-V; **najpierw** sprawdza ograniczenie adresu (bez `from=` odmawia, zanim cokolwiek zainstaluje); włącza OpenSSH; zapisuje wpis klucza (zachowując dotychczasowe `from=` i ustawienia hosta, wypisując zmiany); ustawia regułę zapory; zapisuje `adminupdater-guestcred.ps1` do katalogu roboczego (po sprawdzeniu SHA-256) i wypisuje polecenie do zapisania poświadczeń gości.

### Jak panel rozmawia z hostem

- Każde wywołanie to osobne połączenie SSH kluczem panelu do przypiętego klucza hosta. Starter z wpisu czyta przesłaną bramkę, sprawdza skrót i uruchamia ją z ustawieniami z wpisu (panel nie może ich zmienić).
- Krótkie polecenia (`hello`, inwentarz, wyniki) odpowiadają od razu. **Paczki zadań** (migawki, sprawdzenia, aktualizacje — mogą trwać godzinami) host zapisuje w katalogu roboczym i wykonuje jako jednorazowe **zadanie Harmonogramu** (SYSTEM, limit 24 h); starter zadania ponownie sprawdza skrót kodu. Przerwane połączenie niczego nie psuje.
- Panel odbiera wyniki i potwierdza je (`ack`) — tylko paczki, które sam wysłał. Wyniki mają limit rozmiaru; teksty z gościa są przycinane.
- Limity na paczkę: do 50 zadań tworzących migawki, do 3 aktualizacji gości; jedna paczka naraz na hoście.

### Maszyny, numery i tagi

- Maszyny Hyper-V mają GUID; panel nadaje im stały **6-cyfrowy numer** wyliczony z GUID (taki sam na każdym węźle klastra). Każde zadanie niesie też GUID — host odrzuci zadanie, jeśli numer wskazywałby inną maszynę; maszyny z kolizją numerów nie pasują do numeru na białej liście (użyj tagu).
- Tagi to słowa `#tag` w **notatkach** maszyny (np. `#au`); biała lista może zawierać `tag:au`.
- Panel rozpoznaje swój kontener i repliki po adresie MAC.

### Migawki (punkty kontrolne)

- **Production** — spójny (VSS w Windows, zamrożenie systemu plików w Linuksie) albo żaden. Zwykły (Standard) tylko gdy host na to pozwala (`allow_standard_checkpoint`), gość nie ma VSS i wiadomo, że to nie kontroler domeny.
- Panel rusza tylko swoje punkty (prefiksy `snapshot_prefixes`, domyślnie `preupd,auto`). Rotacja: przy `max_managed_snapshots` (domyślnie 10) najstarszy własny punkt jest usuwany. Między punktami jednej maszyny musi minąć `snapshot_min_interval_min` (domyślnie 5 min) — host odrzuci zadanie wcześniej (ochrona przed zalaniem).

### Aktualizacja gościa Windows — krok po kroku

1. **Warunki**: maszyna działa, jest na tym węźle (PowerShell Direct działa lokalnie), host ma jej poświadczenia — inaczej zadanie jest pomijane z wyjaśnieniem.
2. **Sprawdzenie gościa** przez PowerShell Direct (bez sieci, przez magistralę Hyper-V): czas startu, oczekujący restart, czy to kontroler domeny, kluczowe usługi. Brak odpowiedzi = koniec bez zmian. Usługa Heartbeat musi zgłaszać OK.
3. **Kontroler domeny**: aktualizacja tak, ale **nigdy** automatyczne cofanie (ryzyko USN rollback); nieznany stan traktowany jak kontroler.
4. **Punkt kontrolny przed aktualizacją** (Production). Gdy nie wyjdzie — aktualizacja się nie zaczyna.
5. **Więcej RAM** na czas aktualizacji (jeśli włączone): Dynamic Memory — podniesienie maksimum; pamięć stała — dodanie w biegu (generacja 2). Host zostawia rezerwę `max(ram_boost_host_reserve_mb, 10% RAM hosta)` i nie przekracza `ram_boost_max_mb`; za mało miejsca = mniej albo wcale. Przed zmianą zapisuje znacznik — po awarii następna paczka przywróci RAM.
6. **Zaległy restart** z poprzedniej aktualizacji najpierw (inaczej ta sama aktualizacja instalowałaby się w kółko).
7. **Instalacja**: w gościu powstaje jednorazowe zadanie Harmonogramu (SYSTEM, limit 6 h) z agentem Windows Update; host co 20 s pyta o wynik przez PowerShell Direct. Zakres: wszystkie albo tylko bezpieczeństwa. Brak wyniku w czasie = „niepotwierdzone” (nic nie jest cofane — patrzy człowiek).
8. **Restart**, gdy wymagany (i dozwolony w polityce maszyny) — cierpliwie, do `guest_reboot_wait_min` (domyślnie 60 min), bo po dużej aktualizacji Windows długo „pracuje nad aktualizacjami”. Gość musi wrócić z **nowym czasem startu**.
9. **Test działania**: Heartbeat w zadanym czasie; opcjonalnie port TCP (np. 443, 3389, 5985); brak oczekującego restartu; kluczowe usługi uruchomione (kontroler domeny: NTDS, Netlogon, KDC, W32Time i udziały SYSVOL/NETLOGON; także DNS, DHCP, jeśli są). Do 6 prób co 30 s — usługi potrzebują chwili po starcie.
10. **Po aktualizacji**: ponowne sprawdzenie, co jeszcze czeka; **RAM wraca** do poprzedniej wartości (zawsze, także po błędzie).
11. **Przy błędzie**: powrót do punktu kontrolnego, jeśli polityka maszyny tak mówi i to nie kontroler domeny; wynik: „cofnięto”, „błąd” albo „błąd cofania”.

Każdy krok trafia do wyniku (z końcówką dziennika), a całość do zdarzeń i dziennika audytu panelu.

### Poświadczenia gościa (Windows)

Do PowerShell Direct host potrzebuje konta administratora **w gościu**. Panel nigdy go nie widzi — zapisuje je administrator hosta, **na hoście**, skryptem, który skrypt instalacyjny umieścił w katalogu roboczym:

- `& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Set -VM web01` — zapyta o konto: tylko **lokalny** administrator gościa (`.\Administrator`); konta domenowe są odrzucane, dla kontrolera domeny przełącznik `-DomainController` (dedykowane konto, długie hasło).
- `-Action Test -VM web01` (próba logowania PowerShell Direct), `-Action List`, `-Action Remove -VM web01`.

Hasło jest szyfrowane **DPAPI kluczem komputera**, osobno od nazwy konta, powiązane z GUID maszyny; plik czytelny tylko dla SYSTEM i Administratorów. Hasło nie przechodzi przez parametry poleceń, więc nie trafia do dzienników PowerShella ani SIEM. Skrypt jest w UTF-8 z BOM (Windows PowerShell 5.1 czyta go poprawnie) i jest aktualizowany przy każdym „Zatwierdź wersję”.

### Ustawienia hosta (w jego wpisie klucza)

- `allowed_ctids` — biała lista: numery, `tag:nazwa`, `*`.
- `snapshot_prefixes` (preupd,auto), `max_managed_snapshots` (10), `snapshot_min_interval_min` (5), `allow_standard_checkpoint` (off).
- `ram_boost_max_mb` (8192; 0 = bez podnoszenia RAM), `ram_boost_host_reserve_mb` (2048, minimum), `guest_reboot_wait_min` (60).

Zmieniasz je w panelu i zatwierdzasz skryptem na hoście (wypisuje „było → będzie”) albo z konsoli panelu: `adminupdater host-script --set klucz=wartość`.

### Odłączenie hosta

Infrastruktura → usuń host (polecenie `revoke` usuwa dokładnie wpis panelu), a na hoście ewentualnie katalog `C:\ProgramData\AdminUpdater` i reguła `AdminUpdater-SSH-In`. Nic więcej nie zostaje.

### Linux na Hyper-V

Migawki i inwentarz działają; aktualizacja wewnątrz gościa Linux (przez SSH w gościu) — w kolejnej wersji, do tego czasu zadania są pomijane z wyjaśnieniem.

---
← [Aktualizacja i restart hostów](PL-Aktualizacja-i-restart-hostow.md) · [Spis treści](PL-Start.md) · [Panel i jego repliki](PL-Panel-i-jego-repliki.md) →
