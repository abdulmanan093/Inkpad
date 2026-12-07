# NoteMix Pad — project context and agent handoff

Last updated: 8 December 2026 (Asia/Karachi).
This is a maintained handoff for a new developer or AI agent. Read it first,
then inspect the current code and Git state before changing anything.
It records the verified project state and relevant work history; it is not
a live connection to previous chats. Update it when the project changes.

## 1. What this project is

NoteMix Pad is a free, offline Windows desktop editor that combines typed
notes, drawing, checklists, tables, formatting, hyperlinks and images on one
page. It was originally called **Inkpad**. Internal class names, source file
names, the GitHub repository name and settings folder still use Inkpad.
The current user-facing name is **NoteMix Pad**.

The user originally wanted a local alternative to Windows Notepad with free
pencil/drawing features and local saving. This became a separate application.
It does not modify Microsoft's Notepad. Preserve the free/offline design and
local files unless the user explicitly requests a change.

The current version is **1.10.4.0**, with GitHub release **v1.10.4**.
There is no backend service, database, Node application or AI API integration.
The separate AIITA dashboard extension is a different project.

## 2. Where to work on this computer

- Organized project folder: `D:\NoteMix-Pad`
- Active source repository: `D:\NoteMix-Pad\Source`
- Canonical handoff: `D:\NoteMix-Pad\Source\PROJECT_CONTEXT.md`
- Portable executable: `D:\NoteMix-Pad\App\NoteMix Pad.exe`
- Run launcher: `D:\NoteMix-Pad\Start NoteMix Pad.cmd`
- Build launcher: `D:\NoteMix-Pad\Build NoteMix Pad.cmd`
- Original output packages/screenshots: `D:\NoteMix-Pad\Releases`
- Other historical work, QA files and SDK tools: `D:\NoteMix-Pad\Development-Files`
- Settings snapshot: `D:\NoteMix-Pad\Settings-Backup`
- Copy inventory: `D:\NoteMix-Pad\Verification\copied-files.json`
- Existing local instructions: `D:\NoteMix-Pad\READ FIRST.txt`
- Detailed location report: `D:\NoteMix-Pad\File Locations.txt`

The parent `D:\NoteMix-Pad` is an organized wrapper. **Source is the Git
repository.** Run Git commands there and edit its `src` files. The older
source fragments in Development-Files are historical copies.

Preserved original locations:

- Original work folder: `C:\Users\LAPTOP STORE\Documents\Codex\2026-11-13\cre`
- Original repository: `C:\Users\LAPTOP STORE\Documents\Codex\2026-11-13\cre\work\Inkpad`
- Original releases: `C:\Users\LAPTOP STORE\Documents\Codex\2026-11-13\cre\outputs`
- Installed app: `C:\Users\LAPTOP STORE\AppData\Local\Programs\NoteMix Pad\NoteMix Pad.exe`
- Desktop shortcut: `C:\Users\LAPTOP STORE\Desktop\NoteMix Pad.lnk`
- Live preferences: `%LOCALAPPDATA%\Inkpad\preferences.xml`
- Live window placement: `%LOCALAPPDATA%\Inkpad\window.txt`

On 23 November 2026 the project was **copied** into D:\NoteMix-Pad. Originals
were retained. The existing desktop shortcut was left pointing to the
installed executable under AppData. Building the D: copy does not update that
separately installed executable. Use the D: launcher to run the D: build.
Saved personal notes remain wherever the user saved them. Settings-Backup
is a snapshot, not the live settings folder.

## 3. GitHub publication — verified 8 December 2026

The project is **already published publicly**:

- Repository: https://github.com/abdulmanan093/Inkpad
- Clone URL: https://github.com/abdulmanan093/Inkpad.git
- Branch: `main`
- Release: https://github.com/abdulmanan093/Inkpad/releases/tag/v1.10.4
- Release asset: `NoteMixPad.exe` (284,672 bytes)
- Published: 15 November 2026
- Published application source baseline (before the handoff documentation commit):
  `33f47c17f5b436ce79dd0af3f21af35b86eef33f`
- Commit subject: `Release NoteMix Pad 1.10.4`
- Published executable SHA-256, also matching `App\NoteMix Pad.exe`:
  `1e0875b33e3c3afdf9d5a734deb8b06745b80d2467d5bb2fa83feb05691788bb`

The source working tree was clean before adding these handoff files. The
documentation commit containing this file adds `PROJECT_CONTEXT.md` and
`AGENTS.md` to the repository root, following the application release commit
listed above. Later main-branch documentation commits do not change the app's
1.10.4 version. The wrapper, Development-Files, App and Releases directories
are outside the Git repository.

The user authorized publishing these files on 8 December 2026 only through
their personal `abdulmanan093` account. The local GitHub CLI authenticated as
`abdulmanan093` and had push permission. The separately connected GitHub
integration authenticated as `dforce-2` and was not used for the push.
Both Git commit author and committer use `abdulmanan093` and the account's
`abdulmanan093@users.noreply.github.com` address; no company/bot co-author is
added. See the commit on GitHub and current Git status to confirm publication.

Online handoff: https://github.com/abdulmanan093/Inkpad/blob/main/PROJECT_CONTEXT.md
Online agent entry point: https://github.com/abdulmanan093/Inkpad/blob/main/AGENTS.md

The connected GitHub integration could read this repository but reported no
push permission during this check. No new token was needed to verify the
existing public publication. If the user later requests a push, first inspect
the current diff and use an authorized GitHub connection or local credential
manager. Never put credentials into this document, source files or a remote URL.
Recheck GitHub before claiming these snapshot details are still current.

## 4. Current behavior to preserve

- Tabbed editing, opening multiple local files, unsaved indicators, shortcuts,
  find/replace, go-to-line, date/time insertion and printing commands.
- Plain text and Markdown file support. Markdown has its own save default;
  do not assume it is a full rendered Markdown preview application.
- Headings, lists, bold, italic, strikethrough and hyperlinks.
- Clickable checkbox characters, checkbox colors and checklists that continue
  on Enter. Only the four newest unique checkbox colors are retained.
- Editable tables with row/column actions and keyboard cell navigation.
- Drawing with pencil, highlighter, eraser and basic shapes. Pencil/marker
  palettes include custom colors, thickness and a stroke preview.
- Separate text-highlighting action and color menu; optional text-only
  highlighting in drawing mode.
- Image import/paste, free placement, selection, movement, crop and resizing.
  Current corner handles can change width and height independently. Edge
  handles change one dimension. Preserve the selected opposite anchor.
- Images can sit above text/page ink. Ink drawn on a picture can move with
  that picture; page ink remains associated with the page.
- Unified chronological undo/redo across text, formatting, ink and images.
- Settings for theme, font, wrapping, spelling, session/recent-file behavior
  and other editor preferences; restored window geometry.
- Optional per-user Explorer context menu, labeled Edit in NoteMix Pad.
- The old sparkle/Writing tools menu was removed at the user's request.
  Do not reintroduce it based on an older screenshot or release.

Important shortcuts include Ctrl+N/O/S, Ctrl+Shift+S, Ctrl+W, Ctrl+Tab,
Ctrl+F/H/G, Ctrl+Z/Y, Ctrl+D (draw), Ctrl+K (link), Ctrl+Shift+Space
(checkbox), Ctrl+Space (toggle adjacent checkbox), Ctrl+Shift+L (checklist),
and F5 (date/time). See README.md and current shortcut handlers for details.

## 5. Stack and architecture

This is a C# WPF application using **Windows .NET Framework 4.8**. The UI is
largely constructed in C# with WPF objects and some embedded XAML strings.
It uses a direct PowerShell/csc build, rather than an SDK-style csproj,
dotnet CLI or npm build. The entry point is STA-threaded.

Most UI code is split across `sealed partial class Inkpad : Window`.
Each tab has a `Note` object with a `RichTextBox`/FlowDocument, InkCanvas,
image collection, history, file path and format state. `NoteFiles` handles
serialization; `NoteHistory` coordinates editing history.

Source map, relative to the repository root:

- `src/Inkpad.cs`: entry point, application identity/version, primary window,
  tabs, toolbar/status UI, drawing coordination, file dialogs and shortcuts.
- `src/Inkpad.Files.cs`: Note model, text loading/encoding, rich-note ZIP
  persistence, highlighting/image metadata and safe-save behavior.
- `src/Inkpad.Commands.cs`: File/Edit/View commands, startup files, sessions,
  multiple windows, print/page setup, find/replace and related actions.
- `src/Inkpad.Preferences.cs`: persisted settings, settings UI, themes/fonts
  and remembered colors/recent files.
- `src/Inkpad.Windows.cs`: window placement and per-user Explorer integration.
- `src/Inkpad.Checkboxes.cs`: insertion/toggling/recoloring and continued lists.
- `src/Inkpad.Tables.cs`: table structures and row/column/cell operations.
- `src/Inkpad.Formatting.cs`: formatting-related menus, table insertion UI,
  hyperlink editing and related editor actions.
- `src/Inkpad.Style.cs` and `src/Inkpad.Presentation.cs`: editor styling,
  presentation/layout and formatting support; inspect the relevant methods.
- `src/Inkpad.Shapes.cs`: shape tools and shape drawing behavior.
- `src/Inkpad.InkTools.cs`: ink tool controls, palettes and highlighting support.
- `src/Inkpad.Media.cs`: image/media insertion and related editing support.
- `src/Inkpad.PageImages.cs`: free-positioned image model, bounds, image ink
  and synchronization with the note/history.
- `src/Inkpad.ImageEditing.cs`: selection overlays, handles, move/resize/crop.
- `src/Inkpad.History.cs`: NoteHistory and cross-feature undo/redo.
- `src/Inkpad.Tests.cs`: standalone WPF integration-check executable.
- `src/build.ps1`: explicit C# source list, compiler references and build modes.
- `src/Make-Icon.ps1` / `src/Inkpad.ico`: app icon tooling/asset.
- `assets/inkpad.png`: product screenshot used by documentation.
- `store/Build-Msix.ps1`: Store build/layout/assets and MakeAppx packaging.
- `store/AppxManifest.xml`: template manifest with local validation identity.
- `store/Submission.md`: submission instructions, production identity,
  product text and privacy/certification notes.

When adding another C# source file, add it to the explicit `$sources` list in
build.ps1. New assembly dependencies also need explicit compiler references.
Keep syntax compatible with the existing .NET Framework compiler.

## 6. File formats and persistence

- New plain-text notes default to `.txt`; Markdown notes default to `.md`.
- New rich notes default to **`.notemix`**.
- Existing **`.inknote`** files still open and save in place. Save As offers
  `.notemix` for a new rich copy. Preserve this backward compatibility.
- Plain text preserves checkbox characters, but cannot preserve all rich
  formatting, image placement and drawing data. Export text only is the
  deliberate way to create a plain-text copy.
- Rich files are ZIP containers, not ordinary text. Core entries include
  `note.info`, `text.rtf` and `ink.isf`; optional entries include highlights,
  image-layout and page-image TSV data, PNG data and per-image ISF strokes.
- The loader supports `Inkpad 1` and `Inkpad 2` metadata. Format 2 supports
  the newer floating page images. Refer to NoteFiles for the actual schema,
  validation and entry-size limits before changing serialization.
- Text loading detects BOM/UTF-8 and has a Windows-1252 fallback, while keeping
  relevant line-ending/encoding information. Avoid lossy round trips.
- Saving normally stages beside the target and replaces/moves the staged
  file. A guarded fallback supports an existing writable file in a directory
  that denies creating sibling temporary files. Backup/restore behavior is
  deliberate; preserve the original contents when a write fails.
- If Windows also denies writing the actual note, the app offers Save As
  and preserves the user's in-memory work.

## 7. Run, build and verify

For the existing portable build, double-click the top-level launcher or run:

```powershell
& 'D:\NoteMix-Pad\App\NoteMix Pad.exe'
```

For development, work in Source. Windows needs the .NET Framework 4.8
Developer Pack/reference assemblies; the portable app needs the 4.8 runtime.
The build script expects Framework64's csc.exe and the v4.8 reference
assemblies under Program Files (x86).

```powershell
Set-Location 'D:\NoteMix-Pad\Source'
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\src\build.ps1
& '.\src\NoteMix Pad.exe'
```

The default build produces `Source\src\NoteMix Pad.exe`. To update the app
used by the D: launcher, use the wrapper's Build NoteMix Pad.cmd, or:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\src\build.ps1 `
    -OutputPath 'D:\NoteMix-Pad\App\NoteMix Pad.exe'
```

Close the target app before overwriting its executable. Building one copy
does not update other installed copies or already-open processes.

For the existing integration checks:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\src\build.ps1 -Test
& '.\src\InkpadTests.exe' '.\src\qa'
```

The test executable is STA/WPF-based and creates fixtures in the supplied
directory. Use a dedicated test directory, never personal notes. Existing
checks cover text formats, save defaults, rich-note round trips, restricted
saves, images/highlights, preferences, tables/links, window placement,
shapes and editor behavior. Success prints:
`All Inkpad integration checks passed.`

Tests were reported passing in the earlier development/release work. On
23 November the relocated source compiled successfully as version 1.10.4.0.
On 8 December this task inspected documentation, source, Git state and
release hashes; it did not rerun the WPF test suite or change product code.

The repository .gitignore excludes generated executables, PDBs, MSIX files,
shortcuts, note fixtures, src/qa and common build-output directories.
Portable EXEs are distributed as GitHub release assets, not tracked source.

## 8. Microsoft Store work and status

The product name **NoteMix Pad** was reserved after the name Inkpad was
unavailable. A Partner Center draft and production-identity packages were
prepared. Historical product page:
https://partner.microsoft.com/en-us/dashboard/products/9MZ8DRVS9732/overview

The last recorded Store state in the earlier development chat was **draft**,
with developer-account verification blocking certification submission.
**Store publication is not confirmed by this handoff and was not checked
live on 8 December.** GitHub publication is separately confirmed above.

Current prepared submission assets:

- `D:\NoteMix-Pad\Releases\NoteMix Pad 1.10.4 x64.msix`
- `D:\NoteMix-Pad\Releases\NoteMix Pad Store screenshot.png`
- `D:\NoteMix-Pad\Releases\NoteMix Pad Store submission.md`

The packaged target is Windows Desktop x64, Windows 10 build 19041 or later,
and Windows 11. It uses runFullTrust to launch the WPF desktop application.
Product intent is free, offline use, without an app account or subscription.

The template manifest's test identity is intentional. Build-Msix.ps1 compiles
with `-Store`, generates the layout/assets, substitutes production identity,
display name and executable version, then invokes MakeAppx. Do not upload
a `-ValidationOnly` package to Partner Center.

The production command is documented in store/Submission.md:

```powershell
.\store\Build-Msix.ps1 -IdentityName 'abdulmanan.NoteMixPad' `
    -Publisher 'CN=877EE231-8099-4FE5-A759-BCEB8F27DC2D' `
    -PublisherDisplayName 'abdulmanan' `
    -OutputPath '.\store\NoteMix Pad 1.10.4 x64.msix'
```

The Windows SDK's MakeAppx tool is required. `-MakeAppx` can provide its path;
historical downloaded SDK tools are under Development-Files\store-sdk.
Verify identity and current Partner Center requirements before a new release.

## 9. Relevant work history

- 13 November 2026: initial Inkpad Windows text/drawing editor and usage guide
  committed (`2fc6863`). Checkboxes, tables and other editing features were
  developed in the original project chat.
- 14 November: custom checkbox colors/checklists (`6b16b0e`), compact tabs
  and unsaved indicators (`a4ef3d1`), restricted-folder save fallback
  (`3134ff9`), settings/media/Store packaging (`5629943`), ordinary text-paste
  compatibility (`6a5791f`), movable images and recent colors (`895d454`).
- Further 14 November updates added drawing palettes/direct image editing
  (`9ab8050`), separate text-highlighter controls (`cab567f`), floating
  images and unified history (`729a247`), image edge resize/Eraser toolbar
  (`27b42c7`), and improved image selection/dragging (`7bae661`).
- Versions 1.9.x and 1.10.x were published incrementally to GitHub. Earlier
  release screenshots/descriptions can show superseded behavior.
- Naming was unified to NoteMix Pad, the Writing tools menu was removed,
  and corner resize behavior was changed to allow independent dimensions.
- 15 November: 1.10.4 changed new rich-note defaults to .notemix while
  preserving legacy .inknote loading/in-place saves. README/Store assets were
  updated and the source plus portable EXE were published (`33f47c1`).
- Store submission guidance was prepared, but completion/certification was
  not established by the historical record reviewed for this handoff.
- 23 November: all original NoteMix project work/output files, the installed
  executable and settings snapshot were copied into the organized D: folder.
  771 copied files were SHA-256 verified. Launchers and location reports were
  added; the relocated code compiled. Original locations remained intact.
- 8 December: GitHub main/release and matching local EXE hash were rechecked;
  this context document and AGENTS.md discovery pointers were created. The user then authorized publishing the repository handoff files using only their personal GitHub account.

## 10. Instructions for the next agent

1. Read this document, README.md and any applicable AGENTS.md instructions.
2. Inspect the actual current state from the Source repository:

   ```powershell
   git status --short --branch
   git remote -v
   git log -5 --oneline
   ```

3. Resolve which executable the user is running before fixing a reported UI
   issue. Source output, D: App and the installed AppData copy are distinct.
4. Preserve the requested free/offline behavior, .inknote compatibility,
   current image-resize behavior, local notes and settings.
5. Make source changes in Source/src and keep build inputs current. For
   product changes, use the existing relevant integration checks and verify
   affected save/reopen and UI behavior on Windows.
6. For a release, keep assembly version, packages, README, release notes and
   screenshots consistent. Verify the actual asset uploaded to GitHub.
7. Treat GitHub publishing and Microsoft Store publishing as separate actions.
   Recheck live status; do not interpret a prepared MSIX as Store acceptance.
8. Do not describe a future commit/push as completed until it is verified.
   The handoff documentation belongs in this repository; verify any later edits are committed and pushed.
9. After material changes, update this document's date, current version,
   work history, verification results and outstanding work. Keep the main
   context file in the source repository so it can travel with future clones.

No unfinished product feature or currently reproduced bug was established
in this documentation task. The requested handoff is complete. Potential
follow-ups, only if requested, include checking/finishing the Microsoft Store submission
or further product work. Keep later documentation changes synchronized with GitHub.

## 11. Evidence and limits of this record

This handoff was assembled from the local source/build scripts, README and
Store guide, local Git history/status, existing location/copy records, the
earlier project chat titled Add free drawing to Notepad, the prior folder
organization work, and current GitHub repository/branch/release API reads.

It preserves the relevant technical and historical context without requiring
access to those chats. It is a dated snapshot. User files, credentials,
unrecorded work in other folders and later external changes are not embedded
in this document. Reconcile future code changes with the current files.
