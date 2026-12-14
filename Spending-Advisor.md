# Spending Advisor

The **Spending Advisor**, at the end of the [Dashboard](Dashboard), turns your own history into a simple monthly and daily budget.

## Your savings goal

Set the share of your income you want to keep, for example **20 %** (the default). The goal is remembered for each project and currency.

## What Pouly works out

From your **typical monthly income** (the median of your last complete months with income; income = *Salary*, *Other Income* and *Interest*):

| Figure | Meaning |
|---|---|
| **Most per month** | Typical income × (1 − savings goal) |
| **Free after predetermined costs** | What is left of it after your [predetermined costs](Predetermined-Costs) |
| **Still left this month** | Most per month − what you have spent this month |
| **Per day until the month ends** | Still left ÷ days left |
| **Per day in the coming months** | Most per month ÷ 30.4 |

Months without any income are left out of the typical income. Money transfers are neither income nor expenses.

## Ratings

The selected period and each of the last 12 months are rated by their savings rate:

| Rating | Meaning |
|---|---|
| **Very good** | Savings rate at least 10 points above your goal |
| **Good** | Goal reached |
| **OK** | At least half of the goal |
| **Bad** | Less than half of the goal |
| **Worse** | More spent than earned |
| **Critical** | Savings rate below −25 % (more than 125 % of the income spent), or spending without any income. Shown in white on dark red. |

The table of the last months shows income, expenses, saved, savings rate and rating for each month.

> The Spending Advisor is simple arithmetic on your own history. It is not financial advice.
