# Dual Bridge — macOS AI & Terminal Split-Pane Desktop App

![Dual Bridge Banner](assets/banner.png)

A keyboard-first macOS desktop application built with **Tauri v2**, **Rust (`portable-pty`)**, **React**, and **TypeScript** that pairs a multi-tab native terminal with your existing browser-based AI chats (**Gemini**, **ChatGPT**, **Claude**, and **Copilot**) in one split-pane window.

No extra API keys or per-token billing required—use the AI web subscriptions you already have.

---

## Why Dual Bridge?

When "vibe coding" with web-based AI tools, the biggest bottleneck isn't the model—it's the constant alt-tabbing and copy-paste loop between the terminal and the browser. Dual Bridge eliminates that friction with one-keystroke bridging inside a single lightweight native macOS app.

## Key Features

* **Multi-AI Split View:** Dedicated locked tabs for **Gemini**, **ChatGPT**, **Claude**, and **Copilot** alongside a separate unrestricted **URL** tab for general browsing.
* **Keyboard-First Bridge:** Send terminal output directly to AI chat, cycle through AI-generated code blocks, and pull commands back into the terminal to execute immediately.
* **Native Multi-Tab Terminal:** Full unrestricted local shell (`portable-pty`) with dynamic SSH/hostname tab labels (`1: hostname`), `Cmd + T` / `Cmd + 1..9` tab switching, and draggable split resizing.
* **Lightweight Native Footprint:** Built with Tauri v2 and macOS WebKit—no bundled Chromium/Electron bloat.

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Opt + →` | Send active terminal output to the AI web pane |
| `Opt + ←` | Pull selected code block from AI web pane to terminal & run |
| `Shift + ↑` | Switch focus between Terminal and AI web pane |
| `Cmd + Opt + ↑ / ↓` | Cycle through AI-generated code blocks |
| `Cmd + T` | Open a new terminal tab |
| `Cmd + 1..9` | Switch terminal tabs |

## System Requirements

* **OS:** macOS (Apple Silicon & Intel)
* **Distribution:** Direct signed/notarized `.dmg` download (distributed outside the Mac App Store so the local PTY terminal keeps full shell, Git, and SSH access without App Sandbox restrictions)

## Feedback & Feature Requests

Please open a **GitHub Issue** in this repository to report bugs, suggest shortcuts, or vote on upcoming features.

## License

Copyright © 2026 Herman Ng. All rights reserved. See [LICENSE](LICENSE).
