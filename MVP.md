# Idea

I pay for purchases with several bank cards from different banks depending on cashback options, and I pay for some purchases in cash. Each bank provides analytics in the app, but they are different and not combined between different banks. I want to develop an app that will collect information from all my banks, aggregate it, and show me analytics of my expenses.

# Interaction

Not all of my banks allow exporting the purchase list to an Excel file. Therefore, I will need to parse the purchase data through my personal bank accounts. Interactions with the application will roughly be as follows:

1. Clone this repository.
2. Sign in to each bank account, copy the cookies, and save them to a file.
3. Run the application, specifying the date range for which purchases should be collected.

After this step, you will receive an Excel file containing the full purchase list, analytics, and charts.

# Excel file columns

| Column      | Description                                                                                             |
|-------------|---------------------------------------------------------------------------------------------------------|
| Date        |                                                                                                         |
| Time        |                                                                                                         |
| Amount      | Negative for outcomes, positive for incomes                                                             |
| MCC         | [List](https://mcc-codes.ru/)                                                                           |
| Category    | [Mapping MCC -> Category](https://cdn1.ozone.ru/s3/ob-landing/static/docs/ecom/products/mcc-codes-9.pdf)|
| Merchant    |                                                                                                         |
| Cashback    |                                                                                                         |
| Bank        |                                                                                                         |
| Card number |                                                                                                         |

# Technical stack

- Language: Go
- Packages:
  - Excel: github.com/xuri/excelize
- Visualization: Excel

# Post MVP features

- Google shreadsheet support