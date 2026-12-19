# Hosty Hyper-V

Panel prowadzi hosty **Hyper-V** (Windows Server 2019 lub nowszy) tak samo jak Proxmoksa: po SSH, przez jeden ograniczony wpis klucza, bez instalowania programów; ich maszyny są na wspólnej liście Maszyny.

## Co trafia na host

- **Jeden wpis klucza panelu** dla wbudowanego w Windows serwera OpenSSH, działający tylko z adresu panelu. Może jedynie uruchomić bramkę — bez konsoli. Ustawienia hosta (zgody i limity) są zapisane razem z nim; nowa wersja bramki działa dopiero po **zatwierdzeniu** (Infrastruktura → Zatwierdź wersję).
- **Reguła zapory** `AdminUpdater-SSH-In`: port 22 tylko z adresu panelu. Wbudowanej reguły OpenSSH skrypt nie zmienia; jeśli wpuszcza wszystkich, wypisuje polecenie, jak ją zawęzić.
- **Katalog roboczy** `C:\ProgramData\AdminUpdater` (tylko SYSTEM i Administratorzy, sprawdzany przed każdym użyciem): paczki zadań, wyniki, zaszyfrowane poświadczenia gości i skrypt `adminupdater-guestcred.ps1`.

Dlaczego bramka: panel z pełnym dostępem administratora byłby kluczem do całej floty. Tu to **host** decyduje, jakie punkty kontrolne powstają, ile RAM dodać i czy włączać maszyny; przejęty panel nie wyjdzie poza te granice.

## Dodanie hosta

1. Włącz OpenSSH (kreator pokazuje linię PowerShella, z zaporą dla wszystkich profili).
2. Infrastruktura → **Dodaj host Hyper-V**: adres, konto administratora (`Administrator` albo `DOMENA\admin`).
3. Porównaj odcisk klucza hosta: `ssh-keygen -lf $env:ProgramData\ssh\ssh_host_ed25519_key.pub`.
4. Wpuść panel:

| Sposób | Jak |
|---|---|
| **Hasło administratora** | Użyte raz, nigdzie niezapisane. |
| **Komenda** | Jedna linia do PowerShella jako Administrator; pobiera skrypt jednorazowym odnośnikiem (30 min, 3 użycia), sprawdza go i uruchamia. |
| **Skrypt** | Pobierz i uruchom samodzielnie. |

Skrypt sprawdza uprawnienia administratora i Hyper-V, nie pójdzie dalej bez ograniczenia do adresu panelu, włącza OpenSSH, zapisuje wpis klucza (zachowując dotychczasowe ustawienia i wypisując zmiany), ustawia regułę zapory i wypisuje polecenie do zapisania poświadczeń gości.

Każdy host Hyper-V to osobna grupa. Strona **Hosty Hyper-V** pokazuje wersję Windows Server, oczekujące aktualizacje Windows hosta, wymagany restart, liczbę maszyn i połączenie.

## Maszyny i punkty kontrolne

- Każda maszyna dostaje stały **6-cyfrowy numer** (taki sam na każdym węźle klastra). Tagi to słowa `#tag` w **notatkach** maszyny (np. `#au`).
- Punkty kontrolne **Production** (VSS w Windows, zamrożenie systemu plików w Linuksie); **Standard** tylko gdy host na to pozwala, gość nie ma VSS i wiadomo, że to nie kontroler domeny.
- Panel rusza tylko swoje punkty kontrolne, w limitach hosta ([Ustawienia hosta](#ustawienia-hosta)).
- Na paczkę: do 50 zadań z punktami kontrolnymi, do 3 aktualizacji gości; jedna paczka naraz na host.

## Aktualizacja gościa Windows

1. **Warunki:** maszyna działa, jest na tym węźle, a host ma jej poświadczenia — inaczej zadanie jest pomijane z wyjaśnieniem.
2. **Sprawdzenie gościa** przez PowerShell Direct (bez sieci): czas startu, oczekujący restart, czy to kontroler domeny, kluczowe usługi; Heartbeat musi być OK. Brak odpowiedzi = koniec bez zmian.
3. **Kontroler domeny:** aktualizowany, ale **nigdy** cofany automatycznie (ryzyko USN rollback); nieznany stan liczy się jak kontroler.
4. **Punkt kontrolny Production**; gdy się nie uda, aktualizacja nie rusza.
5. **Więcej RAM** (jeśli włączone): w granicach `ram_boost_max_mb`, z rezerwą hosta co najmniej `ram_boost_host_reserve_mb` albo 10% RAM hosta; za mało miejsca = mniej albo wcale.
6. Najpierw **zaległy restart** z poprzedniej aktualizacji.
7. **Instalacja** przez Windows Update w gościu (wszystkie albo tylko bezpieczeństwa, limit 6 h). Brak wyniku w czasie = „niepotwierdzone” (bez cofania — patrzy człowiek).
8. **Restart**, gdy wymagany i dozwolony, z czekaniem do `guest_reboot_wait_min` (60 min); gość musi wrócić z nowym czasem startu.
9. **Test działania:** Heartbeat; opcjonalnie port TCP (np. 443, 3389, 5985); brak oczekującego restartu; kluczowe usługi (kontroler: NTDS, Netlogon, KDC, W32Time, udziały SYSVOL/NETLOGON; DNS, DHCP, jeśli są). Do 6 prób co 30 s.
10. **Potem:** ponowne sprawdzenie oczekujących; **RAM wraca** (zawsze, także po błędzie).
11. **Przy błędzie:** powrót do punktu kontrolnego, jeśli polityka tak mówi i to nie kontroler; wynik „cofnięto”, „błąd” albo „błąd cofania”.

Każdy krok jest w wyniku, przebieg w Zdarzeniach i audycie. **Linux na Hyper-V:** punkty kontrolne i inwentarz działają; aktualizacje wewnątrz gościa przyjdą później — do tego czasu zadania są pomijane z wyjaśnieniem.

## Poświadczenia gościa

PowerShell Direct wymaga konta administratora **w gościu**. Panel nigdy go nie widzi — zapisuje je administrator hosta, na hoście:

- `& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Set -VM web01` — tylko **lokalny** administrator gościa (`.\Administrator`); konta domenowe są odrzucane; dla kontrolera domeny dodaj `-DomainController` (dedykowane konto, długie hasło).
- `-Action Test -VM web01`, `-Action List`, `-Action Remove -VM web01`.

Hasło jest szyfrowane na hoście, związane z maszyną, czytelne tylko dla SYSTEM i Administratorów i nigdy nie przechodzi przez parametry poleceń (nie trafia do dzienników PowerShella ani SIEM).

## Ustawienia hosta

Oprócz [wspólnych ustawień hosta](PL-Infrastruktura-hosty-i-lokalizacje.md#ustawienia-hosta):

| Ustawienie | Domyślnie | Znaczenie |
|---|---|---|
| `allow_standard_checkpoint` | off | Zezwala na punkty kontrolne Standard (zob. wyżej). |
| `ram_boost_max_mb` | 8192 | Najwięcej RAM dodawanego na aktualizację; 0 = bez dodawania. |
| `ram_boost_host_reserve_mb` | 2048 | RAM, który host zawsze zostawia (minimum). |
| `guest_reboot_wait_min` | 60 | Jak długo czekać na restart gościa. |

Zmieniasz je w panelu i zatwierdzasz skryptem hosta (wypisuje „było → będzie”) albo `adminupdater host-script --set klucz=wartość`.

## Odłączenie hosta

Infrastruktura → usuń host (usuwa dokładnie wpis klucza panelu). Na hoście możesz usunąć `C:\ProgramData\AdminUpdater` i regułę `AdminUpdater-SSH-In`. Nic więcej nie zostaje.

**Zobacz też:** [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md) · [Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md) · [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md)

---
[Spis treści](PL-Start.md)
