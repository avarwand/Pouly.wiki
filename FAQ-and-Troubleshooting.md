# FAQ & Troubleshooting

## General

**Does Pouly connect to my bank or upload my data?**
No. Pouly works completely offline and only reads the files you give it. See [Data Storage & Privacy](Data-Storage-and-Privacy).

**Is Pouly free?**
Yes. Pouly is freeware, for personal and commercial use. See [License](License).

**Which languages are available?**
English, Deutsch and فارسی. Change it under **View** or in [Settings](Settings).

## Import

**My file is not recognized correctly.**
Open **Show column mapping** and pick the right columns. The drop-downs show the column names exactly as written in your file.

**All my expenses show up as income.**
Tick **Invert sign** before importing. Many credit card exports write expenses as positive numbers.

**Some rows are grey and crossed out.**
They are already in the project, or fall inside a period you imported before. They are skipped so nothing is counted twice. See [Import Data](Import-Data#importing-again-later-no-duplicates).

**The file goes to the wrong account, or no account is found.**
Check that the account's IBAN, account number, card number or PayPal username is entered in [Profile](Profile). A file in another currency than the account cannot be imported into it.

**Can I import a scanned PDF?**
No. Only text-based PDF statements can be read. Use the CSV or Excel export of your bank instead.

## Categories

**Why is a transaction in the wrong category?**
Change it with a double-click and choose **always** to create a rule, or add a rule in [Categories & Rules](Categories-and-Rules). Your rules always win over the built-in rules.

**Two of my rules match the same transaction. Which one wins?**
The one with the **smaller priority number**.

**Why isn't a money transfer counted as an expense?**
Moves between your own accounts are not spending. They are put into **Money transfer**, which is never counted as income or expense.

**What counts as income?**
Only **Salary**, **Other Income** and **Interest**. A refund booked under another category is not income.

## Predetermined costs

**A cost shows as unpaid although I paid it.**
* Check that the search text appears in the payment (description, depositor or recipient).
* Check the **allowed shift**: the payment may have come too early or too late.
* If an **account** is set, the payment must come from that account.
* A payment booked as **Money transfer** never counts as an expense. Change its category, for example to a savings category.

**My incomes of last month are not shown this month.**
Every month has its own incomes list. Click **Copy previous month**.

## Dashboard and advisor

**The Spending Advisor shows no budget.**
It needs at least one complete month with income (*Salary*, *Other Income* or *Interest*).

## Program

**Pouly does not open a second window.**
Pouly runs only once at a time. Starting it again brings the open window to the front.

**An error message appeared.**
Pouly keeps running and your data is not affected. Details are written to `%USERPROFILE%\.avarwand\pouly\pouly-error.log`. Please send this file to [avarwand@yahoo.com](mailto:avarwand@yahoo.com) with a short description of what you did.

**Pouly closed unexpectedly.**
At the next start, Pouly offers to restore your unsaved work.

**How do I move my data to another PC?**
Copy the whole project folder and open it there with **File → Open project…**. See [Projects & Saving](Projects).

## Contact

Suggestions and bug reports are welcome by email: 📧 [avarwand@yahoo.com](mailto:avarwand@yahoo.com)
