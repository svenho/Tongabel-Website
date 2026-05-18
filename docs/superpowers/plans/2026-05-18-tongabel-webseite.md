# Tongabel Webseite Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Eine einzelne `index.html`-Seite mit einem großen Button, der per Web Audio API einen D4-Sinuston (293,66 Hz, 10 Sekunden) abspielt und beim zweiten Klick wieder stoppt.

**Architecture:** Alle Logik in einer einzigen `index.html` ohne externe Abhängigkeiten. CSS-Flexbox zentriert den Button. JavaScript mit Web Audio API erzeugt und steuert den Ton.

**Tech Stack:** HTML5, CSS3, Web Audio API (nativ im Browser)

---

### Task 1: HTML-Grundstruktur

**Files:**
- Create: `index.html`

- [ ] **Step 1: `index.html` anlegen**

```html
<!DOCTYPE html>
<html lang="de">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Tongabel</title>
  <style>
    *, *::before, *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html, body {
      height: 100%;
    }

    body {
      background-color: #111;
      display: flex;
      justify-content: center;
      align-items: center;
    }

    #ton-button {
      width: 50vmin;
      height: 50vmin;
      border-radius: 50%;
      border: none;
      background-color: #2a2a2a;
      color: #e0e0e0;
      font-size: 5vmin;
      cursor: pointer;
      touch-action: manipulation;
      user-select: none;
      transition: background-color 0.1s;
    }

    #ton-button:active {
      background-color: #3a3a3a;
    }

    #ton-button.spielt {
      background-color: #1a3a2a;
    }
  </style>
</head>
<body>
  <button id="ton-button">D</button>

  <script>
    // Wird in Task 2 ergänzt
  </script>
</body>
</html>
```

- [ ] **Step 2: Im Browser öffnen und prüfen**

```bash
open /Users/svenho/Projekte/Tongabel/Website/index.html
```

Erwartet: Dunkle Seite, großer runder Button mit „D" zentriert sichtbar. Kein Ton-Verhalten noch vorhanden.

---

### Task 2: Web Audio API – Ton-Logik

**Files:**
- Modify: `index.html` (den `<script>`-Block ersetzen)

- [ ] **Step 1: Ton-Logik in den `<script>`-Block schreiben**

Den Kommentar `// Wird in Task 2 ergänzt` durch folgenden Code ersetzen:

```javascript
(function () {
  const button = document.getElementById('ton-button');
  let audioCtx = null;
  let oscillator = null;
  let gainNode = null;
  let stopTimeout = null;

  function stopTon() {
    if (!oscillator) return;

    // Sanftes Fade-out über 0,3 Sekunden
    gainNode.gain.setTargetAtTime(0, audioCtx.currentTime, 0.1);

    const osc = oscillator;
    const ctx = audioCtx;
    setTimeout(function () {
      try { osc.stop(); } catch (e) { /* bereits gestoppt */ }
    }, 400);

    oscillator = null;
    gainNode = null;

    if (stopTimeout) {
      clearTimeout(stopTimeout);
      stopTimeout = null;
    }

    button.classList.remove('spielt');
    button.textContent = 'D';
  }

  function startTon() {
    // AudioContext beim ersten Nutzer-Klick erzeugen (Browser-Anforderung)
    if (!audioCtx) {
      audioCtx = new (window.AudioContext || window.webkitAudioContext)();
    }
    if (audioCtx.state === 'suspended') {
      audioCtx.resume();
    }

    gainNode = audioCtx.createGain();
    gainNode.gain.value = 0.5;
    gainNode.connect(audioCtx.destination);

    oscillator = audioCtx.createOscillator();
    oscillator.type = 'sine';
    oscillator.frequency.value = 293.66; // D4
    oscillator.connect(gainNode);
    oscillator.start();

    button.classList.add('spielt');
    button.textContent = '■';

    // Nach 10 Sekunden automatisch stoppen
    stopTimeout = setTimeout(stopTon, 10000);
  }

  button.addEventListener('click', function () {
    if (oscillator) {
      stopTon();
    } else {
      startTon();
    }
  });
}());
```

- [ ] **Step 2: Im Browser testen**

```bash
open /Users/svenho/Projekte/Tongabel/Website/index.html
```

Folgende Szenarien manuell prüfen:

1. Button klicken → Ton startet, Button zeigt „■", Hintergrund wird leicht grünlich
2. Erneut klicken → Ton stoppt sofort, Button zeigt wieder „D"
3. Button klicken und 10 Sekunden warten → Ton endet automatisch, Button kehrt zu „D" zurück
4. Seite auf mobilem Gerät oder im Browser-DevTools-Mobilmodus testen (Button muss gut bedienbar sein)

---

### Task 3: Abschluss-Commit

**Files:**
- `index.html`
- `docs/superpowers/specs/2026-05-18-tongabel-webseite-design.md`
- `docs/superpowers/plans/2026-05-18-tongabel-webseite.md`

- [ ] **Step 1: Alle Dateien committen**

```bash
cd /Users/svenho/Projekte/Tongabel/Website
git init
git add index.html docs/
git commit -m "feat: Tongabel Webseite – D4-Sinuston per Button"
```

Erwartet: Commit erfolgreich, keine untracked files übrig.
