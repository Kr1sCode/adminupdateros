# NIS2: środki i analiza ryzyka

adminupdater ma uprawnienia do aktualizowania i restartowania serwerów, więc sam jest elementem bezpieczeństwa infrastruktury. Poniżej: jak wspiera środki z art. 21 dyrektywy NIS2 i co pozostaje po stronie organizacji. To pomoc przy analizie ryzyka, nie certyfikat zgodności.

### Środki z art. 21 ust. 2 — co daje panel

- **(a) analiza ryzyka, (e) bezpieczeństwo systemów** — terminowe łatanie floty: harmonogramy, okna serwisowe omijające kopie, migawka przed zmianą, test działania i wycofanie, raporty i alarmy o zaległościach.
- **(b) obsługa incydentów, art. 23 zgłaszanie** — dziennik audytu z łańcuchem skrótów (kto, co, kiedy, skąd, wynik — także odmowy i nieudane logowania), wysyłka do SIEM, retencja 12–120 mies.; `adminupdater audit verify` potwierdza nienaruszalność.
- **(c) ciągłość działania** — migawki przed aktualizacją, automatyczny powrót (poza kontrolerami domeny), panel rozpoznaje swoje repliki DR i nigdy ich nie rusza.
- **(d) łańcuch dostaw** — podpisane wydania z manifestem wersji, instalator i aktualizacja odrzucają niepodpisane i starsze paczki, obraz Docker z SBOM i podpisem cosign.
- **(i) kontrola dostępu** — role, zasada najmniejszych uprawnień (Operator, Tylko odczyt), ponowne uwierzytelnienie przy zmianach, sesje z wylogowaniem po bezczynności, lista i zamykanie sesji.
- **(j) MFA** — TOTP z kodami odzyskiwania; zasada „TOTP wymagany” obejmuje administratorów i operatorów, także z kont Proxmoksa (TFA Proxmoksa albo TOTP panelu).
- **(h) kryptografia** — HTTPS, Ed25519 dla wydań i kluczy SSH, przypięte certyfikaty i klucze hostów, DPAPI dla poświadczeń gości.

### Analiza ryzyka: co może przejęty panel

- **Nie może**: uruchomić dowolnego kodu na hoście (host wykonuje tylko zatwierdzoną bramkę), zmienić zgód ani limitów hosta, zrestartować hosta bez zgody, włączyć wyłączonej maszyny bez zgody, usunąć cudzych migawek, użyć hosta do rozsyłania poczty, połączyć się z hostem spoza adresu w `from=`.
- **Może** (na hostach, na które go wpuszczono): zaktualizować i zrestartować ich maszyny, tworzyć i usuwać migawki panelu (w limitach hosta), wymusić wycofanie do migawki przez nieudany test działania (utrata zmian z okna aktualizacji). To ryzyko świadomie przyjęte — białą listę hosta usunięto w 0.4.4, więc ograniczaj je wyborem hostów, na które wpuszczasz panel, i limitami hosta (`allow_power_on`, limity migawek, `from=`).
- **Ryzyka resztkowe**: „Zatwierdź wersję” to skrypt z panelu — czytaj wydruk zmian przed uruchomieniem; konto administratora panelu z rolą Administrator jest najcenniejszym celem — wymagaj TOTP.

### Do zrobienia po stronie organizacji

1. Włącz „TOTP wymagany dla administratorów i operatorów” i nadaj ludziom najniższe potrzebne role.
2. Ustaw wysyłkę dziennika audytu do SIEM/syslog i retencję zgodną z polityką (zalecane ≥ 24 mies.).
3. Panel tylko przez HTTPS (proxy z certyfikatem albo własny certyfikat); logowanie po HTTP zablokowane.
4. `allow_power_on = off`, sensowne limity migawek; `from=` na każdym hoście; wpuszczaj panel tylko na hosty, których maszynami ma zarządzać.
5. Kopie zapasowe maszyny panelu (zachowaj klucz odzyskiwania dysku — dane są zaszyfrowane TPM maszyny); plan reakcji: przy podejrzeniu przejęcia — wyłącz panel, w Infrastrukturze „Usuń host” albo ręcznie usuń wpis klucza z `authorized_keys` hostów, sprawdź `adminupdater audit verify` i dziennik audytu w SIEM.
6. Nie wyłączaj automatycznej aktualizacji urządzenia (nie zostawiaj włączonego „Wstrzymaj wszystko”; stan pokazuje Ustawienia → Wersja) i zatwierdzaj nowe wersje bramki po przeczytaniu zmian.

---
← [Bezpieczeństwo](PL-Bezpieczenstwo.md) · [Spis treści](PL-Start.md) · [Wiersz poleceń](PL-Wiersz-polecen.md) →
