---
name: Daily Tetris Design
on: daily
permissions:
  contents: read
  pull-requests: read
checkout:
  ref: ai-tetris
  fetch-depth: 10
  fetch: ["refs/pulls/open/*"]
engine:
  id: gemini
  model: gemini-3.5-flash-lite
tools:
  edit:
  bash:
    - "git log:*"
    - "npm test"
    - "npm run build"
safe-outputs:
  push-to-pull-request-branch:
    max: 1
  threat-detection: false
---

# Tägliches Tetris-Design-Upgrade (nur Branch `ai-tetris`)

Verbessere jeden Tag genau **einen** visuellen Aspekt des Tetris-Spiels, ohne die Spiellogik zu beschädigen. Du kannst auch neue Features hinufügen, die dir einfallen.

## Ablauf
1. Prüfe die letzten 5 Commits mit `git log -n 5 --oneline`, um dieselbe Art von Änderung nicht zu wiederholen.
2. Wähle **eine** fokussierte Design-Verbesserung (z. B. Farbpalette, Line-Clear-Animation, Hard-Drop-Effekt, Ghost-Piece oder HUD-Styling) und setze sie sauber um.
3. Falls Build- oder Test-Skripte existieren, führe sie aus und stelle sicher, dass alles fehlerfrei läuft.
4. Pushe die Änderungen ausschließlich über `push_to_pull_request_branch` auf den offenen Draft-PR `#16` (Branch `ai-tetris`). Ändere niemals `main` und erstelle keinen neuen Pull Request.