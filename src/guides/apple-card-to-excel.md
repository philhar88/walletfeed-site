+++
title = "Open Apple Card transactions in Excel"
nav_title = "Excel"
seo_title = "Apple Card to Excel: your transactions in a workbook or a CSV file"
description = "WalletFeed writes your Apple Card transactions to an Excel workbook or a CSV file on your iPhone. Excel opens the file on a Mac or a PC."
group = "Sheets and databases"
order = 70
related = ["guides/apple-card-to-csv", "guides/apple-card-to-google-sheets", "docs/export-csv"]
updated = 2026-11-26
+++

WalletFeed writes your Apple Card, Apple Cash and Savings transactions to a file that Excel opens on a Mac or a PC. On your iPhone, you can make a CSV file with [**Export CSV**](/docs/export-csv/). With [WalletFeed Pro](/docs/walletfeed-pro/), WalletFeed keeps an Excel workbook or a CSV file in iCloud Drive and updates it.

An Excel workbook has your transactions and three summary sheets: By Month, By Category and By Merchant.

## Before you start

You must have these items:

- An iPhone with iOS 26 or a newer version
- WalletFeed on your iPhone
- Excel on a Mac or a PC
- iCloud Drive on your iPhone and on your computer
- WalletFeed Pro, for a workbook or a file that WalletFeed updates.

You can also use a different folder in the Files app, for example a folder in Dropbox.

WalletFeed is available only in the US. WalletFeed Pro is a subscription with a 1-week free trial, or a one-time Lifetime purchase.

## Step 1: Make a file on your iPhone

Do one of these procedures.

### Make a CSV file one time

WalletFeed Pro is not necessary for **Export CSV**.

1. On your iPhone, open WalletFeed.
2. At the top of the screen, tap **Settings** (the gear button).
3. In the **Data** section, tap **Export CSV**.

   ![The Settings screen shows Export CSV below Data.](app:docs-settings-3)

4. Tap **Range**.
5. Select **This Month**, **Last Month**, **Last 90 Days**, **This Year**, **Last Year** or **All**.

   **Transactions** shows the number of transactions in the range.

   ![The Export CSV screen shows the range This Month and the number of transactions.](app:docs-export-csv)

6. Tap **Export**.

   Then, iOS shows a menu.

7. Tap **Save to Files**.
8. Save the file in a folder in iCloud Drive.

   The name of the file includes the range, for example `Apple Card This Month.csv`.

> **Note:** In the menu that iOS shows after you tap **Export**, you can also tap a different app to send the file to your computer. WalletFeed keeps no copy of the file. The file goes only to the folder or the app that you select.

### Get an Excel workbook for each year (WalletFeed Pro)

With WalletFeed Pro, WalletFeed writes one Excel workbook for each year to a folder that you select. When a transaction in a year changes, WalletFeed writes the workbook for that year again.

1. On your iPhone, open WalletFeed.
2. Tap **Destinations**.
3. Tap **+** at the top of the screen.
4. In the search field, type `Excel`.
5. Tap **Excel Workbook**.

   If you do not have WalletFeed Pro, WalletFeed shows the WalletFeed Pro screen first. After you start the free trial or get WalletFeed Pro, the **Files** screen opens.

6. Make sure that **Format** is **Excel Workbook**.
7. Tap **Folder**.
8. Select a folder in iCloud Drive.

   After you select a folder, you can tap **Add**.

9. To give the workbooks a different name, type the name in **Name**.

   If you do not change the name, the name of the workbook for 2026 is `WalletFeed 2026.xlsx`.

10. Tap **Add**.

    The message **Save Transactions to Files?** opens. The message shows the data that the folder will receive, the accounts and the start date.

11. Tap **Save**.

    Then, WalletFeed writes one workbook for each year that has transactions.

> **Note:** WalletFeed writes the full workbook each time. Your changes to a workbook do not stay. To make charts or add notes, use a different workbook.

### Update a CSV file in iCloud Drive (WalletFeed Pro)

With WalletFeed Pro, WalletFeed writes your transactions to a CSV file in a folder that you select. When your transactions change, WalletFeed updates the file.

1. On your iPhone, open WalletFeed.
2. Tap **Destinations**.
3. Tap **+** at the top of the screen.

   ![The Destinations screen has no destinations and shows the + button at the top.](app:docs-destinations-empty-pro)

4. In the search field, type `Excel`.
5. Tap **CSV File**.

   If you do not have WalletFeed Pro, WalletFeed shows the WalletFeed Pro screen first. After you start the free trial or get WalletFeed Pro, the **Files** screen opens.

6. Make sure that **Format** is **CSV**.
7. Make sure that **Save As** is **One File**.

   With **One File**, all your transactions are in one file. WalletFeed puts the newest transaction first.

   ![The Files screen shows CSV in Format and One File in Save As.](app:docs-setup-csv-file)

   > **Note:** With **One File per Month**, each month has a different file, for example `WalletFeed 2026-10.csv`.

8. Tap **Folder**.
9. Select a folder in iCloud Drive.

   After you select a folder, you can tap **Add**.

10. To give the file a different name, type the name in **Name**.

    If you do not change the name, the name of the file is `WalletFeed Transactions.csv`.

11. Tap **Add**.

    The message **Save Transactions to Files?** opens. The message shows the data that the folder will receive, the accounts and the start date.

12. Tap **Save**.

    Then, WalletFeed writes your transactions to the file.

> **Note:** WalletFeed has no account, and no WalletFeed server keeps your transactions or keys. WalletFeed keeps no copy of the file. The file is in the folder that you selected.

## Step 2: Open the file in Excel

1. On your Mac or PC, find the file, for example in iCloud Drive.
2. Open the file in Excel.

   Excel shows one row for each transaction. In a workbook, the rows are on the **Transactions** sheet.

3. If WalletFeed updates the file, save your changes in a copy that has a different name.

> **Note:** A CSV file from a CSV File destination starts with a UTF-8 byte order mark. As a result, Excel shows a name such as Zuni Café correctly. A file from **Export CSV** does not have this mark. If Excel shows incorrect characters in a name, refer to [Opening CSV UTF-8 files correctly in Excel](https://support.microsoft.com/en-us/office/opening-csv-utf-8-files-correctly-in-excel-8a935af5-3416-4edd-ba7e-3dfd2bc4a032) on the Microsoft website.

> **Note:** When WalletFeed updates a CSV file, WalletFeed removes the columns that it does not write. WalletFeed also removes the rows that have no WalletFeed ID. With **One File per Month**, WalletFeed writes the file for a month again. As a result, your changes to that file do not stay.

## Sheets in the workbook

An Excel workbook from WalletFeed has four sheets:

| Sheet | Contents |
| --- | --- |
| Transactions | One row for each transaction. The newest transaction is first. The first row has filter buttons. |
| By Month | One row for each month: Spent, Other Credits and the number of transactions. |
| By Category | One row for each WalletFeed category: Spent and the number of transactions. The largest value is first. |
| By Merchant | One row for each merchant: Spent and the number of transactions. The largest value is first. |

Each summary sheet has a Total row at the bottom.

Spent is the total of your purchases, fees and interest charges, minus your refunds. Spent does not include payments to the card or transfers. It includes pending transactions. The Spending screen in WalletFeed uses the same rule.

Other Credits is the total of the credits that are not refunds, payments to the card or transfers, for example interest from Savings.

In By Category and By Merchant, the number of transactions includes only the transactions that are in Spent.

The cells in the summary sheets are formulas that use the Transactions sheet. WalletFeed also writes the result of each formula to the workbook. As a result, an app that does not calculate formulas shows the values.

## Columns in the file

The first row has the names of the columns. Each row after it is one transaction. A CSV file and the Transactions sheet of a workbook have these columns:

| Column | Value |
| --- | --- |
| Date | The date of the transaction, for example 2026-10-30. |
| Posted Date | The date that the transaction posted. For a pending transaction, this cell has no date. |
| Merchant | The name of the merchant. If Wallet has no merchant name, this cell has the text from Description. |
| Description | The description of the transaction from Wallet. |
| Original Description | The text of the transaction from the card network. |
| Amount | The value, for example `-23.40`. It is less than zero for a charge and more than zero for a payment or a refund. |
| Currency | The currency code, for example USD. |
| Direction | `debit` if Amount is less than zero, or `credit` if Amount is more than zero. |
| Status | The status from Wallet, for example `pending`, or `booked` for a posted transaction. A file from **Export CSV** can also have `rejected` for a declined transaction. |
| Type | The type from Wallet, for example `pointOfSale` or `refund`. |
| Category | The WalletFeed category, for example Groceries. |
| MCC | The merchant category code, for example 5411. |
| Account | The name of the Wallet account, for example Apple Card. |
| Foreign Amount | For a transaction in a different currency, the value in that currency. A purchase has a minus sign, as in Amount. |
| Foreign Currency | The code of the currency in Foreign Amount, for example EUR. |
| Exchange Rate | For a transaction in a different currency, the exchange rate from Wallet. |
| WalletFeed ID | The ID of the transaction. WalletFeed uses it to find the row of a transaction that changes. |

A file from an earlier version of WalletFeed gets the Exchange Rate column when WalletFeed updates the file. WalletFeed also adds a minus sign to each Foreign Amount of a purchase in that file. A file from One File per Month keeps its columns until WalletFeed writes that month again.

In a CSV file, WalletFeed puts an apostrophe (`'`) before text that starts with `=`, `+`, `-` or `@`. As a result, Excel reads the cell as text and does not use it as a formula.

In a workbook, Date and Posted Date are dates. Amount, MCC, Foreign Amount and Exchange Rate are numbers, and MCC shows four digits. The other columns are text, and WalletFeed adds no apostrophe.

## Changes to the file

WalletFeed does not update a file from **Export CSV**. While WalletFeed is open, the file of a CSV File or Excel Workbook destination receives changes in seconds. When WalletFeed is not open, iOS starts WalletFeed approximately 1 hour or less after a change in Wallet. If [Background Sync](/docs/background-sync/) is on in **Settings** › **Sync**, WalletFeed then updates the file.

If WalletFeed cannot open the folder at that time, the file receives the changes when one of these conditions occurs:

- You open WalletFeed.
- A Shortcuts automation starts WalletFeed.
- iOS starts WalletFeed while your iPhone charges.

A pending transaction is in the file with the status `pending` or `authorized`. When the transaction posts, WalletFeed changes the same row. WalletFeed removes declined transactions from the file. A refund is a new row that has a value more than zero in Amount.

With **One File per Month**, WalletFeed writes the file for a month again each time that a transaction in that month changes.

With an Excel Workbook destination, WalletFeed writes the workbook for a year again each time that a transaction in that year changes. A pending transaction is a row on the Transactions sheet. When the transaction posts, the workbook shows the posted transaction.

## Send previous transactions

A new destination also receives previous transactions from the start date in **Settings** › **Sync** › **Initial History**. **Initial History** is **All** until you change it. You can select **Today**, **30 Days**, **90 Days**, **1 Year** or **All**.

To send previous transactions to a destination after you add it:

1. On your iPhone, open WalletFeed.
2. Tap **Destinations**.
3. Tap the destination, for example **WalletFeed Transactions**.
4. Tap **Send History**.
5. Select **30 Days**, **90 Days**, **1 Year** or **All**.

WalletFeed does not make two rows for one transaction. With **One File**, it finds the row that has the WalletFeed ID of the transaction and changes that row. With an Excel Workbook destination, it writes the workbook for each year again. For more information, refer to [Send History](/docs/send-history/).

## Change or remove the destination

To change the destination, tap it in [**Destinations**](/docs/destinations/). You can make these changes:

- To write only some transactions to the file, set **Filter** to on. Then, select accounts in **Accounts** or categories in **Categories**, or type a value in **Minimum**.
- To use a different folder, tap **Change Folder**. Then, select the folder. WalletFeed writes your transactions from the start date to a file in that folder.
- To stop the updates to the file but keep the destination, set **Enabled** to off.
- To change the name of the destination, type a different name in **Name**. The name of the file or the workbooks does not change.

With **One File**, WalletFeed does not remove the rows that it wrote before you changed the filter. With **One File per Month**, WalletFeed uses the filter each time that it writes the file for a month again. Then, WalletFeed removes the transactions that the filter does not include. An Excel Workbook destination uses the filter each time that it writes the workbook for a year again.

To remove the destination:

1. In **Destinations**, tap the destination.
2. Tap **Delete**.
3. In the message, tap **Delete** again.

The files and the transactions that WalletFeed wrote to them stay in the folder.

## If there is a problem

### If you cannot tap **Export**

You cannot tap **Export** while WalletFeed reads the transactions, or if the range has no transactions.

1. Wait until **Transactions** shows a number.
2. If the number is 0, tap **Range**.
3. Select a larger range, for example **All**.
4. Tap **Export**.

### If the destination shows "Can't open the folder. Choose it again."

WalletFeed cannot open the folder that you selected.

1. In **Destinations**, tap the destination.
2. Tap **Change Folder**.
3. Select the folder again.

WalletFeed writes your transactions to the file or the workbooks again. It does not make two rows for one transaction.

### If the destination shows "The file has no WalletFeed ID column. Rename it, then use Send History › All."

WalletFeed cannot find the rows that it wrote, because the file has no WalletFeed ID column. For example, this problem occurs if you remove the column in Excel.

1. On your computer, change the name of the file.
2. On your iPhone, in **Destinations**, tap the destination.
3. Tap **Send History**.
4. Select **All**.

WalletFeed makes a new file and writes your transactions to it.

### If your changes to a workbook do not stay

WalletFeed writes the full workbook for a year each time that a transaction in that year changes.

1. On your computer, make a new workbook that has a different name.
2. Put your charts, notes and formulas in the new workbook.

### If the file on your computer does not show new transactions

WalletFeed did not update the file after the last change in Wallet.

1. On your iPhone, open WalletFeed.
2. At the top of the screen, tap **Settings** (the gear button).
3. In the **Sync** section, tap **Sync Now**.

   Then, **Sync Now** shows the time of the last update.

4. If the file is open in Excel on your computer, close the file.
5. On your computer, open the file in Excel again.

### If Destinations shows "Sync Requires Pro"

You do not have WalletFeed Pro at this time. WalletFeed keeps the destination, but it does not update the file or the workbooks.

1. In **Destinations**, tap **Upgrade**.
2. Start the free trial, or get WalletFeed Pro.
