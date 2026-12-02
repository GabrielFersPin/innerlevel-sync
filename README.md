# InnerLevel Sync

**InnerLevel Sync** is an Obsidian plugin that seamlessly integrates your Obsidian vault notes and Spaced Repetition System (SRS) with the **InnerLevel** gamified productivity app.

It syncs eligible SRS notes whose review date is today or earlier, including overdue notes. You can also select any note directly with `innerlevel_sync: true`; the plugin sends it once and resets the property to `false` after success.

---

## ✨ Features

- **📅 Interactive Review Scheduler Modal**: No more typing or copying and pasting YAML frontmatter! Right-click any note or run the command to open a visual modal with quick-date pills (`Today`, `Tomorrow`, `+3 Days`, `+1 Week`, `+2 Weeks`), duration selectors (`5m`, `15m`, `30m`, `45m`, `1h`), area detection, and a 1-click **"Save & Sync"** button.
- **📚 Batch Multi-Note Scheduling**: Select multiple notes in the Obsidian File Explorer, right-click, and configure review dates, durations, and note types for dozens of study notes all at once.
- **🌐 Automatic Bilingual Interface (English & Spanish)**: Commands, modals, ribbon menus, settings, and notices automatically match your Obsidian UI language, with a manual override in settings.
- **🛡️ Resilient Self-Healing Sync**: The plugin checks your remote InnerLevel card inventory before skipping notes. If a card was deleted or missing, it self-heals and re-synchronizes automatically.
- **📋 Flexible Note Selection**: By default, syncs supported SRS notes with a review date on or before today and a non-empty area. Add `innerlevel_sync: true` to any Markdown note to include it in the next sync regardless of review date, type, or area; the plugin resets it to `false` after successful delivery. Set it to `false` to exclude a note from the automatic SRS queue.
- **💎 Sidebar Ribbon Quick-Action**: Click the InnerLevel peak icon on the Obsidian left sidebar (ribbon) to sync all eligible notes due today or earlier, or right-click to open a context menu with sync, capture, and app actions.
- **📊 Dual Sync Modes**:
  - **By Area (`area`)**: Groups all eligible due notes for a topic/area into one summary action card. It shows the **total cumulative study time**, lists the notes with their understanding level, and includes `obsidian://open` deep links.
  - **Individual (`individual`)**: Creates a distinct action card in InnerLevel for every single due note.
- **⚡ Quick Selection/Note Capture**: Capture the currently selected text or note into InnerLevel instantly as a quick seed action card.
- **⏰ Automatic Daily Sync**: Option to sync eligible SRS notes due today or earlier once per day when Obsidian opens.
- **🔄 Safe Frontmatter Updates**: Review scheduling uses Obsidian's `app.fileManager.processFrontMatter` API. Sync markers are written through Obsidian's vault API.

---

## ⚙️ Configuration & Setup

1. Install and enable **InnerLevel Sync** in Obsidian Settings > Community Plugins.
2. Open **Obsidian Settings > InnerLevel Sync**.
3. Enter the email and password for your existing InnerLevel account. The plugin already includes the official InnerLevel connection details; you do not need to create a Supabase project or copy an API key.
4. Click **Test Connection / Probar Conexión** to sign in and verify the account.
5. *(Optional)* Customize your preferences:
   - **Plugin Language**: Follow Obsidian (`Auto`), `English`, or `Español`.
   - **Sync Mode**: *By Area / Por Área* (grouped cards) or *Individual*.
   - **Default Note Type & Duration**: Choose defaults for 1-click review scheduling.
   - **Automatic Daily Sync**: Enable background sync on startup.

---

## 🚀 How to Schedule Notes for Review

You **do not** need to write or copy-paste YAML manually. You can schedule notes in three easy ways:

### 1. Interactive Visual Modal (Recommended)
- Right-click anywhere inside an open note or in the File Explorer and select **`InnerLevel: Schedule review...`** (or press `Ctrl/Cmd + P` and search for *Schedule review*).
- Choose your review date using quick buttons (`Today`, `Tomorrow`, `+3 Days`, `+1 Week`, `+2 Weeks`) or a date picker.
- Select your estimated duration (`5m`, `15m`, `30m`, `45m`, `1h`) and note type.
- Click **Save & Sync to InnerLevel** to save the review metadata and run the sync. Automatic SRS sync accepts `technical`/`tecnica`, `study_note`/`nota_estudio`, and `quick_capture`/`captura_rapida`. For any other note type, add `innerlevel_sync: true` to the note before syncing it.

### 2. One-Click Quick Enable for Today
- Right-click any note and click **`InnerLevel: Enable review for today`**.
- The plugin automatically injects the default study frontmatter (in your configured language) and sets the review date to today.

### 3. Batch Scheduling Multiple Notes
- In the Obsidian File Explorer, hold `Shift` or `Ctrl/Cmd` to select multiple notes.
- Right-click and choose **`InnerLevel: Schedule review for X notes...`**.
- Configure the schedule once; it will apply to all selected notes while automatically preserving each note's folder name as its area.

---

## 📝 Select Notes with Frontmatter

You do not need a `Dashboard_General.md` or a Dataview query. To send any note once, add this property inside its YAML frontmatter:

```yaml
---
innerlevel_sync: true
---
```

Then run **InnerLevel: Sync today's due notes** from Obsidian's Command Palette (`Ctrl/Cmd + P`) or click the plugin's ribbon icon. The plugin sends the selected note regardless of review date, note type, or area, and changes `innerlevel_sync` to `false` after successful delivery. If the sync fails, it leaves the property enabled so you can retry. Set `innerlevel_sync: false` to keep a note out of the automatic SRS queue.

If `innerlevel_sync` is not set, automatic SRS selection uses these fields:

| Property | Accepted keys | Requirement |
| :--- | :--- | :--- |
| **Review date** | `due_date`, `next_review`, `due`, `proxima-revision`, `proxima_revision`, `proxima_review` | A valid date on or before today. Overdue reviews are included. |
| **Note type** | `note_type`, `tipo_nota`, `type`, `tipo` | `technical` / `tecnica`, `study_note` / `nota_estudio`, or `quick_capture` / `captura_rapida`. |
| **Area** | `area`, `topic`, `subject` | Must contain a value. `cards-deck`, `deck`, or folder names do not qualify a note by themselves. |
| **Status / comprehension** | `status`, `state`, `estado`; `understanding_level`, `comprehension`, `nivel-comprension` | Archived or completed notes are excluded. |

Optional card details include `review_time` / `tiempo-repaso`, `duration`, `estimated_time` / `tiempo-estimado`, `understanding_level` / `nivel-comprension`, and `priority` / `prioridad`.

### Automatic SRS example

```yaml
---
tipo_nota: tecnica
area: Infraestructura-Nube
proxima-revision: 2026-10-26
tiempo-repaso: 15m
nivel-comprension: pendiente
prioridad: alta
---
```

### One-time manual selection example

```yaml
---
innerlevel_sync: true
---
```

---

## 🕹️ Command Palette (`Ctrl/Cmd + P`)

- **InnerLevel: Schedule review for current note**: Opens the interactive review scheduling modal.
- **InnerLevel: Enable review for today (1-click)**: Instantly marks the current note for review today with default settings.
- **InnerLevel: Sync today's due notes**: Syncs eligible notes due today or earlier using your default sync mode.
- **InnerLevel: Sync today's due notes (by area)**: Groups eligible notes due today or earlier into topic summary cards with cumulative time.
- **InnerLevel: Sync today's due notes (individual)**: Creates one action card for each eligible note due today or earlier.
- **InnerLevel: Resync today's due notes (force)**: Requests eligible notes due today or earlier again, even if marked as synced today. The server does not replace an existing card with the same ID.
- **InnerLevel: Capture selection / current note**: Captures active text or the whole note as a quick seed action card.
- **InnerLevel: Open InnerLevel**: Launches the InnerLevel web app in your default browser.

---

## 🌐 Network & Vault Access Disclosures

### External Network Requests
This plugin makes network requests only to necessary, user-configured external endpoints:

1. **`https://inner-level-app.vercel.app`**:
   - **Purpose**: Opens the official InnerLevel web application in your default web browser.
   - **Trigger**: Opened only when you explicitly invoke the **"Open InnerLevel"** action.
2. **User-configured Supabase Backend (`https://<your-project>.supabase.co`)**:
   - **Purpose**: Authenticates your InnerLevel account using email/password and syncs forged action cards generated from your Obsidian study notes into your InnerLevel card database via Supabase RPC (`append_obsidian_card`).
   - **Data Sent**: Card title, summary description (or note excerpt), calculated study duration, energy cost, priority, SRS tags, and `obsidian://open` deep links pointing back to your local note.
   - **Trigger**: Executed only when you run a sync command, click **"Test Connection"** in settings, or when **Automatic daily sync** is enabled.

### Vault Access & File Enumeration
- **`vault.getMarkdownFiles()` Rationale**: The plugin scans Markdown frontmatter for SRS eligibility and the optional `innerlevel_sync` override. Automatic SRS selection uses a supported note type, non-empty area, and review date on or before today. A note marked `innerlevel_sync: true` is selected directly; after successful delivery, the plugin resets it to `false`.
- **File Content Access**: Note text is read locally to extract brief excerpts for action card descriptions and to calculate review duration. Due-note sync includes the first meaningful paragraph (up to 500 characters) in the card description. Manual capture sends selected text when present, otherwise the first meaningful paragraph. The card title, selected study metadata, and an Obsidian link containing the vault name and file path are also sent to the user's InnerLevel account. Full note files and attachments are not uploaded automatically.
- **Atomic Modification**: Frontmatter changes are written using Obsidian's native `app.fileManager.processFrontMatter` API, which safely preserves your existing note content and formatting.
- **Data Storage**: All plugin settings and authentication tokens are persisted strictly through Obsidian's native plugin storage APIs (`this.loadData()` and `this.saveData()`). No browser `localStorage` or `sessionStorage` APIs are used.

---

## 🛠️ Development & Building

To build the plugin locally:

```bash
# Install dependencies
npm install

# Build production bundle
npm run build
```

This compiles TypeScript and bundles everything into `main.js`.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).
