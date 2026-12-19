# Kopie zapasowe: Veeam

Panel czyta zadania serwera **Veeam Backup & Replication** (VBR) — menu **Kopie zapasowe** — i nie układa aktualizacji ani migawek w ich oknach.

## Dwie drogi odczytu serwera VBR

| Droga | Wersje | Konto |
|---|---|---|
| **PowerShell przez SSH** (zalecana) | każda wersja, także Community Edition | jednorazowy skrypt bramki; potem klucz tylko do odczytu |
| **REST API** (port 9419) | VBR 12/13 (także Veeam Software Appliance 13), tylko licencja płatna lub próbna — Community Edition odpowiada „License restrictions apply” | konto Veeama z rolą **Backup Viewer** |

## PowerShell przez SSH

Kopie zapasowe → **Dodaj serwer Veeam** → *PowerShell przez SSH*:

1. **Adres panelu** — wykryty z trasy do serwera VBR; zmień go, jeśli po drodze jest NAT.
2. **„Utwórz skrypt bramki”** — wklej go **raz** do PowerShella **jako Administrator** na serwerze VBR.
3. **„Pobierz”** klucz SSH hosta i porównaj go z odciskiem wypisanym przez skrypt.

Co robi skrypt — każdy krok wypisuje `[ OK ]` albo `[FAIL]` z powodem:

- sprawdza uprawnienia Administratora i moduł PowerShell Veeama (Windows PowerShell albo PowerShell 7);
- zapisuje **kolektor tylko do odczytu** w `C:\ProgramData\AdminUpdater` (sprawdzony; katalog tylko dla SYSTEM i Administratorów);
- instaluje **serwer OpenSSH**, jeśli go brak (funkcja Windows; bez Windows Update albo internetu zainstaluj MSI OpenSSH-Win64 z [github.com/PowerShell/Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH)). Świeżo zainstalowany sshd przyjmuje tylko klucze, bez haseł i przekierowań; istniejący sshd zostaje bez zmian;
- dodaje regułę zapory **`AdminUpdater-Veeam-SSH`**: TCP 22 tylko z adresu panelu (ogólna reguła OpenSSH jest wyłączana tylko wtedy, gdy sshd zainstalowano teraz);
- dodaje **jeden** wpis `authorized_keys` `adminupdater-veeam`: może uruchomić tylko kolektor, bez powłoki, przekierowań i terminala, tylko z adresu panelu;
- na końcu robi próbny odczyt (liczba zadań) i wypisuje odcisk klucza hosta.

Kolektor niczego w Veeamie nie zmienia. **Cofnięcie**, w PowerShellu jako Administrator:

```powershell
Remove-NetFirewallRule -Name AdminUpdater-Veeam-SSH
# usuń linię 'adminupdater-veeam' z C:\ProgramData\ssh\administrators_authorized_keys
Remove-Item -Recurse C:\ProgramData\AdminUpdater
```

## REST API

- **„Pobierz”** odcisk certyfikatu i porównaj go z konsolą Veeama (albo `https://<adres>:9419` w przeglądarce); panel ufa tylko temu certyfikatowi.
- Panel tylko czyta. Hasło zostaje na zaszyfrowanym dysku urządzenia i nigdy nie wraca do przeglądarki.

## Odczyt

- Pełny odczyt co **15 minut** (do zmiany, 5–1440 min; historia sesji 7–120 dni, domyślnie 30); „co trwa teraz” co **1–2 minuty**.
- Zakładka **Źródła**: stan, ostatni odczyt; **Testuj**, **Odczytaj teraz**, **Ustawienia…**, **Wstrzymaj / Wznów**, **Usuń źródło**. Źródło, które przestało odpowiadać, trafia do [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md).
- Zakładka **Dziennik komunikacji**: każde zapytanie — czas, zapytanie, kod, czas trwania, błąd. Bez haseł i tokenów.

## Zadania stają się oknami tygodnia

- Z harmonogramu zadania (codziennie, dni tygodnia, miesięcznie, co N godzin albo dni, ciągle), z łańcucha **„po zadaniu X”** albo z historii sesji.
- **Długość** = 90. percentyl przebiegów z ostatnich 30 dni **+ 10 minut**; zadanie nigdy niewidziane w działaniu liczy się jako godzina. Godziny są przeliczane na strefę panelu.
- **Zakres** (zakładka Zadania, ostatnia kolumna): **maszyny z zadania** (domyślnie dla kopii, replik, zadań agentów) · **wszystko w lokalizacji** (w tych grupach hostów nic nie rusza) · **nic — tylko podgląd** (domyślnie dla kopii kopii).

## Dopasowanie maszyn

- Hyper-V po identyfikatorze maszyny, Proxmox po VMID, inaczej po **nazwie** i hoście.
- Pewne dopasowanie działa od razu; dopasowanie **tylko po nazwie** czeka na **„Potwierdź”**, ale do tego czasu i tak chroni maszynę.
- Obiekt można ręcznie **przypiąć** do innej maszyny albo oznaczyć jako **„nie nasza maszyna”**; „Dopasowanie automatyczne” to cofa.

## Tuż przed startem

Jeśli sesja Veeama pracuje akurat na tej maszynie, aktualizacja **czeka** (Zdarzenia: „aktualizacja odłożona do końca kopii”). Zakładka **Teraz** pokazuje trwające sesje. Na [wykresie tygodnia](PL-Plan-tygodnia-i-planer.md) okna Veeama są zielone.

Jeszcze nie: **zadania na taśmę**.

**Zobacz też:** [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md) · [Hosty Hyper-V](PL-Hosty-Hyper-V.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)

---
[Spis treści](PL-Start.md)
