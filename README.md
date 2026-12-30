# Lupdate

Automatic Linux update checker and installer with snapshot support.

> Lupdate sta per Linux Update: controlla in automatico il package manager, si apre e ti avvisa quando devi fare un aggiornamento, lo fa lui, ti consiglia il riavvio e crea gli snapshot con il programma che hai già configurato.

## How it works

1. Lupdate checks the system package manager automatically.
2. When updates are available, it opens and notifies you.
3. Before updating, it creates a snapshot using the snapshot tool you have already configured (for example Timeshift or Snapper).
4. It runs the update for you.
5. When the update is done, it recommends rebooting if needed.

## Repository structure

| Folder | Contents |
|---|---|
| `apps/tool/` | Source code of the Lupdate tool |
| `apps/website/` | Lupdate website |
| `docs/` | Documentation |

## Status

- [x] Project description
- [x] Public repository with GPL-3.0 licence
- [ ] Tool source code
- [ ] Website

## Licence

GPL-3.0 — see [LICENSE](LICENSE).
