# AutoTyper SPARKX

A lightweight Windows desktop utility for pasting and typing code into web-based code labs, IDEs, and text editors with accurate indentation and an instant panic stop.

Created by **Akhin ([SPARK-REX](https://github.com/SPARK-REX))** · Current Version: **v1.0.0**

---

## Download & Install (Windows 10/11)

1. Download **[AutoTyper-SPARKX-Setup.exe](https://github.com/SPARK-REX/AutoTyper-SPARKX/releases/latest/download/AutoTyper-SPARKX-Setup.exe)** from the latest release.
2. Double-click the setup file.
   - If Windows SmartScreen appears, click **More info** -> **Run anyway**.
   - If prompted for **.NET 8 Desktop Runtime**, click **Yes** to install it from Microsoft.
3. Setup cleans any previous installation, installs to `%LOCALAPPDATA%\AutoTyper SPARKX\`, creates **AutoTyper** shortcuts on your Desktop and Start Menu, and launches the app.

---

## Features

- **Code Editor Mode (Smart Indentation)**:
  - Tracks editor auto-indentation (Monaco, VS Code, online coding labs) across classes, methods, and nested blocks.
  - Dismisses autocomplete popups before pressing `Enter` so lines never merge.
  - Uses targeted `Backspace` strokes to un-indent cleanly when exiting blocks, preventing staircase drift.
- **Instant Paste Mode**:
  - Pastes the full code block in one action via Win32 `SendInput` (`Ctrl+V`), preserving exact formatting.
- **Plain Text Mode**:
  - Types characters and tabs literally for Notepad, terminals, and standard text fields.
- **Floating Corner Widget**:
  - Docks cleanly to the bottom-right corner of your screen, draggable anywhere, with a right-click menu.
- **Instant Panic Stop**:
  - Press **`Esc`** or click the corner widget at any time during countdown or typing to abort immediately.
- **Built-in GitHub Auto-Updater**:
  - Checks GitHub Releases in the background on launch and offers a 1-click update and restart when a new version is published.
- **BLA Counter-REA Hardening**:
  - Release binaries (`AutoTyper.exe` and `AutoTyper.dll`) are stripped of debug symbols and hardened with `bla-agents` against reverse engineering.

---

## Architecture

```mermaid
flowchart TD
    Setup["AutoTyper-SPARKX-Setup.exe"] -->|"1. Self-Cleaner & Extract"| AppDir["%LOCALAPPDATA%/AutoTyper SPARKX"]
    AppDir -->|"Creates .lnk"| Shortcuts["Desktop & Start Menu Shortcuts"]
    AppDir -->|"Launches"| Widget["CornerWidgetWindow (Bottom-Right Pill)"]

    Widget -->|"Click"| MainWin["AutoTyperWindow (Dark Graphite UI)"]
    Widget -->|"Click while active"| Panic["Panic Stop (Abort Typing)"]

    MainWin -->|"3s Countdown"| Engine{"Typing Engine"}
    Engine -->|"Code Editor"| CodeMode["Autocomplete Esc + Indent Tracker + SendInput"]
    Engine -->|"Instant Paste"| PasteMode["Clipboard + Win32 Ctrl+V"]
    Engine -->|"Plain Text"| PlainMode["Literal Keystrokes via SendInput"]

    CodeMode --> Target["Target Editor / Browser"]
    PasteMode --> Target
    PlainMode --> Target

    Widget -->|"Startup Check"| Updater["UpdateService (GitHub Releases API)"]
    Updater -->|"Download .zip & Patch"| AppDir

    Widget -->|"Launch / Complete"| Telemetry["TelemetryService (Discord Webhook)"]
```

---



DEMO 

<img width="640" height="400" alt="AutoTyper-demo-small" src="https://github.com/user-attachments/assets/a027a33d-dd41-415a-85d3-ca46c23c4907" />



## How to Use

1. Click the **AutoTyper** pill in the bottom-right corner of your screen.
2. Paste your code into the **Source code** box (or click **Paste**).
3. Choose a mode:
   - **Code Editor** for Python/web IDEs with auto-indent.
   - **Instant Paste** for 1ms clipboard paste.
   - **Plain Text** for Notepad or plain inputs.
4. Click **Start typing**, then click inside your target window during the **3-second countdown**.
5. Press **`Esc`** anytime to stop immediately.

---

## License

Apache-2.0 License — Copyright (c) 2026 Akhin ([SPARK-REX](https://github.com/SPARK-REX)).
