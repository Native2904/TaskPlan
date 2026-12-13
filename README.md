# TaskPlan

Total Commander file system plugin for viewing and managing Windows Task Scheduler tasks.

Version 0.7.7 · 32 and 64 bit · English, German, Russian, Ukrainian, Danish · MIT License

TaskPlan shows the Windows Task Scheduler as folders and files in Total Commander: what runs when, what failed and why, in plain language. Tasks can be run, stopped, switched on and off, created, imported, backed up and restored without leaving Total Commander.

## Works together with StartupLens and EvtList

TaskPlan, StartupLens and EvtList jump into each other, each opening in a new tab on the other side:

| From | To | Menu item | Result |
|---|---|---|---|
| TaskPlan | StartupLens | Show in StartupLens | StartupLens › Tasks › All, cursor on the task (StartupLens 1.7.0+) |
| StartupLens | TaskPlan | Edit in TaskPlan | TaskPlan opens the task's folder, cursor on the task |
| TaskPlan | EvtList | History in EvtList | The task's own history (EvtList 0.9.3+) |
| TaskPlan | Registry plugin | Show in registry | The task's TaskCache key; without admin rights the deepest readable key |

Without the other plugins TaskPlan falls back to Regedit and Event Viewer, or leaves the menu item out.

How the cursor gets there: Total Commander cannot put the cursor on a file inside a plugin. The sending plugin therefore leaves a short note in the process environment (`TASKPLAN_SELECT` or `STARTUPLENS_SELECT` = `<task path>|<tick count>`, valid 15 s) and opens the folder. The receiving plugin reads and deletes the note while listing the folder and then places the cursor in Total Commander's list.

## Requirements

- Total Commander 32 or 64 bit; tested with Total Commander 11.58 on Windows 11
- "Hide window" when creating a task: Windows 10 1809 or newer

## Installation

Open `TaskPlan-0.7.7.zip` in Total Commander and confirm the installation. TaskPlan appears in the Network Neighborhood (`\\\`).

## Folders

| Folder | Content |
|---|---|
| External | Tasks outside `\Microsoft\`: tasks created by programs and own tasks |
| Failed | Tasks whose last run failed. Windows tasks only with setting `FailedWindows=1` |
| Running | Tasks with the state "Running" |
| Upcoming | Enabled tasks whose next run is within the set period (default 24 hours) |
| All Tasks | The Task Scheduler library with all subfolders |
| Deleted | Backups of deleted tasks; only shown when there are backups |

Tasks appear as files without extension; names containing a dot end in `.txt`. A user SID appended to a task name is shown as the account name, e.g. `OneDrive Reporting Task (Home)`.

Note files in square brackets name empty folders, hidden Windows tasks, missing administrator rights, a turned-off task history and a stopped Task Scheduler service. <kbd>Enter</kbd> on a note file runs its action (show/hide Windows tasks, open Total Commander as administrator, turn on the task history, show the service).

"Failed", "Running" and empty folders under "All Tasks" have a grey folder icon while there is nothing in them.

The English folder names always work, whatever the language: `\\\TaskPlan\All Tasks\Microsoft\Windows\` opens the same folder in a German or Russian Total Commander. Other plugins and tools can use this to jump into TaskPlan.

Status dots: green = last run successful, red = error, yellow = not started, blue = running, grey = disabled.

## Keys

| Key | Action |
|---|---|
| <kbd>Enter</kbd> | Action menu |
| <kbd>Alt+Enter</kbd> | Action menu; on folders and the root: folder menu |
| <kbd>F3</kbd> / <kbd>Ctrl+Q</kbd> | Task in plain language with history |
| <kbd>F5</kbd> from TaskPlan | Plain-language task text as a file |
| <kbd>F5</kbd> into TaskPlan | Import a task file (`.xml`); program or script (`.exe`, `.bat`, `.cmd`, `.ps1`, `.vbs`): "Create task" dialog |
| <kbd>F8</kbd> | Delete a task; TaskPlan keeps a backup in "Deleted" |
| <kbd>Alt+Enter</kbd> or <kbd>Ctrl</kbd>+right-click on `[..]` | Settings (a tooltip over `[..]` shows this; can be switched off) |
| <kbd>Ctrl+Enter</kbd> on a task | Run now; stop if it is running (optional, setting `EntryKeys`) |
| <kbd>Shift+Enter</kbd> on a task | Go to program folder (optional, setting `EntryKeys`) |

### Action menu

Run now · Stop · Enable · Disable · Go to program folder · Go to task folder · History in Event Viewer (or in EvtList) · Show in StartupLens (every task; StartupLens 1.7.0 puts the cursor on it) · Show in registry (task cache) · Show COM class in registry (COM handler tasks) · Search the web (program and error code) · Check on VirusTotal · Copy for forum (optionally anonymized) · Save as XML · Open Task Scheduler · Settings

"Check on VirusTotal" calculates the SHA-256 fingerprint of the program and opens its page on virustotal.com. Only the fingerprint is sent, never the file.

### Deleted tasks

Before deleting a task, TaskPlan saves its XML in `TaskPlan_Deleted\<task folder>\<name>.xml` next to `TaskPlan.ini`. The folder "Deleted" lists these backups: <kbd>Enter</kbd> restores the task in its old folder (the backup is removed afterwards), <kbd>F8</kbd> deletes the backup, <kbd>F5</kbd> copies the XML file out. Deleting the same task again replaces its older backup.

### Folder menu

Create task · Open Task Scheduler · Show list in browser · Turn on/off task history · Open Total Commander as administrator · Settings

"Show list in browser" writes the tasks of the current folder as an HTML table to the Temp folder and opens it in the default browser: all columns in full, all notes, Windows error texts, sortable by clicking a column header. "All Tasks" and the root include subfolders.

## Create task

| Field | Content |
|---|---|
| Name | Task name; default: file name of the program |
| Program/script | `.exe`, `.bat`, `.cmd` directly; `.ps1` via `powershell.exe -NoProfile -ExecutionPolicy Bypass -File`; `.vbs` via `wscript.exe` |
| Arguments, Start in | Parameters and working folder; default for "Start in": folder of the program |
| Schedule | Once, Daily, Weekly (weekday of the start date), At log on, At startup (as SYSTEM) |
| Start | Date `YYYY-MM-DD` and time `HH:MM` |
| Run with highest privileges | Administrator rights for the program |
| Hide window | Started via `conhost.exe --headless`, no console window; the exit code reaches the Task Scheduler. Default for `.bat`, `.cmd`, `.ps1` |
| Run missed runs later | Default: on |
| Wake the computer to run | Wakes the computer from sleep |
| Only if a network is available | Starts only with a network connection |
| Only on AC power | Does not start on battery, stops when switching to battery |
| Restart on failure | Interval 5 min to 1 h, 1–999 attempts |
| Stop after | 1 h to 3 d (default) or never |

The task is created in the current folder and runs as the logged-on user while logged on. If it is already running, no second run is started.

## Notes

"Note" column and F3 view. Windows tasks (`\Microsoft\`) show only problems in the column.

| Symbol | Note |
|---|---|
| ✗ | Program missing, start folder missing, COM handler missing, account no longer exists, no further run scheduled |
| ⚠ | Not started (condition), failed several times in a row, missed runs without catch-up, never run for more than 90 days, running for more than 24 hours, started from a Temp or Downloads folder |
| • | For another user, as SYSTEM or with administrator rights, hidden |

Network paths are not checked. "Failed several times in a row" requires the task history to be turned on.

## Columns

Default view: Name, Last run, Next run, Last result, Note, Trigger, Program, Created. Column texts are shortened; F3 and the browser list show them in full.

Fields for custom column views: `LastRun`, `NextRun`, `Result`, `Hint`, `Trigger`, `Program`, `Status`, `Author`, `Folder`, `Account`, `Created`.

## Administrator rights

"Open Total Commander as administrator" opens a new window that looks like the current one: TaskPlan on the same side, the other side with its current folder, both as new tabs, the same side active.

Without administrator rights Windows lists most tasks; own tasks can be changed. When an action fails for lack of rights, TaskPlan offers to run it as administrator (`schtasks.exe`, `wevtutil.exe`) with one UAC prompt for all selected tasks.

## Settings

Dialog: right-click TaskPlan › Properties, or Settings in the action or folder menu. File: `TaskPlan.ini` in the plugin folder (write-protected plugin folder: Total Commander configuration folder).

| Key | Values |
|---|---|
| `ShowExternal`, `ShowFailed`, `ShowRunning`, `ShowUpcoming`, `ShowGuide` | `1` = show folder, `0` = hide |
| `Upcoming` | Period for "Upcoming": number + `m`/`h`/`d`, e.g. `90m`, `24h`, `7d` |
| `FailedWindows` | `1` = include Windows tasks in "Failed" |
| `ShowHidden` | `1` = list hidden tasks |
| `Search`, `SearchUrl` | `google`, `duckduckgo`, `bing`, `startpage`, `ecosia`, `custom` (`SearchUrl` with `%s`) |
| `Anonymize`, `CodeTags` | Options for "Copy for forum" |
| `Language` | Empty = like Total Commander; otherwise `eng`, `deu`, `rus`, `ukr`, `dan` |
| `ShowRawXml` | `1` = F3 view also contains the task XML |
| `OpenIn` | Where jumps into other plugins open: `newtab` (new tab, this side, default), `othernewtab` (new tab on the other side), `other` (other side), `same` (this side). With the other side, it is activated |
| `JumpWidthRegistry`, `JumpWidthEvents`, `JumpWidthStartupLens`, `JumpWidthFolder` | Width of the target side after a jump: `keep`, `50`, `100` (defaults 50, 100, 100, 50). Folder = Go to program folder / backup folder |
| `ShowTooltip` | Tooltip over the `[..]` line (1/0, default 1) |
| `EntryKeys` | Keys on tasks: Ctrl+Enter = run now (stop if running), Shift+Enter = go to program folder (1/0, default 0) |
| `PluginRegistry`, `PluginEvents`, `PluginStartupLens` | Name of the other plugin in the Network Neighborhood, e.g. `\\\Registry\`; empty = Registry Editor, Event Viewer, no menu item |

### Other plugins

TaskPlan can hand over to other Total Commander plugins; Total Commander opens the target in a new tab.

| Setting | Used for | Address |
|---|---|---|
| Registry | Show in registry, COM class | `<plugin>\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\Tree\<task path>` |
| Events (EvtList) | History | `<plugin>\Task History\<task path>` (needs EvtList 0.9.3 or newer) |
| StartupLens | Every task; the note on a stopped service | `<plugin>\Tasks\All` (note `STARTUPLENS_SELECT` for the cursor), `<plugin>\Services\All` (needs StartupLens 1.4.0 or newer) |

On first start TaskPlan looks up the registry plugin in `wincmd.ini`. "Find plugins" in the settings fills the empty fields with the installed plugins.

## Languages

Folder `lang\`, one file per language, chosen by Total Commander's language file (`WCMD_DEU.LNG` → `deu.lng`). Missing texts come from `eng.lng`. The line `ShortForms` holds the abbreviations used in the columns (`long|short;long|short`).

## Manual

`help\index.html` (English) and `help\index.de.html` (German) in the plugin folder.

## Building from source

C++17, MinGW-w64, no external libraries (only Windows DLLs: ole32, oleaut32, shlwapi, comdlg32, shell32, wevtapi, advapi32, gdi32).

- Windows: `build.bat` (release, 32 + 64 bit, to `out\TaskPlan\`) or `build.bat debug` (with log file, to `out\TaskPlan_debug\`). Paths to the toolchains at the top of the file (default `C:\mingw64\bin` and `C:\mingw64\mingw32\bin`).
- Linux cross build: `sh tools/build_linux.sh`.
- Texts are maintained in `tools/strings.py` only; `python3 tools/strings.py .` writes `lang_table.inc` and `lang/*.lng`.

## Changes

See [TaskPlan_Handoff.md](TaskPlan_Handoff.md) (German) for the version history and [TaskPlan_Roadmap.md](TaskPlan_Roadmap.md) (German) for what comes next.

## License

MIT · Native2904
