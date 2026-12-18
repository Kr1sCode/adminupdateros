# Kopie zapasowe: Veeam

Hyper-V nie ma własnego harmonogramu kopii, a na Proxmoksie kopie często robi Veeam, nie vzdump. Dlatego panel czyta zadania prosto z serwera **Veeam Backup & Replication** (VBR) — menu **Kopie zapasowe** — i nie układa aktualizacji ani migawek w ich oknach.

### Dwie drogi odczytu serwera VBR

**PowerShell przez SSH** (zalecana) — działa w **każdej wersji, także w Community Edition**.

- Kopie zapasowe → „Dodaj serwer Veeam” → *PowerShell przez SSH*: adres, konto Windows (administrator serwera Veeam), „Pobierz” klucz SSH hosta i porównaj jego odcisk z serwerem (`ssh-keygen -lf C:\ProgramData\ssh\ssh_host_ed25519_key.pub`).
- „Pokaż komendę do wklejenia” i uruchom ją **raz** na serwerze VBR, w PowerShellu **jako Administrator**. Komenda w razie potrzeby włącza wbudowany serwer OpenSSH, zapisuje skrypt tylko do odczytu w `C:\ProgramData\AdminUpdater` (ze sprawdzeniem SHA-256, dostęp tylko Administratorzy i SYSTEM) i dodaje **jeden** wpis dla **osobnego klucza SSH panelu do Veeama**: ten klucz może uruchomić wyłącznie skrypt odczytu (bez powłoki, bez przekierowań) i tylko z adresu panelu, gdy jest ustawiony w Infrastruktura → „Ogranicz do adresu panelu” (bez niego okno ostrzega, że klucz działałby z każdego adresu).
- Skrypt wypisuje zadania, harmonogramy, łańcuchy „po zadaniu”, obiekty, sesje i trwające zadania; w Veeamie niczego nie zmienia.

**REST API** (port 9419) — VBR 12 lub 13 (także Veeam Software Appliance 13), tylko z **licencją płatną lub próbną**. Community Edition blokuje REST API i odpowiada „License restrictions apply”.

- Wystarczy konto Veeama z rolą **Backup Viewer** — może czytać, niczego nie zmieni. Poza logowaniem panel wysyła wyłącznie zapytania GET.
- „Pobierz” odcisk certyfikatu (SHA-256) i porównaj go z certyfikatem w konsoli Veeama (albo w przeglądarce pod `https://<adres>:9419`). Panel ufa tylko temu przypiętemu odciskowi.
- Hasło zostaje na zaszyfrowanym dysku danych urządzenia i nigdy nie wraca do przeglądarki.

### Odczyt

Pełny odczyt co 15 minut (do zmiany, 5–1440 min; historia sesji 7–120 dni, domyślnie 30), stan „co trwa teraz” co 1–2 minuty. Zakładka Źródła: stan, ostatni odczyt i akcje **Testuj**, **Odczytaj teraz**, **Ustawienia…**, **Wstrzymaj / Wznów**, **Usuń źródło**.

Zakładka **Dziennik komunikacji** wypisuje każde zapytanie do serwerów Veeam: czas, zapytanie, kod HTTP, czas odpowiedzi, błąd. Hasła ani tokeny nie są zapisywane.

### Zadania stają się oknami tygodnia

- Z **harmonogramu** zadania (codziennie, dni tygodnia, miesięcznie, co N godzin albo dni, ciągle).
- Z łańcucha **„po zadaniu X”**: okno zaczyna się tam, gdzie kończą się przebiegi X.
- Gdy harmonogramu nie da się odczytać: **z historii sesji**.
- **Długość** = 90. percentyl (p90) prawdziwych przebiegów z ostatnich 30 dni **+ 10 minut**; zadanie, którego nigdy nie widziano w działaniu, liczy się jako godzina.
- Godziny są przeliczane ze strefy czasowej serwera VBR na strefę panelu.

### Co blokuje okno (zakres dla każdego zadania)

Zakładka Zadania, ostatnia kolumna:

- **maszyny z zadania** — domyślnie dla kopii, replik i zadań agentów: czekają tylko aktualizacje i migawki tych maszyn;
- **wszystko w lokalizacji** — w oknie zadania nic nie rusza w grupach hostów, na których są maszyny z zadania (jak okno vzdump);
- **nic — tylko podgląd** — domyślnie dla kopii kopii, które czytają tylko repozytorium.

### Dopasowanie maszyn

Zakładka Dopasowanie maszyn: obiekty Veeama są dopasowywane do maszyn panelu — **Hyper-V** po identyfikatorze maszyny (VMId), **Proxmox** po numerze VMID, inaczej po **nazwie** i hoście.

- Pewne dopasowanie działa od razu. Dopasowanie **tylko po nazwie** czeka na **„Potwierdź”** — do tego czasu i tak chroni maszynę (odłożona aktualizacja jest bezpieczniejsza niż kolizja z kopią).
- Obiekt można ręcznie **przypiąć** do innej maszyny albo oznaczyć jako **„nie nasza maszyna”**. „Dopasowanie automatyczne” cofa ręczny wybór.

### Tuż przed startem

Panel sprawdza stan na żywo: jeśli sesja Veeama pracuje akurat na tej maszynie (np. kopia trwa dłużej niż zwykle), aktualizacja **czeka**, a w Zdarzeniach pojawia się „aktualizacja odłożona do końca kopii”. Zakładka **Teraz** pokazuje trwające sesje i przetwarzane maszyny.

### Na wykresie tygodnia

Harmonogram pokazuje okna Veeama **na zielono**. Zaplanowaną aktualizację, która koliduje z oknem jej maszyny, panel wypisuje nad wykresem; planer układa nowe terminy poza tymi oknami.

### Jeszcze nie

**Zadania na taśmę** nie są jeszcze odczytywane.

---
← [Plan tygodnia i planer](PL-Plan-tygodnia-i-planer.md) · [Spis treści](PL-Start.md) · [Przebieg aktualizacji](PL-Przebieg-aktualizacji.md) →
