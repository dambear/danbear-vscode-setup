# 🧰 VSCode Setup

A personal Visual Studio Code configuration: one shared base for the editor, plus
per-stack presets (currently Java, React, and Svelte).

---

## 📦 What's Inside

| Path | Purpose |
|---|---|
| `.vscode/settings.json` | Base editor settings — theme, layout, fonts, autosave, UI overrides |
| `.vscode/keybindings.json` | Custom keyboard shortcuts |
| `.vscode/extensions.json` | Extension suggestions while this folder is open |
| `presets/<stack>/` | Project-level overrides, one folder per stack — currently `java/`, `react/`, and `svelte/` |
| `presets/README.md` | Layer precedence, preset usage, and profile guidance |
| `.github/pull_request_template.md` | PR template for this repository |

Base files target **user settings**; presets target **individual projects**. Read
[`presets/README.md`](presets/README.md) before adding another stack.

---

## ⚡ Quick Start

1. Back up your current user config.
2. Clone this repo and copy the base files into the VS Code user folder.
3. Install the recommended extensions.
4. (Optional) Copy a preset into each project that needs one.

---

## 🚀 Setup

### 1. Back up your existing config

Back up your existing files — skip this on a fresh install:

```powershell
$userDir = "$env:APPDATA\Code\User"
Copy-Item "$userDir\settings.json"  "$userDir\settings.json.bak"  -ErrorAction SilentlyContinue
Copy-Item "$userDir\keybindings.json" "$userDir\keybindings.json.bak" -ErrorAction SilentlyContinue
```

### 2. Clone and apply the base

Clone the repository:

```bash
git clone https://github.com/dambear/danbear-vscode-setup.git
```

Close VS Code, copy the base files, then reopen it. Run these from the folder that
contains the clone:

```powershell
Copy-Item ".\danbear-vscode-setup\.vscode\settings.json"  "$env:APPDATA\Code\User\settings.json"  -Force
Copy-Item ".\danbear-vscode-setup\.vscode\keybindings.json" "$env:APPDATA\Code\User\keybindings.json" -Force
```

On macOS and Linux, copy the same two files into:

| OS | User folder |
|---|---|
| Windows | `%APPDATA%\Code\User` |
| macOS | `~/Library/Application Support/Code/User` |
| Linux | `~/.config/Code/User` |

Do **not** copy `extensions.json` there — it is workspace-only. Keep the base in the
**Default** profile; profiles do not share settings.

**Verify:** confirm the Kamekazi Dark theme is active, the sidebar sits on the right, and
the editor uses JetBrains Mono.

### 3. Install the recommended extensions

Open the cloned folder in VS Code and accept the suggestions, or install them from the
table below. Two are required for the config to render as intended:

- **`subframe7536.custom-ui-style`** — hosts the `custom-ui-style.stylesheet` overrides
  in `settings.json`.
- **`NarasimaPandiyan.jetbrainsmono`** — provides the JetBrains Mono font used by the
  editor and terminal.

### 4. (Optional) Apply a stack preset

Copy a preset's `.vscode/` folder into the matching project root — for example:

| Preset | Copy | Into |
|---|---|---|
| Java | `presets/java/.vscode/` | the Java project root |
| React | `presets/react/.vscode/` | the React project root |
| Svelte | `presets/svelte/.vscode/` + `presets/svelte/biome.json` | the Svelte project root |

Add more stacks by following the steps in [`presets/README.md`](presets/README.md).

If the project already has a `.vscode/settings.json`, merge the keys instead of
replacing the file. Reopen the project: its workspace settings apply automatically and
override the base; presets carry only stack behavior and tool settings.

---

## 🔌 Recommended Extensions

| Extension | ID | Purpose |
|---|---|---|
| Kamekazi Dark | `ujjwalbarman.kamekazi-dark` | Active color theme |
| Material Icon Theme | `pkief.material-icon-theme` | File and folder icons |
| Custom UI Style | `subframe7536.custom-ui-style` | Required — hosts the CSS overrides |
| JetBrains Mono | `NarasimaPandiyan.jetbrainsmono` | Editor and terminal font |
| GitHub Theme | `GitHub.github-vscode-theme` | Optional light/dark alternative |
| Claude Code | `anthropic.claude-code` | In-editor Claude Code integration |
| Git Config User Profiles | `onlyutkarsh.git-config-user-profiles` | Per-repo Git identity (name, email, signing) |

Accept the suggestions when you open this folder, or install the extensions manually.

**Git identity profiles:** these are Git identities, not VS Code Profiles. Define them
with **Git Config User Profiles: Create Profile**; the extension writes the chosen
identity to the repo's **local** Git config. Profiles and per-repo selections live in your
user settings, so never commit `gitConfigUser.profiles` — this repository's `settings.json`
is public. The base config hides the status bar item outside Git repos, shows only the
profile name, and places it next to the branch indicator.

<img width="1440" height="900" alt="Recommended Extensions" src="https://github.com/user-attachments/assets/e2cea387-27bc-4607-a77c-06063745f9bb" />

---

## 🖼️ Editor Preview

<img width="1440" height="900" alt="Editor Preview" src="https://github.com/user-attachments/assets/a19a7804-5e93-4716-babd-6d4314b94fb0" />

---

## 🩺 Troubleshooting

| Symptom | Fix |
|---|---|
| Settings do not apply | Put the files in `...\Code\User`, not `...\Code`, then restart VS Code. |
| Theme or font looks wrong | Install `ujjwalbarman.kamekazi-dark`, `pkief.material-icon-theme`, and `NarasimaPandiyan.jetbrainsmono`. |
| CSS tweaks are missing | Install and enable `subframe7536.custom-ui-style`; re-check after VS Code updates. |
| Project overrides are ignored | Move `.vscode/` to the root of the folder you open. |
| `Ctrl+F1` does nothing | Check **Keyboard Shortcuts** (`Ctrl+K Ctrl+S`) for a conflicting extension. |
| Git profiles vanish after re-applying the base | Step 2 overwrites user settings; restore `gitConfigUser.profiles` from your backup or recreate the profiles. |

---

## 🔁 Optional: Sync via Profiles

Profiles are per environment, not per project — do not create one per repository. Keep
one base profile; add one profile per stack only if you need true extension isolation.

To reuse this setup on another machine with the same extensions:

1. Run **Profiles: Export Profile** in VS Code.
2. Commit the resulting `.code-profile` file under `profiles/`.
3. Run **Profiles: Import Profile** on the other machine.

Profiles are independent snapshots — no inheritance — so review an export for secrets
before committing it.

---

## 🎥 Inspiration & Source

This setup was originally inspired by [this YouTube video](https://www.youtube.com/watch?v=VmFOsK7IhI4).
It has since been customized for a cleaner, faster workflow.

[![Watch on YouTube](https://i.ytimg.com/vi/VmFOsK7IhI4/maxresdefault.jpg)](https://www.youtube.com/watch?v=VmFOsK7IhI4)

---

> Made with ❤️ for a cleaner, faster, and smarter coding experience.
