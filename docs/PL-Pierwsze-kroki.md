# Pierwsze kroki

1. **Logowanie.** Kontem Proxmoksa hosta (np. `root@pam`, z TOTP) albo kontem panelu z hasłem — kolejne osoby i role dodasz w Ustawienia → Konta. Włącz TOTP i zapisz kody odzyskiwania (rozdział „Konta, role i logowanie”).
2. **Dodaj host** (Infrastruktura → „Dodaj host Proxmox” albo „Dodaj host Hyper-V”): podaj adres, porównaj odcisk klucza hosta, wybierz maszyny, które panel może aktualizować, i sposób wpuszczenia panelu (hasło roota jednorazowo, komenda do wklejenia, skrypt albo klucz już wgrany). W klastrze pozostałe węzły dodasz jednym kliknięciem.
3. **Białą listę** najwygodniej ustawić „według tagu Proxmoksa” — patrz rozdział *Biała lista hosta*.
4. **Włącz aktualizacje** maszyn (Maszyny → zaznacz → „Włącz aktualizacje”) i ustaw im termin albo kliknij Harmonogram → „Zaproponuj harmonogram”.
5. Ustaw **powiadomienia** e-mail.

---
← [Jak to działa](PL-Jak-to-dziala.md) · [Spis treści](PL-Start.md) · [Maszyny](PL-Maszyny.md) →
