# Data Storage & Privacy

## Privacy

* **Completely offline.** Nothing is uploaded, no account is needed, and Pouly never connects to your bank.
* Your bank files and your project stay **on your computer**.
* The only connection Pouly can make is the optional [update check](Updates). It asks GitHub for the latest release and sends **none of your data**.

## Where Pouly stores data

| What | Where |
|---|---|
| Settings (language, light / dark mode, recent projects, window size, column layouts, remembered filters, update check) | `%USERPROFILE%\.avarwand\pouly\settings.json` |
| Error log (every unexpected error) | `%USERPROFILE%\.avarwand\pouly\pouly-error.log` |
| Font cache for the charts (created at the first start) | `%USERPROFILE%\.avarwand\pouly\chart-cache\` |
| Data folder (default: the settings folder; change it in [Settings](Settings)) | `<data folder>\` |
| Default location for your projects | `<data folder>\projects\` |
| Working copy of the open project (until you save) | `<data folder>\session\` |
| Your project | `<project folder>\<Name>.pouly` |
| Copies of the imported bank files | `<project folder>\archive\` |
| Exports | Wherever you save them |

```
%USERPROFILE%\.avarwand\pouly\
    settings.json        language, light/dark mode, recent projects, window size, column layouts
    pouly-error.log      unexpected errors
    chart-cache\         font cache for the charts
<data folder>\           default: the same folder; change it in Settings → Data folder
    projects\            default location for your projects
    session\             working copy of the open project (until you save)
```

## Safety

* **Nothing is written to your project until you save.** Pouly asks before closing with unsaved changes.
* After an unexpected close, Pouly offers to **restore your unsaved work**.
* **Undo / Redo** take back or repeat any change, up to 50 steps.
* Removed archive copies can be brought back with **Undo remove** until you refresh.
* The same transactions are **never imported twice**.
* If something unexpected goes wrong, Pouly shows a message and **keeps running**; your data is not affected. Details are written to `pouly-error.log`.
* Pouly **runs only once at a time**, so two windows never work on the same project. If the working copy is still held for a moment at start (for example by a Pouly that is just closing), Pouly waits a few seconds.
