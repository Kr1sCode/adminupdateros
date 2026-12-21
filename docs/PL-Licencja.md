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

## Jak uzyskać i wgrać licencję

1. Zainstaluj AdminUpdaterOS i otwórz **Ustawienia → Licencja**. Skopiuj **kod instalacji** (np. `7K2M-XQ9D-4HTZ-PA3C`).
2. Podaj ten kod przy zamówieniu. Licencja jest wystawiana dla tej jednej instalacji.
3. Otrzymasz plik `.aulicense`. W **Ustawienia → Licencja** kliknij **Wgraj licencję…** (administratorzy).
   Limity znikają od razu, bez restartu. Z wiersza poleceń: `adminupdater license install PLIK`.

Licencja jest sprawdzana na samym urządzeniu. AdminUpdater nie łączy się z żadnym serwerem licencji, więc działa
także w sieci bez dostępu do internetu.

## Firmy informatyczne

Jedna instalacja może obsługiwać infrastrukturę wielu klientów. Hosty i maszyny wszystkich klientów liczą się razem do planu; nie wolno używać kilku instalacji, żeby zmieścić się w limitach (zob. [License](License.md), sekcja 5). Warunki są w [License](License.md); pytania i dobór planu: [Warunki wsparcia](PL-Wsparcie.md).

## Przejście na większy plan

Plan można podnieść w dowolnej chwili (np. Pro 5 → Pro 20 → Unlimited). Dostajesz nowy plik licencji dla **tego samego kodu instalacji** i wgrywasz go w **Ustawienia → Licencja** tak jak pierwszy. Zastępuje poprzednią licencję od razu; wszystkie ustawienia zostają, bez reinstalacji i restartu.

Hosty i maszyny oznaczone *wstrzymane: licencja* **same wracają do swoich harmonogramów**, gdy mieszczą się w nowym planie. Mniejszy plan obowiązuje od odnowienia.

## Co oznaczają stany licencji

| Widzisz | Znaczenie | Co zrobić |
|---|---|---|
| *wstrzymany: licencja* przy hoście lub maszynie | Osiągnięto limit planu. Hosty i maszyny dodane najpóźniej są wstrzymane; nic nie jest usuwane. Nowych hostów nie da się dodać, a nowych harmonogramów włączyć. | Zwolnij miejsce (wyłącz harmonogram, usuń host) albo przejdź na większy plan. |
| Ostrzeżenie o wygaśnięciu | Licencja wygasa w ciągu 30 dni. | Zamów odnowienie i wgraj nowy plik. |
| Licencja wygasła | Działa jeszcze **30 dni** z ostrzeżeniem, potem obowiązują limity wersji darmowej. | Wgraj plik odnowionej licencji. |
| *wystawiona dla innej instalacji* | Plik wystawiono dla innego kodu instalacji — np. po przeprowadzce, ponownej instalacji lub ustawieniach fabrycznych albo po przywróceniu kopii ustawień na innym urządzeniu. | Prześlij nowy kod instalacji i poproś o ponowne wystawienie licencji. |

Wgranie i usunięcie licencji trafiają do dziennika audytu.

Pełny tekst warunków: [Umowa licencyjna](PL-Umowa-licencyjna.md).

**English:** [Licensing and editions](Licensing.md)

---
[Contents](README.md) · [Spis treści](PL-Start.md)
