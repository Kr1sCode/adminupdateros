# Kopie zapasowe: Veeam

Panel czyta zadania z Twojego serwera **Veeam Backup & Replication** (VBR) (menu **Kopie zapasowe**) i nie układa aktualizacji maszyn ani migawek w oknach kopii. Panel tylko czyta; niczego w Veeamie nie zmienia.

## Wybierz sposób połączenia

| Sposób | Działa z | Czego potrzebujesz |
|---|---|---|
| **PowerShell przez SSH** (zalecany) | każda wersja, także Community Edition | jednorazowo uprawnień Administratora na serwerze VBR, aby uruchomić skrypt |
| **REST API** (TCP 9419) | VBR 12/13 (także Veeam Software Appliance 13) z licencją płatną lub próbną; Community Edition odpowiada „License restrictions apply” | konta Veeama z rolą **Backup Viewer** |

## Połączenie przez PowerShell i SSH

Kopie zapasowe → **Dodaj serwer Veeam** → *PowerShell przez SSH*:

1. **Adres panelu:** wypełniony za Ciebie. Zmień go, jeśli między panelem a serwerem VBR jest NAT.
2. Kliknij **„Utwórz skrypt bramki”** i wklej go **raz** do PowerShella **jako Administrator** na serwerze VBR.
3. Kliknij **„Pobierz”**, aby pobrać klucz SSH serwera, i porównaj go z odciskiem wypisanym przez skrypt.

Każdy krok skryptu wypisuje `[ OK ]` albo `[FAIL]` z powodem. Na serwerze VBR skrypt zmienia:

- instaluje **serwer OpenSSH**, jeśli go brak. Bez internetu albo Windows Update najpierw zainstaluj MSI OpenSSH-Win64 z [github.com/PowerShell/Win32-OpenSSH](https://github.com/PowerShell/Win32-OpenSSH). Istniejący serwer OpenSSH zostaje bez zmian;
- umieszcza kolektor tylko do odczytu w `C:\ProgramData\AdminUpdater`;
- dodaje regułę zapory **`AdminUpdater-Veeam-SSH`** (TCP 22, tylko z adresu panelu);
- dodaje jeden wpis klucza SSH o nazwie `adminupdater-veeam`, który może uruchomić tylko kolektor, tylko z adresu panelu;
- na końcu robi próbny odczyt (liczba znalezionych zadań) i wypisuje odcisk klucza serwera.

**Cofnięcie**, w PowerShellu jako Administrator:

```powershell
Remove-NetFirewallRule -Name AdminUpdater-Veeam-SSH
# usuń linię 'adminupdater-veeam' z C:\ProgramData\ssh\administrators_authorized_keys
Remove-Item -Recurse C:\ProgramData\AdminUpdater
```

## Połączenie przez REST API

1. Podaj adres serwera i konto z rolą Backup Viewer.
2. Kliknij **„Pobierz”**, aby pobrać odcisk certyfikatu, i porównaj go z konsolą Veeama (albo otwórz `https://<adres>:9419` w przeglądarce). Panel ufa tylko temu certyfikatowi.

Hasło jest przechowywane tylko na urządzeniu, zaszyfrowane, i nigdy więcej nie jest pokazywane w przeglądarce.

## Zakładka Źródła

- Pokazuje każdy serwer Veeam: stan i czas ostatniego odczytu.
- Przyciski: **Testuj**, **Odczytaj teraz**, **Ustawienia…** (jak często czytać, ile historii trzymać), **Wstrzymaj / Wznów**, **Usuń źródło**.
- Zakładka **Dziennik komunikacji** pokazuje każde zapytanie z wynikiem i błędem, bez haseł i tokenów.

## Jak zadania wpływają na harmonogram

- Każde zadanie Veeama staje się **oknem tygodnia** na [wykresie tygodnia](PL-Plan-tygodnia-i-planer.md) (na zielono). Godziny pochodzą z harmonogramu zadania, z łańcucha „po zadaniu X” albo z wcześniejszych sesji. Długość wynika z ostatnich przebiegów, z zapasem.
- **Zakres** (zakładka Zadania, ostatnia kolumna) decyduje, co okno blokuje:
  - **maszyny z zadania** (domyślnie dla kopii, replik, zadań agentów);
  - **wszystko w lokalizacji** (w tych grupach hostów w czasie okna nie ruszają aktualizacje);
  - **nic — tylko podgląd** (domyślnie dla zadań kopii kopii).
- Tuż przed aktualizacją, jeśli sesja Veeama pracuje na tej maszynie, aktualizacja **czeka** do końca kopii (Zdarzenia: „aktualizacja odłożona do końca kopii”). Zakładka **Teraz** pokazuje trwające sesje.

## Dopasowanie obiektów Veeama do maszyn

- Maszyny Hyper-V i Proxmox są dopasowywane po identyfikatorze, inne po **nazwie** i hoście.
- Dopasowanie **tylko po nazwie** czeka na Twoje **„Potwierdź”**, ale do tego czasu i tak chroni maszynę.
- Obiekt możesz ręcznie **przypiąć** do innej maszyny albo oznaczyć jako **„nie nasza maszyna”**. **„Dopasowanie automatyczne”** to cofa.

## Gdy źródło kopii przestaje działać

Źródło, które przestało odpowiadać, trafia do [Wymaga uwagi](PL-Zdarzenia-i-wymaga-uwagi.md).

1. Otwórz **Kopie zapasowe → Źródła**, kliknij **Testuj** i przeczytaj błąd.
2. Sprawdź nieudane zapytanie w **Dzienniku komunikacji**.
3. Sprawdź typowe przyczyny:
   - serwer VBR albo jego usługi nie działają lub serwer był restartowany;
   - reguła zapory `AdminUpdater-Veeam-SSH` albo port TCP 9419 jest zablokowany lub zmienił się adres panelu (NAT);
   - zmienił się klucz SSH serwera albo certyfikat REST (pobierz i porównaj ponownie);
   - hasło konta REST wygasło albo konto straciło rolę Backup Viewer;
   - Community Edition z REST (użyj PowerShella przez SSH).
4. Napraw i kliknij **Odczytaj teraz**. Jeśli nie udał się sam skrypt, uruchom go ponownie (zob. [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md#veeam-i-e-mail)).
5. Jeśli źródło ma być na jakiś czas wyłączone, użyj **Wstrzymaj** zamiast je usuwać.

**Zobacz też:** [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md) · [Hosty Hyper-V](PL-Hosty-Hyper-V.md) · [Rozwiązywanie problemów](PL-Rozwiazywanie-problemow.md)

---
[Spis treści](PL-Start.md)
