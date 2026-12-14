# Transactions

The **Transactions** tab lists every booking of the shown currency.

## Columns

\#, Date, Depositor, Recipient, Description, Category, Amount, Account and Note. **IBAN**, **Card number** and **Other party** can be shown too.

* **#** always counts the rows from the top, whatever you sort by.
* Income rows are **green**.
* In English and German, amounts stand on the left of their cells; Persian texts are right-aligned, and mixed Persian / English texts (for example `برداشت با POS`) are shown in the right order.

Click a header to **sort**, drag it to **move** a column, right-click it to **show or hide** columns. The layout is remembered. Sorting and searching stay quick even with many thousands of transactions.

## Filters

**Period** and **Account** sit at the top right, next to the dates.

| Period | Meaning |
|---|---|
| All time | Every transaction |
| This year / Last year | Calendar year |
| This month / Last month | Calendar month |
| Since last… | The last N week(s) or month(s), for example *Since last… 3 Month(s)* |
| Custom… | Your own start and end date |

* **Categories**: tick one or several categories in the drop-down and press **Filter**.
* **Income & expenses / Expenses only / Income only**:
  * *Income only* shows what is booked as **Salary**, **Other Income** or **Interest**.
  * *Expenses only* shows negative amounts, but never **Money transfer**.

## Search

Choose the column after **According to:** (Recipient by default; also date, depositor, description, category, amount, account, note, IBAN, card number, other party) and type. Search starts a moment after you stop typing, and the hits are highlighted in **orange**.

The line above the list shows the **number of transactions** and their **sum** (red when negative, green when positive).

## Notes

* **Double-click a note** to write your own text for a transaction. It is saved with the transaction and can be searched.
* For **several rows**: select them (Ctrl / Shift + click, ending on a Note cell), type the note and press **Enter**; all selected rows get it. Or right-click → **Set note for … selected**.

## Copy

Double-click a **depositor, recipient, description or amount** to copy it. A short note below Undo / Redo confirms it.

## Change a category

Double-click a **category** to change it. Pouly asks whether to change:

* only **this row**,
* **all rows of the same party**, or
* **always** (a rule is created, see [Categories & Rules](Categories-and-Rules)).

You can turn this question off in [Settings](Settings).
