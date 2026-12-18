# Pierwsze kroki

Po pierwszym zalogowaniu administratora otwiera się kreator **Pierwsze kroki** (ponownie: Ustawienia → Pierwsze kroki → „Uruchom kreator ponownie”):

1. **Host** — „Dodaj host”: adres (klucz hosta panel pobiera sam — porównaj odcisk i potwierdź go raz) i sposób wejścia: **pobierz i wklej skrypt** na hoście (zalecane; host nie musi widzieć panelu w sieci) albo **login i hasło roota** (tylko gdy SSH hosta przyjmuje hasło bez dodatkowego kodu). Patrz [Infrastruktura](PL-Infrastruktura-hosty-i-lokalizacje.md#dodanie-hosta). W klastrze pozostałe węzły dodasz jednym kliknięciem.
2. **Które maszyny aktualizować** — zaznaczasz na liście i „Zapisz wybór”. Pozostałe są tylko pokazywane i sprawdzane.
3. **Kiedy** — okno serwisowe (np. 01:30–05:00, wszystkie noce); „Zapisz i ułóż harmonogram” rozkłada maszyny sam, omijając kopie zapasowe i prace hosta.
4. **Licencja** — bez licencji 1 host i 5 maszyn; kod instalacji do zamówienia licencji i „Wgraj licencję…”.

Potem: [powiadomienia](PL-Powiadomienia.md) e-mail (własne ustawienia SMTP panelu), [Veeam](PL-Kopie-zapasowe-Veeam.md), jeśli tam robisz kopie, i — jeśli chcesz — kolejne konta (Ustawienia → Konta; włącz TOTP i zapisz kody odzyskiwania).

---
← [Jak to działa](PL-Jak-to-dziala.md) · [Spis treści](PL-Start.md) · [Maszyny](PL-Maszyny.md) →
