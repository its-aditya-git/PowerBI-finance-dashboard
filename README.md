# FinSight: Finance Analysis Dashboard

FinSight is a Power BI dashboard I built to make transaction data easier to read. Instead of scrolling through rows of records, you can see how much money is moving, what is being collected in fees and tax, and where it comes from.

The project uses sample data

## Questions it answers

- What are the total amount, transaction count and average transaction value?
- How much is collected in fees and tax?
- How do the figures change from month to month?
- How are fees split between successful, failed and pending transactions?
- Which customer segments and states contribute the most?
- Which transaction types stand out?

## What's inside

- **Summary cards** for the headline numbers
- **Monthly trend** to spot rises and dips
- **Breakdowns** by status, customer segment, state and gender
- **Transaction type table** with colour highlighting for quick comparison
- **Metric selector and filters** to focus on what you want to see

## The data

There are two main tables, connected through `customer_id`.

- Customers: profile details such as city, state, occupation, segment, income and join date
- Transactions: date, account, type, channel, merchant category, amount, fee, tax and status

