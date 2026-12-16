# Aktualizacja i restart hostów

Aktualizacja hostów → harmonogram aktualizacji hosta Proxmox (bezpieczna albo pełna — `full-upgrade`) i restartu. Host musi na to **zezwolić** w swoich ustawieniach (domyślnie wyłączone).

Restart odbywa się tylko, gdy host go wymaga (np. nowe jądro), nie trwają zadania Proxmoksa, kopie, `zfs send`, scrub ani apt; w klastrze jest kworum, wszystkie węzły działają co najmniej 30 min i **restartuje się jeden węzeł naraz**. Zawsze jako ostatnie zadanie partii. Gdy warunek nie jest spełniony, restart jest odkładany do końca okna.

---
← [Migawki](PL-Migawki.md) · [Spis treści](PL-Start.md) · [Hosty Hyper-V](PL-Hosty-Hyper-V.md) →
