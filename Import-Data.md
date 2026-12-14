# Import Data

## Supported files

| Format | Notes |
|---|---|
| **CSV** | Separator detected automatically: semicolon `;`, comma `,`, tab or `|`. Values in quotes such as `"1.234,56"` are handled. Header lines above the table (account number, period …) are skipped. |
| **Excel** | `.xlsx` and old `.xls` |
| **PDF** | Text-based bank and credit card statements (not scanned images) |

Column names are recognized in **German, English and Persian**.

## How to import

1. Drag & drop one or more files onto the large import area, or click it to choose files (also **File → Import files…**).
2. Check what Pouly found:
   * the **account** the file belongs to, recognized from the account type and the IBAN, account number, card number or PayPal username in the file (for example `"Girokonto";"DE62…"`). If the account is not in your [Profile](Profile) yet, **Add this account to Profile…** adds it with one click.
   * the **period** stated in the file (for example `"Zeitraum:";"01.09.2026 - 30.11.2026"`), which is registered as covered,
   * the last **balance** (`"Kontostand vom …"`), stored with the account.
3. Check the **preview**. Every row is marked as *New*, *Period already imported* or *Already in project*. Rows already in the project are grey and crossed out; income rows are green.
4. Click **Import**.

## Options

* **Show column mapping**: correct the detected columns. The drop-downs list the column names exactly as written in your file, with example values.
* **Invert sign**: tick this if a file shows expenses as positive numbers (common in credit card exports). Pouly also warns you when every amount in a file is positive.
* **Pending bookings** (for example `Status = Vorgemerkt`) are left out by default, because the bank can still change them.

## Importing again later: no duplicates

For each account, Pouly remembers which period every imported file covered.

* Records **inside** a period imported before are **skipped**.
* Records **before or after** the known periods are **added**.
* On the **first and last day** of an imported period, each record is checked one by one. A bank export can end in the middle of a day, so the rest of that day is still added.

This is why each bank account or card should be its own account in Pouly.

## Currency check

A file in another currency than the chosen account cannot be imported into it (⚠). Pouly never guesses an account of another currency.

## PDF statements

Bookings in PDF statements, including credit card statements, are checked against the old and new balance on the statement. Card spending becomes a negative amount.

## Persian bank exports

Pouly reads Persian bank exports automatically:

* Persian (Shamsi) dates,
* the withdrawal / deposit columns,
* the other party, IBAN and purpose from the details text,
* tracking numbers and the running balance.

**Rial** amounts are converted to **Toman (IRT)**: the last digit is removed.

## Imported files (archive)

Every imported file is copied into the project's `archive` folder. The **Imported files** list shows `#`, import time, file, account, period, rows, added, skipped and archived copy. Click a column title to sort.

| Button | What it does |
|---|---|
| **Open archived file** | Opens the stored copy |
| **Save a copy…** | Saves the copy somewhere else |
| **Open archive folder** | Opens the folder in Explorer |
| **Undo import…** | Removes an import **with** its transactions and its period |
| **Remove archived file** | Deletes only the copy; the transactions and the covered period stay |
| **Undo remove** | Brings a removed copy back |
| **Refresh** | Deletes removed copies for good |

> Removing an archived file only deletes that copy. The project already holds the data read from it, and the covered period stays registered, so the same records are never imported twice.
