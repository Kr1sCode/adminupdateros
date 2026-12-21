# Bezpieczeństwo i NIS2

Co chroni adminupdater i co musisz zrobić sam. Ta strona pomaga przy analizie ryzyka; nie jest certyfikatem zgodności.

## Co jest chronione

**Na hostach**
- Zgody i limity (aktualizacja i restart hosta, włączanie maszyn, limity migawek) ustawia się **na hoście**. Panel nie może ich zmienić.
- Panel może wykonać tylko czynności, na które host pozwala, i tylko z adresu panelu.
- Hyper-V: poświadczenia gości są przechowywane tylko na hoście, zaszyfrowane.

**Panel**
- AdminUpdaterOS nie ma powłoki; z sieci dostępny jest tylko HTTPS (443; port 80 tylko przekierowuje). SSH awaryjne włącza się z konsoli maszyny dla jednego adresu, jednego klucza i na ograniczony czas, i jest rejestrowane. Dysk danych jest zaszyfrowany TPM 2.0 maszyny — kto kontroluje hiperwizor, kontroluje ten TPM, więc ogranicz dostęp do konsoli i ustawień maszyny.
- Hasła po zapisaniu nie są już nigdy pokazywane (konta, SMTP, Veeam).
- Każde konto loguje się hasłem i **TOTP**. Zmiany kont, zasad, HTTPS i aktualizacji wymagają ponownego podania hasła.
- Każde logowanie i zmiana trafia do **dziennika audytu**, z łańcuchem skrótów pokazującym zmieniony wpis; wysyłaj go do syslog/SIEM, gdzie nie da się go przepisać.

**Aktualizacje**
- Aktualizacje panelu i nowe wersje bramki są **podpisane** przez autora; niepodpisane i starsze wersje są odrzucane. Nieudana aktualizacja panelu wycofuje się sama. Odciski kluczy podpisujących: [Keys](Keys.md).

## Ochrona danych i połączenia wychodzące

Panel działa w całości w Twoim środowisku: bez serwera licencyjnego i bez telemetrii. Producent nie otrzymuje ani nie przetwarza Twoich danych i nie ma dostępu do Twojej instalacji, więc umowa powierzenia przetwarzania nie jest potrzebna. Zanim wyślesz producentowi zgłoszenie błędu albo fragment dziennika, zamaskuj dane osobowe.

Z czym łączy się urządzenie:

| Dokąd | Po co | Kiedy | Kto ustawia |
|---|---|---|---|
| `github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com` (HTTPS) | własne aktualizacje systemu | co godzinę i gdy sprawdzasz w konsoli | urządzenie |
| serwery czasu (NTP, UDP 123) | zegar (potrzebny do TOTP i certyfikatów) | stale | ustawienia sieci (DHCP albo konsola); gdy brak — pula Debiana `*.debian.pool.ntp.org` |
| serwery nazw (DNS) | nazwy hostów i GitHuba | w razie potrzeby | ustawienia sieci; gdy brak — 9.9.9.9 i 1.1.1.1 |
| Twoje hosty Proxmox / Hyper-V (SSH, API Proxmoksa) | zaplanowane aktualizacje | według harmonogramu | Ty (Infrastruktura) |
| Twój serwer poczty, SIEM / syslog, serwer Veeam | powiadomienia, dziennik audytu, okna kopii | gdy skonfigurowane | Ty (Ustawienia) |

Nic więcej. Aby urządzenie nie wychodziło do internetu poza aktualizacjami, przepuść w zaporze tylko pierwszy wiersz (oraz swoje serwery czasu i DNS). Urządzenie bez dostępu do GitHuba działa dalej, tylko się nie aktualizuje.

## Zgłaszanie podatności i aktualizacje bezpieczeństwa

- **Podatność zgłaszaj poufnie:** GitHub → to repozytorium → **Security → Report a vulnerability** albo przez kontakt na [www.krzysztofgawkowski.pl](https://www.krzysztofgawkowski.pl). Nigdy w publicznym zgłoszeniu.
- **Co się dzieje:** potwierdzenie w ciągu 2 dni roboczych i ocena; poprawka albo obejście — dla poważnego problemu w ciągu 14 dni — publikowane z komunikatem bezpieczeństwa i wpisem w historii zmian oznaczonym **Bezpieczeństwo**. Zgłaszający jest wymieniany, chyba że nie chce.
- **Aktywnie wykorzystywane podatności i poważne incydenty** dotyczące produktu są zgłaszane organom zgodnie z unijnym aktem o cyberodporności (od 11 września 2026), a użytkownicy są informowani komunikatami i w historii zmian.
- **Aktualizacje bezpieczeństwa** są publikowane kanałem aktualizacji co najmniej do **31 grudnia 2031** (koniec okresu wsparcia), także dla systemu bazowego: każde wydanie jest budowane z aktualnych wtedy poprawek bezpieczeństwa Debiana 13. Poprawiane jest tylko najnowsze wydanie — najpierw zaktualizuj.
- Każde wydanie wymienia swoje składniki (SBOM, `SOURCES.txt`) i jest podpisane; zob. [Keys](Keys.md).

## Co musisz zrobić

**Konta i TOTP**
1. Zostaw włączone **TOTP wymagany**. Każda osoba ma własne konto z najniższą potrzebną rolą ([Konta, role i logowanie](PL-Konta-role-i-logowanie.md)).
2. Najlepiej chroń konta z rolą Administrator; to najcenniejszy cel. Kody odzyskiwania TOTP i klucz odzyskiwania dysku trzymaj offline.

**Dostęp z sieci**
3. Nie wystawiaj panelu do internetu. Używaj go tylko przez HTTPS i nie odblokowuj logowania po HTTP.
4. Ogranicz w Proxmoksie/Hyper-V, kto może otworzyć konsolę maszyny panelu. SSH awaryjne otwieraj tylko wtedy, gdy jest potrzebne.
5. Wpuszczaj panel tylko na hosty, którymi ma zarządzać. Na każdym hoście zostaw ograniczenie do adresu panelu, sensowne limity migawek i `allow_power_on = off`, jeśli nie jest potrzebne ([Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md)).

**Aktualizacje**
6. Nie wyłączaj automatycznej aktualizacji (nie zostawiaj „Wstrzymaj wszystko”). Zanim klikniesz **Zatwierdź wersję**, przeczytaj zmiany.

**Kopie zapasowe i dzienniki**
7. Rób kopię maszyny panelu i regularnie eksportuj ustawienia (Ustawienia → Kopia ustawień). Klucz odzyskiwania dysku przechowuj razem z dokumentacją kopii.
8. Wysyłaj dziennik audytu do SIEM/syslog; przechowuj go tak długo, jak wymaga Twoja polityka (zalecane co najmniej 24 miesiące). Jako dowody dla NIS2 użyj dziennika audytu i [okresowego raportu PDF](PL-Powiadomienia.md#raport-okresowy-pdf).

**Przy podejrzeniu przejęcia**
9. Wyłącz maszynę panelu. Usuń hosty w Infrastrukturze (albo ręcznie usuń klucz panelu na hostach). Przejrzyj dziennik audytu w SIEM i skontaktuj się ze [wsparciem](PL-Wsparcie.md).

**Zobacz też:** [Konta, role i logowanie](PL-Konta-role-i-logowanie.md) · [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md) · [Powiadomienia i raport okresowy](PL-Powiadomienia.md)

---
[Spis treści](PL-Start.md)
