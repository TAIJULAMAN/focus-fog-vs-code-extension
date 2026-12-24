<div align="center">

<!-- Hero Banner & Header Logo -->
<a href="https://github.com/TAIJULAMAN/focus-fog-vs-code-extension">
  <img src="./assets/logo.png" alt="Focus Fog Logo" width="140" />
</a>

<br />
<br />

<a id="overview"></a>

# Focus Fog — Scope Spotlight for VS Code

**Stay in the flow and focus on what you write — a lightweight Visual Studio Code extension that automatically detects the active code block under your cursor and gently dims surrounding code to eliminate visual distractions.**

<br />

<a id="tech-stack"></a>

<!-- Tech Stack Badges (for-the-badge style) -->

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/MdShahAmanPatwary.focus-fog?style=for-the-badge&logo=visualstudiocode&logoColor=white&label=VS%20Marketplace&color=007ACC)](https://marketplace.visualstudio.com/items?itemName=MdShahAmanPatwary.focus-fog)
[![TypeScript](https://img.shields.io/badge/TypeScript%204.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![VS Code API](https://img.shields.io/badge/VS%20Code%20API-%5E1.75.0-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://code.visualstudio.com/api)
[![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=for-the-badge&logo=eslint&logoColor=white)](https://eslint.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](#license)

<br />

<a id="cta-links"></a>

<!-- Marketplace & CTA Links -->
<p align="center">
  <a href="https://marketplace.visualstudio.com/items?itemName=MdShahAmanPatwary.focus-fog"><b>Install Extension</b></a> &nbsp;•&nbsp;
  <a href="#architecture"><b>Architecture</b></a> &nbsp;•&nbsp;
  <a href="#core-features"><b>Core Features</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/focus-fog-vs-code-extension/issues"><b>Report Bug</b></a> &nbsp;•&nbsp;
  <a href="https://github.com/TAIJULAMAN/focus-fog-vs-code-extension/issues"><b>Request Feature</b></a>
</p>

<br />

<!-- Hero Banner Graphic -->
<img src="./assets/demo.png" alt="Focus Fog Scope Spotlight Demo" width="100%" />

</div>

---

## Table of Contents

- [ Title & Value Proposition](#overview)
- [ Tech Stack Badges](#tech-stack)
- [ Marketplace & CTA Links](#cta-links)
- [ Interface Preview & Usage Example](#interface-preview)
- [ Core Features & Capabilities](#core-features)
  - [ Automatic Scope Detection](#scope-detection)
  - [ Distraction-Free Opacity Fog](#opacity-fog)
  - [ Status Bar & Command Controls](#status-controls)
  - [ Debounced Zero-Lag Engine](#debounce-engine)
- [ Configuration & Commands](#configuration)
- [ Engineering Highlights & Architecture](#architecture)
  - [ System Architecture Overview](#system-architecture)
  - [ Feature & Configuration Matrix](#capability-matrix)
- [ Project Directory Structure](#project-structure)
- [ FAQ & Release Notes](#faq-release-notes)
- [ Developer Info & Socials](#developer-info)
- [ License](#license)

---

<a id="interface-preview"></a>

## Interface Preview & Usage Example

Focus Fog dynamically isolates the innermost function, class, or logical block under your cursor while smoothly dimming surrounding lines.

Imagine working inside a large `UserController.ts` file and clicking inside `updateProfile`:

- **Instantly**, hundreds of lines *above* and *below* the active method fade to `30%` opacity (`0.3`).
- **Your eyes** naturally lock onto the active block without losing overall file structure or context.
- **Move your cursor** to another helper like `validateInputs` and the spotlight shifts automatically after the configured debounce delay.

---

<a id="core-features"></a>

## Core Features & Capabilities

Focus Fog combines native VS Code language intelligence with minimal visual overhead to keep you immersed in deep work.

<a id="scope-detection"></a>

### **Automatic Scope Detection**

- **Native Folding Range Integration**: Uses VS Code's `vscode.executeFoldingRangeProvider` command to resolve logical scopes accurately across languages.
- **Innermost Block Resolution**: Sorts all matching folding ranges enclosing the cursor line and selects the tightest, innermost scope for spotlighting.
- **Language Agnostic**: Works seamlessly with TypeScript, JavaScript, Python, C#, Rust, Go, Java, and any language with folding support.

<a id="opacity-fog"></a>

### **Distraction-Free Opacity Fog**

- **Configurable Dimming**: Applies a clean `TextEditorDecorationType` opacity layer to all lines outside the active block without altering syntax highlighting inside your focus zone.
- **Preserves Context**: Surrounding code remains faintly visible rather than hidden, keeping file orientation intact.

<a id="status-controls"></a>

### **Status Bar & Command Controls**

- **Live Status Bar Indicator**: Displays `$(eye) Fog: On` or `$(eye-closed) Fog: Off` in the bottom-right status bar for instant one-click toggling.
- **Command Palette Integration**: Run `Focus Fog: Toggle` (`focusFog.toggle`) from the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) at any time.

<a id="debounce-engine"></a>

### **Debounced Zero-Lag Engine**

- **Configurable Debounce**: Waits for cursor movement or typing to settle (`focusFog.delay`) before recalculating decorations, preventing flicker during rapid navigation.
- **Live Settings Hot-Reload**: Updating opacity, delay, or enabled state in VS Code settings refreshes active decorations immediately without reloading the editor.

---

<a id="configuration"></a>

## Configuration & Commands

Customize **Focus Fog** via **File > Preferences > Settings** (`Ctrl+,` / `Cmd+,`) and search for `focusFog`, or edit your `settings.json` directly:

| Setting | Type | Default | Description |
| :--- | :---: | :---: | :--- |
| `focusFog.enabled` | `boolean` | `true` | Globally enable or disable the Focus Fog extension. |
| `focusFog.opacity` | `number` | `0.3` | Opacity of dimmed out-of-scope lines (`0.0` invisible to `1.0` full visibility). |
| `focusFog.delay` | `number` | `300` | Debounce delay in milliseconds before updating the fog after cursor movement. |

### Example `settings.json`

```json
{
  "focusFog.enabled": true,
  "focusFog.opacity": 0.2,
  "focusFog.delay": 150
}
```

### Registered Commands

- **`Focus Fog: Toggle`** (`focusFog.toggle`) — Toggle dimming on or off via the Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`) or the Status Bar item.

---

<a id="architecture"></a>

## Engineering Highlights & Architecture

<a id="system-architecture"></a>

### System Architecture Overview

Focus Fog subscribes to VS Code editor selection, active editor, and configuration events, routing updates through a debounce controller before applying inverted range decorations.

```
+-----------------------------------------------------------------------------------+
|                        VS Code Workspace & Editor Events                          |
|   onDidChangeTextEditorSelection | onDidChangeActiveTextEditor | Config Change    |
+-----------------------------------------------------------------------------------+
                                          │
                                          ▼ (Debounced via focusFog.delay)
+-----------------------------------------------------------------------------------+
|                          Scope & Folding Range Resolver                           |
|   vscode.executeFoldingRangeProvider -> Filter Enclosing -> Pick Innermost Scope  |
+-----------------------------------------------------------------------------------+
                                          │
                    ┌─────────────────────┴─────────────────────┐
                    ▼ (Lines Outside Scope)                     ▼ (Toggle State)
+---------------------------------------------+   +---------------------------------+
|         TextEditorDecorationType            |   |       Status Bar Manager        |
|   Applies focusFog.opacity Above & Below    |   |   Fog: On / Fog: Off Indicator  |
+---------------------------------------------+   +---------------------------------+
```

<a id="capability-matrix"></a>

### Feature & Configuration Matrix

| Capability | Behavior When Enabled | Behavior When Disabled | Customizable Via |
| :--- | :---: | :---: | :--- |
| **Active Scope Spotlight** | Keeps innermost block at `1.0` opacity | Full file at `1.0` opacity | `focusFog.enabled` |
| **Surrounding Code Fog** | Dimmed to configured opacity | Decorations cleared | `focusFog.opacity` |
| **Cursor Debounce** | Delays decoration re-render | Idle | `focusFog.delay` |
| **Status Bar Toggle** | Shows `Fog: On` indicator | Shows `Fog: Off` warning badge | `focusFog.toggle` |

---

<a id="project-structure"></a>

## Project Directory Structure

```plaintext
focus-fog-vs-code-extension/
├── assets/                             # Extension branding and showcase media
│   ├── demo.png                        # Live VS Code dimming preview screenshot
│   └── logo.png                        # Focus Fog extension icon
├── src/                                # TypeScript extension source
│   └── extension.ts                    # Activation, folding scope resolver, decorations & status bar
├── CHANGELOG.md                        # Version history and release notes
├── LICENSE                             # MIT License
├── package.json                        # Extension manifest, commands, settings & build scripts
├── README.md                           # Comprehensive documentation
└── tsconfig.json                       # TypeScript compiler configuration
```

---

<a id="faq-release-notes"></a>

## FAQ & Release Notes

### Frequently Asked Questions

- **Why isn't the fog updating immediately when I move my cursor?**
  Focus Fog uses a debounce delay (configured via `focusFog.delay`, default `300ms`) to prevent flickering and keep typing snappy. Lower the delay for faster updates.
- **Why isn't it working for a specific file type?**
  Focus Fog depends on VS Code's Folding Range Provider. Make sure you have the appropriate language extension installed for that file type (e.g., Python, C#, Rust) and that folding is enabled.

### Release Notes

- **0.0.2**: Marketplace metadata, icon updates, and refinement of configuration defaults.
- **0.0.1**: Initial release featuring intelligent folding-range scope detection, configurable opacity and debounce delay, status bar indicator, and `Focus Fog: Toggle` command.

---

<a id="developer-info"></a>

## Developer Info & Socials

Focus Fog is created and maintained by:

- **Md Shah Aman Patwary** — _Creator & Lead Software Engineer_
  - 🌐 GitHub: [@TAIJULAMAN](https://github.com/TAIJULAMAN)
  - 💼 LinkedIn: [shahamanpatwary](https://www.linkedin.com/in/shahamanpatwary/)
  - 📧 Email: [mdshahamanpatwary@gmail.com](mailto:mdshahamanpatwary@gmail.com)

---

<a id="license"></a>

## License

This project is licensed under the [MIT License](./LICENSE).

<div align="center">
  <b>Built with ❤️ to keep developers focused and in the flow</b>
</div>
