---
status: approved
---

# Read-only mirror: making locked notes obvious in Obsidian

Project Docs now locks every `repo-to-vault` file in the vault: it's read-only on disk, and any change is undone on the next pass. New links use this as their default. This plan is the plugin's side:
- **No accidental edits:** a locked note can't be edited in Obsidian's editor, and opens in reading view.
- **Obvious at a glance:** a banner and lock icons say it's a read-only mirror, with one click to edit it in VS Code or open it on GitHub.
- **Explained:** notes created in a mirrored folder, and edits that were restored, are explained where you'll see them.

**Related documents**
- [The read-only mirror (engine and extension)](https://github.com/coreyx/vscode-project-docs/blob/main/spec/read-only-mirror/implementation_plan.md)
- [Plugin plan](../project-docs-plugin/implementation_plan.md)
- [Open on GitHub and pinning](../link-note-home/implementation_plan.md)

## User Review Required

> [!IMPORTANT]
> **The editor refuses typing in locked notes.** The plugin makes Obsidian's editor read-only for them through a CodeMirror editor extension, so text is never typed and then lost to "Failed to save file". The banner's **Edit in VS Code** is the way to change them. A note marked `sync` is never locked, even in a mirrored project.

> [!NOTE]
> **What counts as locked.** A note is locked when all of these hold:
> - it's in a project folder, and it isn't the folder note or in the private folder;
> - its rule is `repo-to-vault`, either its own `project-docs` property or the project's `defaultRule` when it has none;
> - the repo has the file.
>
> The plugin checks the last point on disk, so a note you create in a mirrored folder is never locked. It gets the banner for vault-only notes instead.

> [!NOTE]
> **Open on GitHub in the banner depends on the folder-note plan.** That plan (`link-note-home`, TASK-1 and TASK-2) adds the repo's GitHub address and `githubUrlOf`. Until it's in, the banner shows only **Edit in VS Code**. The folder-note plan is implemented first.

> [!NOTE]
> **Desktop only, as before.** A mobile build with just the lock and the banner is a follow-up, after testing Relay against read-only files.

## Open Questions

None at this time. The prototype in the engine's plan (its TASK-1) also tries the editor lock in a throwaway vault. If it finds a problem, this plan is revised before implementation.

## Proposed Changes

### Projects and rules

#### [MODIFY] `src/projects.ts`, `src/rules/menu.ts`
- [ ] **TASK-1:** `Project.defaultRule`, read from the repo's committed settings like the other settings. It's `"sync"` when absent or while the repo can't be read.
  - `ruleOf(file)` returns `{ rule, fromDefault }`, using the project's default when the note has no property.
  - The rule menu marks the current rule "(project default)" when that's where it came from.
- [ ] **TASK-2:** `isLocked(project, key): Promise<boolean>`, with the conditions in the note above. The repo file check uses `stat` on `<repoPath>/<key>`, cached per key and cleared when the repo or the note changes.
  - A repo that can't be read gives `false`. A note isn't locked on a guess. The read-only file still protects it.

### The lock

#### [NEW] `src/mirror/editor-lock.ts`
- [ ] **TASK-3:** An editor extension, registered with `registerEditorExtension`, that makes the editor read-only for locked notes.
  - **How:** a CodeMirror `Compartment` holding `EditorState.readOnly` and `EditorView.editable`, reconfigured when the editor's file changes (`editorInfoField`) and when a note's lock changes.
  - **Unlocking:** a note that stops being locked, such as one just marked `sync`, becomes editable without reopening it.

#### [NEW] `src/mirror/reading-view.ts`
- [ ] **TASK-4:** Open locked notes in reading view.
  - On `file-open`, a locked note in a Markdown view in source or live preview mode is switched to reading view.
  - Switching back by hand is allowed. The editor lock still applies there.
  - A setting turns this off.

### Showing it

#### [MODIFY] `src/status/banner.ts`
- [ ] **TASK-5:** Three banners on notes in mirrored projects, using the existing banner element and styles.
  - **Locked note:** "Read-only mirror of `<key>` from `<owner/repo or the repo folder's name>`. Edit it in VS Code; changes made here are undone."
    - **Edit in VS Code** opens the file through core's `vscodeOpenUri` with the file path, so a WSL repo opens in its distro.
    - **Open on GitHub** appears when `githubUrlOf` gives a URL.
  - **A restored edit,** when `status.json` reports one for the note: "Your edit was kept as a conflict and the repo's version restored. Open the Project Docs view in VS Code to apply it to the repo or discard it." It has **Edit in VS Code**.
  - **A new note in a mirrored folder,** a `mirror-vault-note` item: "This note stays in the vault: the docs folder mirrors the repo." It offers two actions:
    - **Move to the private folder** moves it with `fileManager.renameFile`, so links to it are updated.
    - **Send it to the repo** sets `project-docs: sync`. It confirms first, naming the note and saying it will be copied into the repo, as for a private note.

#### [MODIFY] `src/rules/indicator.ts`
- [ ] **TASK-6:** Lock icons.
  - **Note header:** a locked note's rule indicator shows the `lock` icon and the tooltip "Read-only mirror of the repo".
  - **Status bar:** the rule text reads "Read-only mirror".
  - Both use the existing `ruleInHeader` and `ruleInStatusBar` settings.

### Settings

#### [MODIFY] `src/settings.ts`
- [ ] **TASK-7:** One new display setting, **Open read-only mirror notes in reading view**, on by default. Saving it keeps the other settings, and it appears in Obsidian's settings search.

### Documentation

#### [MODIFY] `README.md`
- [ ] **TASK-8:** A section on the read-only mirror:
  - what a locked note looks like and why it can't be edited;
  - the banner's actions;
  - what happens to a note created in a mirrored folder;
  - how to make one doc editable (`project-docs: sync`);
  - the new setting.

#### [MODIFY] `CHANGELOG.md`
- [ ] **TASK-9:** Unreleased **Added** entries for locked notes and the three banners.

## Verification Plan

### Automated Tests

As for the plugin's first plan: Vitest unit tests with coverage, and end-to-end tests in real Obsidian with `wdio-obsidian-service` on the earliest and latest supported versions. Coverage targets: 70–85% lines and 60–80% branches on new code.

1. **`projects.test.ts`:**
   - `defaultRule` read, and absent;
   - `ruleOf` with and without a property;
   - `isLocked` for a mirrored doc, an explicit `sync` doc, the folder note, a private note, a note the repo doesn't have, and an unreadable repo.
2. **`editor-lock.test.ts`:** the compartment's configuration for locked and unlocked files, and reconfiguring when the lock changes.
3. **`banner.test.ts`:** which banner each case gets, the text, and which buttons appear with and without a GitHub address.
4. **`settings.test.ts`:** the new setting's default, and that it's kept when saving.
5. **End to end,** with the fixture project set to `defaultRule: repo-to-vault`:
   - typing into a locked note changes nothing;
   - it opens in reading view;
   - the banner shows, and **Edit in VS Code** calls `window.open` (stubbed) with a `vscode://` URL;
   - an explicit `sync` note is editable;
   - a new note in `docs/` gets the vault-only banner, and **Move to the private folder** moves it.

### Manual Verification

With the engine's plan implemented and the playground linked as a read-only mirror:

1. **A locked note.** Open `docs/guide.md`.
   - It should open in reading view, with the banner and a lock icon in the header and status bar.
   - Switch to editing view and type: nothing should change, and no "Failed to save file" should appear.
2. **Edit in VS Code.** Click it: VS Code should open `docs/guide.md` in the repo.
3. **Mark a doc `sync`.** Mark `docs/notes.md` `project-docs: sync` in the repo. In Obsidian, it should become editable, without the banner or lock, within a few seconds of the next pass.
4. **A new note.** Create `docs/idea.md` in Obsidian. It should show the vault-only banner.
   - **Move to the private folder** should move it to `docs/private/idea.md`.
   - On another new note, **Send it to the repo** should confirm, then the note should appear in the repo.
5. **A restored edit.** Edit `docs/guide.md` with Notepad and save. After the next pass, Obsidian should show the repo's text and the restored-edit banner.
6. **The setting.** Turn off **Open read-only mirror notes in reading view**. Locked notes should open in editing view, still locked.
