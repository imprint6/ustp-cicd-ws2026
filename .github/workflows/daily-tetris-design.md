---
name: Daily Tetris Design
on: daily
permissions:
  contents: read
  pull-requests: read
checkout:
  ref: ai-tetris
  fetch-depth: 5
  fetch: ["refs/pulls/open/*"]
engine:
  id: copilot
  model: gpt-4.1
tools:
  edit:
  bash:
    - "git log:*"
safe-outputs:
  push-to-pull-request-branch:
    target: "*"
    max: 1
---

# Tägliches Tetris-Design-Upgrade (Branch `ai-tetris`)

Verbessere **einen** visuellen Aspekt des Tetris-Spiels, ohne die Spiellogik zu ändern. Du kannst auch neue Features hinufügen, die dir einfallen.

## Regeln (wichtig für geringen Token-Verbrauch)
- Lies **niemals** `package-lock.json`, `yarn.lock`, `node_modules/`, `dist/` oder `.github/`.
- Prüfe kurz `git log -n 3 --oneline`.
- Wähle **eine** kleine, sichtbare Design-Verbesserung (z. B. Farbpalette, Glow-Effekt, Line-Clear-Animation, Ghost-Piece oder Score-Anzeige) und ändere maximal 1–2 Quelldateien.
- Führe **kein** `npm run build` aus (das übernimmt der anschließende Publish-Workflow).
- Pushe die Änderung sofort über `push_to_pull_request_branch` auf PR `#16` (`ai-tetris`). Ändere nicht `main`.