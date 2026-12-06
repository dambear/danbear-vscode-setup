# 📁 Presets

Project-level overrides, one folder per stack. Apply a preset to a project — never
import it as a VS Code profile.

---

## ⚡ Quick apply

1. Copy `<stack>/.vscode/` into the matching project root.
2. Reopen the project.

If the project already has a `.vscode/settings.json`, merge the keys instead of replacing
the file. The preset overrides your base config for that project only.

**Verify:** open a file of that stack's language — the preset's tab size, formatter, and
save actions apply.

---

## 🧩 Current presets

| Preset | Folder | Applies |
|---|---|---|
| Java | `java/.vscode/` | Tab size 4, Red Hat formatter, null-analysis defaults |
| React | `react/.vscode/` | Tab size 2, Biome formatting and fixes on save |

The React preset expects a `biome.json` or `biome.jsonc` at the project root.

Add another stack with the steps at the end of this file.

---

## 🧱 How the layers stack

Apply config from the top down; each layer overrides the ones above it.

| # | Layer | File | Applies to |
|---|---|---|---|
| 1 | User settings | root `.vscode/settings.json` → `%APPDATA%\Code\User` | Every project |
| 2 | Language settings | `"[java]"`, `"[typescriptreact]"`, … blocks | Files of that language |
| 3 | Workspace settings | a project's `.vscode/settings.json` | That project only |
| 4 | Profile (optional) | VS Code Profiles | Every project while active |

Language blocks may live in layer 1 or layer 3. Workspace settings always win.

---

## 🗂️ Layout

```text
presets/
├── README.md
├── java/
│   └── .vscode/
│       ├── settings.json           # Java-only overrides
│       └── extensions.json         # Java extension suggestions
└── react/
    └── .vscode/
        ├── settings.json           # React/TypeScript overrides
        └── extensions.json         # React extension suggestions
```

Each subfolder is one stack; duplicate the pattern for a new stack. Each `.vscode/`
folder is a template — VS Code applies workspace settings only for the folder you open,
so copy a preset into a real project's root to activate it.

`extensions.json` suggests extensions only when its folder is the workspace root — which
is why every preset carries its own copy.

---

## 🧩 Add a new preset

1. Create `presets/<stack>/.vscode/`.
2. Include the stack's language behavior (`editor.tabSize`, formatter) and tool
   settings; leave theme, UI, fonts, autosave, format-on-save, and keybindings to the
   root config.
3. Add stack-specific extension IDs to `extensions.json`.
4. Add the folder to the layout above and to the Current presets table.

Do not copy editor-environment values (theme, layout, keybindings, autosave,
format-on-save) into a preset — duplication drifts. Keep the root as their single source
of truth.

---

## 👤 Profiles vs project settings

**Prefer project settings.** They apply automatically when the folder opens, travel with
the repository, and override the active profile.

**Profiles are a different scope.** They are user-level environments (settings,
extensions, keybindings, UI state) that apply to *every* workspace while active. VS Code
does **not** bind a profile to a folder, so you switch manually. There is also no
"import a profile into a project" — import and export are user-level operations.

Create profiles only when you need separate **extension sets** or **workbench layouts**.
Use one profile per **stack**, never one per project — see below.

### 🚫 Do not create a profile per project

A profile is a full environment, not an extension switch. You cannot isolate "extensions
only": every profile also carries its own settings, keybindings, snippets, and UI state.
Per-project profiles cost more than they save:

- VS Code does not switch profiles automatically; you must select the right one for every
  project you open.
- Each profile duplicates the base config (theme, keybindings, UI), which then drifts.
- A profile cannot live in the project repository; only an exported file imported by hand.
- Project `extensions.json` recommendations install into the **active** profile, so
  per-project profiles and per-project recommendations duplicate the same job.

Use one profile plus per-project recommendations. If you need true extension isolation,
create **one profile per stack** (for example Java and React). To silence a single
conflicting extension in one project, use **Disable (Workspace)** in the Extensions view
instead of creating a profile.

To reuse profiles across machines:

1. Run **Profiles: Export Profile**.
2. Commit the `.code-profile` file under `profiles/`.
3. Run **Profiles: Import Profile** on the target machine.

Profiles do not inherit from one another, so each export duplicates the shared base.
Review an export for secrets before committing.
