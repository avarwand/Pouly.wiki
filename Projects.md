# Projects & Saving

A **project** holds everything Pouly knows about your finances: transactions, accounts, categories, rules, notes, predetermined costs, incomes and imported periods. You can have several projects, for example one for yourself and one for your family.

## Commands

| Command | Shortcut |
|---|---|
| File → New project | Ctrl+N |
| File → Open project… | Ctrl+O |
| File → Save | Ctrl+S |
| File → Save as… | Ctrl+Shift+S |
| File → recent projects | – |

## The project folder

A saved project is a folder:

```
Family\
    Family.pouly        all transactions, accounts, categories, rules, notes,
                        predetermined costs, incomes and imported periods
    archive\            copies of the imported bank files (for reference only)
```

## How saving works

* All changes are made in a **working copy**. They are written to your project only when you **save**.
* While there are unsaved changes, the project name shows `*` and Pouly asks before closing.
* If Pouly is closed unexpectedly, it offers to **restore your unsaved work** at the next start.

## Moving a project to another PC

Copy the **whole project folder** (the `.pouly` file together with its `archive` folder) and open it there with **File → Open project…**.

## Backups

Because a project is just a folder, you can back it up like any other folder: copy it to an external drive or your own backup storage. Save in Pouly first, so the copy contains your latest changes.

## Per-project settings

Filters, sort orders, the shown currency and other choices are remembered for each project (see [The Main Window](Main-Window#your-settings-stay)).
