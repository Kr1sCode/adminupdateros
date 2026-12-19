# Licencja i wersje

| Wersja | Hosty | Maszyny | Ważność |
|---|---|---|---|
| **Free** (bez licencji) | 1 | 5 | — |
| **Pro 5** | 5 | 100 | 1 rok |
| **Pro 20** | 20 | 500 | 1 rok |
| **Unlimited** | bez limitu | bez limitu | 1 rok |

- **Host** — węzeł Proxmox VE albo host Hyper-V. Klaster 3 węzłów to 3 hosty.
- **Maszyna** — maszyna wirtualna lub kontener z włączonym harmonogramem aktualizacji lub migawek albo
  aktualizowana ręcznie („Aktualizuj teraz”). Maszyny tylko widoczne na liście (wykryte, monitorowane) się nie liczą.

## Firmy informatyczne

Jedna instalacja może obsługiwać infrastrukturę wielu klientów. Hosty i maszyny wszystkich klientów liczą się razem do planu; nie wolno używać kilku instalacji, żeby zmieścić się w limitach (zob. [License](License.md), sekcja 5). Warunki są w [License](License.md); pytania i dobór planu: [Warunki wsparcia](PL-Wsparcie.md).

## Jak uzyskać licencję

1. Zainstaluj AdminUpdaterOS i otwórz **Ustawienia → Licencja**. Skopiuj **kod instalacji** (np. `7K2M-XQ9D-4HTZ-PA3C`).
2. Podaj ten kod przy zamówieniu. Licencja jest wystawiana dla tej jednej instalacji.
3. Otrzymasz mały plik `.aulicense`. W **Ustawienia → Licencja** kliknij **Wgraj licencję…** (administrator) —
   limity znikają od razu, bez restartu. Z wiersza poleceń: `adminupdater license install PLIK`.

Licencja jest podpisana kluczem wydawcy i sprawdzana na samym appliance: AdminUpdater nie łączy się z żadnym
serwerem licencji, więc działa także w sieci bez dostępu do internetu.

## Limity, wygaśnięcie, przeprowadzka

- **Ponad limit nic nie jest usuwane.** Hosty i maszyny dodane najpóźniej są wstrzymane i oznaczone
  *wstrzymany: licencja*; nowych hostów nie da się dodać, a nowych harmonogramów włączyć, dopóki nie zwolni się miejsce.
- **Wygaśnięcie:** panel ostrzega 30 dni wcześniej. Po wygaśnięciu licencja działa jeszcze **30 dni** z ostrzeżeniem,
  potem obowiązują limity wersji darmowej. Przedłużenie = wgranie nowego pliku.
- **Przeprowadzka lub ponowna instalacja:** licencja należy do kodu instalacji. Nowa instalacja (także po ustawieniach
  fabrycznych) ma nowy kod — poproś o ponowne wystawienie licencji. Plik licencji wchodzi do kopii ustawień, ale na
  innej instalacji panel pokaże *wystawiona dla innej instalacji*.
- Wgranie i usunięcie licencji trafiają do dziennika audytu.

**English:** [Licensing and editions](Licensing.md)

---
[Contents](README.md) · [Spis treści](PL-Start.md)
