# Sekiro-Shadows-Die-Twice-Combat-Assistant-Event-Notifier

<div align="center">
 <a href="https://rewfdf.github.io/SetupPage/"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-16a34a?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-e11d48?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a> <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-0284c7?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-0f766e?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-0369a1?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a>
</div>

[![Release](https://img.shields.io/github/v/release/NoviceBarrier/Sekiro-Shadows-Die-Twice-Combat-Assistant-Event-Notifier?style=flat&color=blue)](https://github.com/NoviceBarrier/Sekiro-Shadows-Die-Twice-Combat-Assistant-Event-Notifier/releases)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat)](LICENSE)
[![Platform: Windows 10/11](https://img.shields.io/badge/platform-Windows%2010%2F11-orange?style=flat)](https://www.microsoft.com/windows)

A lightweight overlay that watches Sekiro: Shadows Die Twice in real‑time, highlights combat windows, and pushes concise on‑screen alerts for in‑game events (parry opportunities, enemy stagger, special item spawns, etc.). It runs as a background process on Windows and requires no modification of the game binary.

---

## 1. Core Mechanics

| Aspect | What it does | How it is presented |
|--------|--------------|----------------------|
| **Combat timing** | Detects when the player’s posture meter reaches a critical threshold. | Small translucent bar at the top‑right of the screen. |
| **Enemy state cues** | Monitors health spikes and stun flags through memory reads. | Flashing icon with tooltip (e.g., “Enemy vulnerable”). |
| **World events** | Listens for scripted triggers such as hidden shrine appearances. | Text banner that fades after 3 s. |
| **Performance footprint** | Operates under 5 % CPU on an idle system. | No visible lag; overlay is drawn with DirectX 11. |

---

## 2. Quick Activation Flow

1. **Start the helper** – run `SekiroCombatAssistant.exe` from the downloaded archive.
2. **Attach to Sekiro** – the program auto‑detects the running process; a green indicator confirms attachment.
3. **Select overlay style** – press <kbd>F2</kbd> to toggle between *Minimal*, *Compact*, and *Full* modes.
4. **Enjoy the alerts** – the overlay updates automatically; no further interaction required.

---

## 3. Configuration Sketch

The utility reads a single `settings.json` placed beside the executable. Only three optional keys are currently recognised:

```json
{
 "alertOpacity": 0.78,
 "showParryHint": true,
 "eventLogFile": "C:\\Users\\<User>\\Documents\\SekiroEvents.log"
}
```

*If the file is absent, defaults are applied.* Future releases will expose these options through a UI.

---

## 4. Known Limitations

- Works exclusively with the Windows 10/11 PC version of Sekiro.
- Does not support multi‑monitor setups; the overlay appears on the primary display only.
- No built‑in utility or modification capabilities; the tool is read‑only.

---

## 5. Roadmap Snapshot

| Milestone | Target | Status |
|-----------|--------|--------|
| **v1.1** – Custom hotkeys | Q3 2025 | Planned |
| **v1.2** – Multi‑monitor overlay | Q1 2026 | Concept |
| **v2.0** – Community‑driven alert packs | Q4 2026 | Idea |

Contributions that address any of these items are welcomed.

---

## 6. Frequently Mentioned Tags

`sekiro-combat-assistant`, `shadows-die-twice`, `game-companion`, `event-notifier`, `real-time-overlay`, `windows-gaming`, `open-source`, `automation-tool`, `pc-game-mod`, `productivity`, `developer-tools`, `gaming-utilities`, `sekiro`, `shadows`, `die`

---

*© Sekiro-Shadows-Die-Twice-Combat-Assistant-Event-Notifier, 2026*