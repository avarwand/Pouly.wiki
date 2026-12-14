# Categories & Rules

This tab decides **which category every transaction gets**. It has five lists: **Categories**, **My Rules**, **Most common uncategorized Payees**, **Common Depositors** and the **built-in rules**.

* A **period and account filter** at the top applies to all numbers on this tab (default: all time).
* All lists show only the **currency** chosen at the top right of the window.
* Each list has its own **search field**.

## Categories

Every category with its type (built-in or own), number of transactions, expenses, income, total and number of rules.

| Button | What it does |
|---|---|
| **Add category…** | Creates your own category |
| **Rename…** (also double-click) | Transactions and rules move to the new name |
| **Delete…** | Its transactions move to another category (*Uncategorized* by default) |

*Uncategorized* and *Money transfer* are protected and cannot be renamed or deleted. Money transfers are never expenses, so their **Expenses** column always shows 0.

### Built-in categories

Bank Fees · Bank loan installment · Clothing / Daily Purchase · Credit Assistance · Donations · Electricity Costs · Entertainment · Fuel · Gas Costs · Groceries · Health · Home Purchase · House Rent · Insurance · Interest · Legal Fees · Money Paid Back · **Money transfer** · Online Shopping · **Other Income** · Phone & Internet · Restaurants & Cafés · **Salary** · Shopping · Sports & Fitness · Subscriptions · Taxes · Transport · Travel · Uncategorized · University Tuition

All built-in categories are translated into German and Persian. Money that comes in and matches no rule is put into **Other Income**; expenses that match no rule stay **Uncategorized**.

### Special categories

| Category | Meaning in Pouly |
|---|---|
| **Salary**, **Other Income**, **Interest** | The only categories that count as **income**, everywhere in Pouly |
| **Money transfer** | Moves between your own accounts. Never income, **never an expense** |
| **Uncategorized** | Expenses no rule matched; a good place to start creating rules |

## My Rules

Each rule says **what to look for** (*Contains*) and **where** (*Search in*):

* description or other party,
* description,
* depositor,
* recipient,
* depositor or recipient,
* note,
* **amount**,
* or all of them.

The text can be a plain word (matched as typed, so `C&A` or `(Berlin)` work) or a regular expression such as `rewe|edeka`.

### Rules on the amount

With *Search in: Amount* the rule compares numbers. Amounts can be written as `12.99`, `12,99`, `1.234,56` or in Persian digits.

| You type | It finds |
|---|---|
| `12.99` | 12.99 and −12.99 |
| `-12.99` | only the expense of 12.99 |
| `+12.99` | only the income of 12.99 |
| `10-20` or `10..20` | every amount from 10 to 20 |
| `>100`, `<5`, `>=100`, `<=5` | bigger or smaller amounts |

A text that is not an amount turns **red** and cannot be saved; hover over the cell to see the formats.

### Second condition

A rule can have a second condition:

* **and**: both must match (for example *amount 12.99* **and** *recipient Netflix*),
* **or**: one of them is enough.

### Priority (1–999)

Pouly goes through your rules from the **smallest number to the largest**. The **first** rule that matches gives the category; the rules after it are not used for that transaction.

* Give a **specific** rule a small number (for example 10 for *Netflix → Subscriptions*).
* Give a **broad** rule a larger number (for example 80 for *card payment → Shopping*).
* Rules with the same number are checked in the order they were made.

### Your rules always win

* Your rules are always checked **before** the built-in rules, whatever their number.
* **Saving** applies your rules at once to every matching transaction, also to ones whose category was changed by hand.
* **Save & re-apply to all transactions** re-categorizes all transactions, but keeps categories you changed by hand.

In the rules table, the mouse wheel scrolls the list; drop-downs and priorities change only by clicking or typing.

## Built-in rules

**Show built-in Rules…** opens the rules Pouly comes with (German, English and Persian bank texts, for example *rewe, edeka, aldi* → Groceries or *حقوق* → Salary). You can change, add or remove them, or **restore the defaults**.

## Most common uncategorized Payees

The payees that most often have no category. **Double-click** a row to create a rule for it.

## Common Depositors

Everyone who paid money in during the selected period **at least once more than 5 % of the period's largest deposit**. Depositors with only tiny deposits are left out, and money transfers between your own accounts do not count.

Columns: depositor, number of deposits, largest deposit, total and last deposit. **Double-click** a row to create a rule for it (for example to put an employer into *Salary*).

## Export and import rules

* **Export Rules…** saves your rules and the built-in rules in one file.
* **Import Rules…** adds them to your rules or replaces them, for example in another project.

## Rules and categories per currency

Every currency has its **own** rules and categories. The first time you switch to another currency, its rules and categories start as the defaults. See [Currencies](Currencies).

## Money transfers

Moves between your own accounts (as defined in your [Profile](Profile)) are recognized and put into **Money transfer**, unless one of your own rules says otherwise.
