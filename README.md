# TaskPlan

Total Commander file system plugin for viewing and managing Windows Task Scheduler tasks.

Version 0.6.0 · 32 and 64 bit · English, German, Russian, Ukrainian, Danish · MIT License

## Requirements

- Total Commander 32 or 64 bit; tested with Total Commander 11.58 on Windows 11
- "Hide window" when creating a task: Windows 10 1809 or newer

## Installation

Open `TaskPlan_0.6.0.zip` in Total Commander and confirm the installation. TaskPlan appears in the Network Neighborhood (`\\\`).

## Folders

| Folder | Content |
|---|---|
| External | Tasks outside `\Microsoft\`: tasks created by programs and own tasks |
| Failed | Tasks whose last run failed. Windows tasks only with setting `FailedWindows=1` |
| Running | Tasks with the state "Running" |
| Upcoming | Enabled tasks whose next run is within the set period (default 24 hours) |
| All Tasks | The Task Scheduler library with all subfolders |

Tasks appear as files without extension; names containing a dot end in `.txt`. A user SID appended to a task name is shown as the account name, e.g. `OneDrive Reporting Task (Home)`.

Note files in square brackets name empty folders, hidden Windows tasks, missing administrator rights and a turned-off task history. <kbd>Enter</kbd> on a note file runs its action (show/hide Windows tasks, open Total Commander as administrator, turn on the task history).

Status dots: green = last run successful, red = error, yellow = not started, blue = running, grey = disabled.

## Keys

| Key | Action |
|---|---|
| <kbd>Enter</kbd> | Action menu |
| <kbd>Alt+Enter</kbd> | Action menu; on folders and the root: folder menu |
| <kbd>F3</kbd> / <kbd>Ctrl+Q</kbd> | Task in plain language with history |
| <kbd>F5</kbd> from TaskPlan | Plain-language task text as a file |
| <kbd>F5</kbd> into TaskPlan | Import a task file (`.xml`); program or script (`.exe`, `.bat`, `.cmd`, `.ps1`, `.vbs`): "Create task" dialog |
| <kbd>F8</kbd> | Delete a task |

### Action menu

Run now · Stop · Enable · Disable · Go to program folder · Go to task folder · History in Event Viewer · Search the web (program and error code) · Copy for forum (optionally anonymized) · Save as XML · Open Task Scheduler · Settings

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

## Languages

Folder `lang\`, one file per language, chosen by Total Commander's language file (`WCMD_DEU.LNG` → `deu.lng`). Missing texts come from `eng.lng`. The line `ShortForms` holds the abbreviations used in the columns (`long|short;long|short`).

## Manual

`help\index.html` (English) and `help\index.de.html` (German) in the plugin folder.

## Building

MinGW-w64 (C++17). `build.bat` builds release and debug versions for 32 and 64 bit into `out\`. No external libraries; Windows interfaces used: Task Scheduler 2.0 (COM), Windows Event Log (`wevtapi`), Shell.

## License

MIT · Native2904
