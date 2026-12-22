# Hosty Hyper-V

Panel zarządza hostami **Hyper-V** tak samo jak hostami Proxmox: po SSH, bez instalowania programów. Ich maszyny są na wspólnej liście Maszyny. Każdy host Hyper-V to osobna grupa.

## Wymagania

- Windows Server 2019 lub nowszy z rolą Hyper-V.
- Włączony wbudowany **serwer OpenSSH**.
- Otwarty port TCP 22 z adresu panelu do hosta (także na zaporach i VPN po drodze).
- Konto administratora hosta (`Administrator` albo `DOMENA\admin`) do dodania hosta.
- W każdym gościu: usługi integracji Hyper-V (Heartbeat). W gościach Linux `hyperv-daemons` (w Ubuntu `linux-cloud-tools`) jest przydatne, ale niewymagane.

## Dodanie hosta

1. Włącz OpenSSH na hoście. Kreator pokazuje dokładną linię PowerShella (otwiera też zaporę dla wszystkich profili); uruchom ją w PowerShellu jako administrator.
2. Infrastruktura → **Dodaj host Hyper-V**: podaj adres i konto administratora.
3. Porównaj odcisk klucza hosta pokazany w panelu z tym na hoście i potwierdź go:
   `ssh-keygen -lf $env:ProgramData\ssh\ssh_host_ed25519_key.pub`
4. Wybierz, jak wpuścić panel:

| Sposób | Jak |
|---|---|
| **Hasło administratora** | Użyte raz, nigdzie niezapisane. |
| **Komenda** | Jedna linia do PowerShella jako administrator; pobiera i uruchamia skrypt hosta. Odnośnik jest krótkotrwały i jednorazowy. |
| **Skrypt** | Pobierz skrypt hosta i uruchom go samodzielnie w PowerShellu jako administrator. |

Skrypt sprawdza uprawnienia administratora i Hyper-V, włącza OpenSSH, dodaje wpis klucza panelu (działający tylko z adresu panelu), dodaje regułę zapory i wypisuje polecenie do zapisania poświadczeń gości. Pokazuje każdą wprowadzaną zmianę.

Na hoście znajdziesz potem:

- regułę zapory **`AdminUpdater-SSH-In`** (port 22 tylko z adresu panelu). Wbudowanej reguły OpenSSH skrypt nie zmienia; jeśli wpuszcza wszystkich, wypisuje polecenie, jak ją zawęzić;
- katalog **`C:\ProgramData\AdminUpdater`** ze skryptem poświadczeń gości `adminupdater-guestcred.ps1`.

Strona **Hosty Hyper-V** (pod Infrastrukturą) pokazuje wersję Windows Server, oczekujące aktualizacje Windows hosta, czy wymagany jest restart, liczbę maszyn i stan połączenia.

## Maszyny, tagi i punkty kontrolne

- Każda maszyna dostaje stały numer, taki sam na każdym węźle klastra.
- Tagi to słowa `#tag` w **notatkach** maszyny w Menedżerze funkcji Hyper-V (np. `#au`).
- Przed aktualizacją panel tworzy punkt kontrolny **Production**. Punkt **Standard** jest używany tylko wtedy, gdy zezwolisz na to w ustawieniach hosta, gość nie ma VSS i nie jest kontrolerem domeny. Gość Linux z dostępem SSH, bez usług integracji Hyper-V, dostaje punkt Standard sam (chyba że ustawisz `never`).
- Panel rusza tylko swoje punkty kontrolne.

## Aktualizacja gościa Windows

1. Maszyna musi działać, być na tym węźle i mieć poświadczenia zapisane na hoście. Inaczej zadanie jest pomijane z podaniem powodu.
2. Panel sprawdza gościa (bez sieci): Heartbeat, oczekujący restart, kluczowe usługi, czy to kontroler domeny. Brak odpowiedzi = koniec bez zmian.
3. Tworzy punkt kontrolny Production. Gdy się nie uda, aktualizacja nie rusza.
4. Jeśli włączone jest dodawanie RAM, dodaje pamięć na czas aktualizacji i zawsze ją potem oddaje.
5. Instaluje aktualizacje przez Windows Update w gościu (wszystkie albo tylko bezpieczeństwa) i restartuje, jeśli to wymagane i dozwolone.
6. Test działania: Heartbeat, brak oczekującego restartu, działające kluczowe usługi, opcjonalnie wskazany port TCP (np. 443, 3389).
7. Przy błędzie wraca do punktu kontrolnego, jeśli polityka tak mówi.

**Kontrolery domeny** są aktualizowane, ale **nigdy nie są cofane automatycznie** (ryzyko USN rollback). Gość, którego roli nie da się ustalić, jest traktowany jak kontroler domeny.

Każdy krok jest w wyniku zadania; przebieg w Zdarzeniach i w audycie.

## Aktualizacja gościa Linux

Host łączy się z gościem Linux **przez SSH**, kluczem, który sam wygenerował. Obsługiwane: Debian/Ubuntu, RHEL/Rocky/Alma/Fedora, Alpine, Arch i SUSE.

1. Maszyna musi działać, a host musi mieć do niej dostęp. Adres gościa podaje Hyper-V (gdy w gościu jest `hyperv-daemons`), host znajduje go w swojej sieci albo podajesz go sam. Przy każdym połączeniu host sprawdza, że odpowiada właśnie ta maszyna.
2. Na `/` musi być dość wolnego miejsca (domyślnie co najmniej 1 GB).
3. Punkt kontrolny Production (wymaga `hyperv-daemons`), opcjonalnie dodanie RAM.
4. Pakiety są aktualizowane jako root (bezpośrednio albo przez `sudo` bez hasła), a gość jest restartowany, jeśli to wymagane i dozwolone.
5. Test działania: SSH odpowiada, brak oczekującego restartu, żadna usługa nie padła przez aktualizację, opcjonalnie port TCP.
6. Przy błędzie: powrót do punktu kontrolnego, jeśli polityka tak mówi.

## Poświadczenia gościa

W Hyper-V **każdy gość potrzebuje dostępu zapisanego na swoim hoście** — także gość Windows. Poświadczenia są przechowywane tylko na hoście, zaszyfrowane; panel niczego nie przechowuje.

Czego wymaga konto w gościu:

| Gość | Konto |
|---|---|
| Windows | **Lokalny** administrator gościa (np. `.\Administrator`). Konta domenowe są odrzucane. Dla kontrolera domeny użyj dedykowanego konta z długim hasłem. |
| Linux | Konto z `sudo` (albo `root`) i jego hasło — użyte raz, nigdzie niezapisywane. Host sam dodaje swój klucz i dalej loguje się tylko nim. |

### Z panelu

Tylko administratorzy; każdą zmianę potwierdzasz swoim hasłem i kodem TOTP. Host musi mieć aktualną wersję bramki (Infrastruktura → **Zatwierdź wersję**, jeśli panel o to prosi).

- **Jedna maszyna:** strona maszyny → *Dostęp do gościa* → **Ustaw poświadczenia…**
  - Windows: podaj konto i hasło. Panel sprawdza logowanie i zapisuje je tylko wtedy, gdy konto jest administratorem gościa.
  - Linux: wybierz *Linux — SSH z hosta*, podaj konto w gościu (z `sudo` albo `root`) i jego hasło. Host loguje się raz, sprawdza, że to właściwa maszyna, dodaje swój klucz i pokazuje każdy krok. Hasło nie jest nigdzie zapisywane. Adres jest wykrywany sam; jeśli się nie uda, wpisz go w polu *Adres IP*. Bez hasła panel pokaże polecenie do wklejenia w gościu.
  - Jeśli SSH w gościu nie wpuszcza roota, host zostaje na podanym koncie i dodaje dla niego regułę `sudo` bez hasła w `/etc/sudoers.d`.
  - **Testuj** sprawdza logowanie; **Usuń własne** kasuje wpis maszyny.
- **Kilka maszyn:** Maszyny → zaznacz je → **Poświadczenia Hyper-V…** — jedno konto i hasło dla wszystkich (Windows albo Linux, do 16 maszyn Linux naraz); każda sprawdzana logowaniem.
- **Globalne dla hosta:** *Hosty Hyper-V* → karta hosta — jedno lokalne konto Windows i jeden klucz SSH dla każdego gościa tego hosta, który nie ma własnych poświadczeń. Własne poświadczenia maszyny zawsze mają pierwszeństwo. Typowo: lokalny administrator założony na wszystkich serwerach przez GPO i jeden klucz dodany do wszystkich gości Linux. Konta domenowe są tu odrzucane.

Poświadczeń zapisanych skryptem na hoście panel nigdy nie zastępuje. Jeśli host odrzuca zmiany poświadczeń z panelu, ma w ustawieniach `guestcred_panel = off` — użyj skryptu poniżej albo zmień to ustawienie.

### Skryptem na hoście

Uruchamiaj w PowerShellu jako administrator **na konsoli hosta albo przez RDP**. Zamiast `<VM>` wpisz nazwę maszyny w Hyper-V.

Gość Windows:

```powershell
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Set -VM <VM>
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Set -VM <VM> -DomainController
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Test -VM <VM>
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action List
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Remove -VM <VM>
```

Gość Linux:

```powershell
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action SetSsh -VM <VM> [-UserName root] [-Address <adres gościa>] [-Port 22]
& 'C:\ProgramData\AdminUpdater\adminupdater-guestcred.ps1' -Action Test -VM <VM>
```

- `SetSsh` pokazuje odcisk klucza hosta gościa. Porównaj go z wynikiem `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` w gościu i potwierdź (`-AcceptHostKey` pomija pytanie). Wypisuje klucz publiczny i gotową linię do `~/.ssh/authorized_keys` użytkownika.
- `Test` loguje się i sprawdza root/sudo.
- `-KeepKey` (z `SetSsh`) akceptuje zmieniony klucz hosta gościa albo adres bez generowania nowego klucza.

## Stany i komunikaty

| Widzisz | Znaczenie | Co zrobić |
|---|---|---|
| **„brak dostępu do gościa”** (strona maszyny, „Wymaga uwagi”) | Brak zapisanych poświadczeń dla tego gościa. | Ustaw poświadczenia ([Poświadczenia gościa](#poświadczenia-gościa)). |
| **„poświadczenia odrzucone przez gościa”** | Gość odrzucił zapisane logowanie (zmienione hasło, wyłączone lub zablokowane konto, odebrane uprawnienia administratora, usunięty klucz). W gościu nic się nie zmieniło, a host przestaje używać tych poświadczeń, więc powtarzane próby nie zablokują konta. | Napraw konto w gościu, potem zapisz poświadczenia ponownie albo wykonaj udany **Test**. |
| **pominięto** (z powodem) | Maszyna nie działa, jest na innym węźle albo brak poświadczeń. | Usuń podaną przyczynę; maszyna wejdzie w swoim następnym terminie. |
| **mało miejsca** (Linux) | Mniej wolnego miejsca na `/` niż wymagane. Bez zmian. | Zwolnij miejsce w gościu. |
| **niepotwierdzone** | Aktualizacja ruszyła, ale końcowy wynik nie wrócił na czas (np. zerwane połączenie). Bez cofania. | Sprawdź gościa ręcznie: zainstalowane aktualizacje, oczekujący restart, usługi. |
| **cofnięto** | Aktualizacja albo test działania się nie udały i maszyna wróciła do punktu kontrolnego. | Zobacz w wyniku zadania, który krok zawiódł. |
| **błąd** | Aktualizacja się nie udała i nie cofnięto jej (polityka albo kontroler domeny). | Sprawdź gościa ręcznie. |
| **błąd cofania** | Powrót do punktu kontrolnego się nie udał. | Od razu sprawdź maszynę w Menedżerze funkcji Hyper-V. |

## Ustawienia hosta

Oprócz [wspólnych ustawień hosta](PL-Infrastruktura-hosty-i-lokalizacje.md#ustawienia-hosta):

| Ustawienie | Domyślnie | Znaczenie |
|---|---|---|
| `allow_standard_checkpoint` | off | Zezwala na punkty kontrolne Standard (zob. wyżej): `on`, numery maszyn albo `never` (nigdy, także dla gości Linux bez usług integracji). |
| `ram_boost_max_mb` | 8192 | Najwięcej RAM dodawanego na aktualizację; 0 = bez dodawania. |
| `ram_boost_host_reserve_mb` | 2048 | RAM, który host zawsze zostawia wolny; przy braku miejsca RAM dodawany jest mniej albo wcale. |
| `guest_reboot_wait_min` | 60 | Jak długo czekać na powrót gościa po restarcie. |
| `guestcred_panel` | on | `off` = poświadczenia gości można zmieniać tylko skryptem na hoście (lista i test dalej działają). |

Zmieniasz je w panelu (Infrastruktura → **Ustawienia… → Zaawansowane**) i zatwierdzasz na hoście, uruchamiając skrypt hosta (wypisuje „było → będzie”), albo poleceniem `adminupdater host-script --set klucz=wartość`.

## Rozwiązywanie problemów

| Objaw | Prawdopodobna przyczyna | Co zrobić |
|---|---|---|
| Dodanie hosta: nie da się pobrać klucza hosta | OpenSSH nie działa albo port 22 jest zablokowany między panelem a hostem. | Uruchom linię OpenSSH z kreatora; sprawdź zapory/VPN dla ruchu panel → host:22. |
| Dodanie hosta: hasło administratora nie działa | Host nie przyjmuje tego logowania po SSH. | Użyj sposobu **Komenda** albo **Skrypt**. |
| Host co kilka minut traci kontakt; „brak odpowiedzi” albo kod wyjścia 255 | Na hoście jest wpis klucza sprzed 0.9.2. | Infrastruktura → **Ustawienia…** przy hoście → Zapisz na hoście → uruchom skrypt na hoście. |
| „host odrzucił klucz panelu” | Wpis klucza został usunięty albo zmienił się adres panelu. | Infrastruktura → **Wpuść ponownie…** |
| Połączenie zablokowane po zmianie klucza hosta | Zmienił się klucz SSH hosta (reinstalacja, nowy sshd). | Sprawdź odcisk na hoście (polecenie wyżej), potem **Nowy klucz…** |
| Ustawianie poświadczeń z panelu niedostępne albo odrzucane | Stara wersja bramki na hoście albo `guestcred_panel = off`. | **Zatwierdź wersję**; albo użyj skryptu na hoście. |
| Konto domenowe jest odrzucane | Przyjmowane są tylko lokalne konta gościa. | Załóż lokalnego administratora w gościu (np. przez GPO). |
| Gość Windows pominięty albo nie odpowiada | Maszyna wyłączona, na innym węźle albo Heartbeat nie jest OK. | Włącz maszynę; sprawdź usługi integracji w gościu. |
| Gość Linux: brak adresu | Hyper-V nie zna adresu (brak `hyperv-daemons`), a host nie widzi gościa w swojej sieci. | Wpisz adres w polu *Adres IP* albo zainstaluj `hyperv-daemons` (Ubuntu: `linux-cloud-tools-virtual`). |
| Gość Linux: „odpowiada inna maszyna” | Pod adresem jest inny system niż ta maszyna. | Popraw adres i ustaw dostęp ponownie. |
| Gość Linux: „odrzucił hasło” | Złe hasło albo `root` bez logowania hasłem. | Sprawdź hasło; podaj zwykłe konto z `sudo` zamiast `root`. |
| Gość Linux: zmieniony klucz hosta | Gość został przeinstalowany albo ma nowe klucze SSH. | Sprawdź odcisk w gościu, potem `SetSsh -KeepKey`. |
| Gość Linux: sudo nie działa | Konto nie ma prawa do `sudo`. | Dodaj konto do grupy `sudo`/`wheel` albo podaj inne konto. |
| Punkt kontrolny się nie udaje, aktualizacja nie rusza | Problem z VSS albo usługami integracji w gościu. | Napraw VSS w gościu; jeśli to właściwe, zezwól na punkty kontrolne Standard. |

Więcej: [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md).

## Odłączenie hosta

Infrastruktura → usuń host (usuwa wpis klucza panelu). Co jeszcze panel zostawia na hoście, do ręcznego usunięcia: folder `C:\ProgramData\AdminUpdater` (stan, pliki zadań, poświadczenia gości, skrypt poświadczeń), regułę zapory `AdminUpdater-SSH-In`, funkcję OpenSSH Server, jeśli była instalowana dla panelu, oraz wpisy AdminUpdater w dzienniku zdarzeń Application.

**Zobacz też:** [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md) · [Kopie zapasowe: Veeam](PL-Kopie-zapasowe-Veeam.md) · [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md)

---
[Spis treści](PL-Start.md)
