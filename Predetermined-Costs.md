# Predetermined Costs

**Predetermined costs** are the payments you expect: rent, insurance, subscriptions, loan instalments and similar. Pouly checks every month whether they were paid, and how much. Next to the list, the **Incomes** panel holds the incomes of each month and shows what is left after the costs.

## Define a cost

Click **Add cost…**. To change a cost, select it and click **Edit…**, or double-click its row. A cost has:

| Field | Meaning |
|---|---|
| **Name** | For example *Rent* |
| **Text to find the payment** | A word from the payment, for example the landlord's name |
| **Or by categories** | One or several categories (see below) |
| **Amount** | The planned amount |
| **First due date** | When the cost is due for the first time |
| **Repeats every** | N weeks, months or years |
| **Allowed shift** | How many days earlier or later a payment may come and still count |
| **Ends on** | Optional end date |
| **Account** | Optional; only payments from this account count |
| **Active** | Inactive costs stay in the list, grey and crossed out |

### Or by categories

Instead of (or together with) the text, choose **one or several categories**. All expenses of these categories are then added up per month, each in the month it was booked, as the payments of the cost.

* Without a name, the cost is named after the categories (for example *Groceries + Shopping*).
* The categories' **average per month of the last 3 months** is shown next to the planned amount; **Use** takes it over.
* **Money transfer** cannot be chosen, because money transfers are never expenses.

### Exceptions

| Exception | Use it when |
|---|---|
| **From … on** | The amount changed (earlier payments are still compared with the old amount) |
| **Every year in** | A different amount in a certain month every year |
| **Only on** | A different amount on one date |
| **Not due** | The cost is not due on a date |

Any future date can be chosen. A new exception starts on the first day of the next month, or of the month selected in the list. Amounts and dates can be changed digit by digit; the cursor stays where you type.

## The month view

The list shows **one month**: month and year at the top, **◀ ▶** for the previous / next month and **This month** to go back.

* Every cost has one row. Several payments of a cost in the same month are added up.
* A cost appears only from the month it starts in up to the month of its end date.
* **Total paid**, above the list on the right, shows the total of all paid amounts in the list as shown.

### Colours

| Colour | Meaning |
|---|---|
| 🟩 **Green** | Paid as planned |
| 🟧 **Orange** | Paid more |
| 🟦 **Blue** | Paid less |
| 🟥 **Red** | Not paid, although the month is over |
| Red text | Due date passed |
| Grey | Not due this month |

A cost whose planned amount is 0 always counts as paid (0) and is green.

## Item based

Tick **Item based** to see **one cost** (chosen in the drop-down) for the 12 months up to the selected month, never beyond the current month and never before the project's oldest transaction. **Previous year** / **Next year** move the 12 months. Click *Month* to sort by date.

## Incomes

The **Incomes** panel on the right (not shown in *Item based*) lists the incomes of the **shown month**, with **Name** and **Amount**. **Every month has its own list.**

* **Name**: double-click to pick from everyone who paid money in during the shown month, the month before or the month after. *Salary*, *Other Income* and *Interest* come first, each by largest total; interest without a depositor appears as **Interest**. You can also type any name.
* **Amount**: type it yourself, for example `2500`, `2500.50` or `2.500,50`.
* The **empty row** adds a new income; **Remove selected** removes incomes.
* The last row, **Sum**, is the month's total, filled in by Pouly.
* **Copy previous month** takes over the incomes of the last earlier month that has incomes (for example a salary).

The lists are kept in the project, per currency, can be undone and exported.

### Income Balance

At the bottom right, **Income Balance** shows what is left of the month's incomes after its costs:

> Income Balance = Sum of incomes − costs of the month

For each cost, the **paid** amount counts where it was paid, otherwise its **planned** amount. Costs not due this month and inactive costs do not count. The balance is **green** when something is left and **red** when the costs are higher.

## More buttons

| Button | What it does |
|---|---|
| **Duplicate…** (Ctrl+D) | New cost as a copy of the selected one |
| **Suggest from recurring payments** | Fills in a new cost from a regular payment in your transactions that is not a predetermined cost yet |
| **Delete** | Removes the selected cost |

## On the Dashboard

The [Dashboard](Dashboard) has a **Predetermined costs** chart, and the [Spending Advisor](Spending-Advisor) shows how much of your budget is free after these costs.
