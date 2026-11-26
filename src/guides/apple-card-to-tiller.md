+++
title = "Send Apple Card transactions to your Tiller spreadsheet"
nav_title = "Tiller"
seo_title = "Apple Card to Tiller: add transactions to your sheet"
description = "Tiller cannot connect to Apple Card. WalletFeed adds your Apple Card, Apple Cash and Savings transactions to your Tiller spreadsheet in Google Sheets."
group = "Budgeting apps"
order = 82
related = ["guides/apple-card-to-google-sheets", "guides/apple-card-budget-apps", "guides/apple-card-plaid", "docs/destinations"]
updated = 2026-11-26
+++

WalletFeed sends your Apple Card, Apple Cash and Savings transactions from your iPhone to your Tiller spreadsheet in Google Sheets. You select the spreadsheet when you connect your Google Account. Then WalletFeed adds each transaction to the **Transactions** tab, with the transactions from Tiller.

Tiller does not connect to Apple Card. The Tiller help page [Tiller Supported Financial Institutions and Accounts](https://help.tiller.com/en/articles/432693-tiller-supported-financial-institutions-and-accounts) has this sentence: "The connection to Apple Card is not supported by our data provider."

## Before you start

You must have these items:

- An iPhone with iOS 26 or a newer version (WalletFeed is available only in the US)
- WalletFeed on your iPhone, with access to your Apple Card, Apple Cash or Savings account
- [WalletFeed Pro](/docs/walletfeed-pro/) (a subscription with a 1-week free trial, or a one-time Lifetime purchase)
- A Google Account
- A Tiller spreadsheet in Google Sheets, with its **Transactions** tab.

> **Note:** WalletFeed can open only the spreadsheet that you select, and the spreadsheets that it makes. It cannot open your other files in Google Drive.

## Your sign-in stays on your iPhone

- WalletFeed keeps your Google sign-in in the Keychain on your iPhone. iOS encrypts the Keychain.
- Your Google sign-in does not go to iCloud Keychain or to your other devices.
- WalletFeed has no account, and no WalletFeed server keeps your Google sign-in. No person at WalletFeed can see or get your Google sign-in.
- Your iPhone sends your Google sign-in only to Google, in each request to Google.
- When you delete the destination, WalletFeed deletes your Google sign-in from your iPhone. You can also remove WalletFeed from your Google Account.

## Step 1: Add Tiller in WalletFeed

1. On your iPhone, open WalletFeed.
2. Tap **Destinations** at the bottom of the screen.
3. Tap **+** at the top of the screen.
4. In **Budgeting**, tap **Tiller**.
5. If WalletFeed shows **WalletFeed Pro**, get [WalletFeed Pro](/docs/walletfeed-pro/).

   Result: WalletFeed shows the **Tiller** screen.

## Step 2: Connect your Google Account and select the spreadsheet

Use the Google Account that has your Tiller spreadsheet.

1. Tap **Sign In with Google**.
2. On the Google page, get access to your Google Account.
3. Give WalletFeed access to the files that you select.
4. In the list of your spreadsheets, select your Tiller spreadsheet.

   Result: WalletFeed shows **Signed In** and the name of the spreadsheet.

To use a different spreadsheet, tap **Select Another Spreadsheet**.

## Step 3: Add the destination

1. Tap **Add** at the top of the screen.

   Result: WalletFeed shows a message before it sends data.

   The message shows the data that the spreadsheet will receive, the Wallet accounts and the start date.

2. Tap **Send**.

   Result: WalletFeed starts to add your posted transactions to the **Transactions** tab.

If you tap **Cancel** in the message, WalletFeed sends no transactions and removes the destination.

## Columns in the spreadsheet

The Tiller help page [Transactions Sheet Columns](https://help.tiller.com/en/articles/432681-transactions-sheet-columns) gives the columns of the **Transactions** tab. WalletFeed puts this data in each row that it adds:

| Column | Data from Wallet |
| --- | --- |
| **Date** | The date of the transaction. |
| **Description** | The merchant name, or the description if Wallet has no merchant name. |
| **Category** | Empty. You or Tiller set the category. |
| **Amount** | The value of the transaction. Purchases and fees have a minus sign. Payments and refunds have no minus sign. |
| **Account** | The Wallet account, for example Apple Card. |
| **Account #** | Empty. |
| **Institution** | `Apple` |
| **Month** | The first day of the month of the transaction. |
| **Week** | The Sunday of the week of the transaction. |
| **Transaction ID** | `walletfeed:`, then the ID of the transaction. |
| **Account ID** | `walletfeed:`, then the ID of the Wallet account. |
| **Check Number** | Empty. |
| **Full Description** | The description of the transaction with no changes. |
| **Date Added** | The date when WalletFeed added the row. |

WalletFeed finds each column by its name in row 1. Thus, the sequence of the columns is not important. WalletFeed puts no data in a column that is not in this table. It does not change the other tabs of the spreadsheet.

> **Caution:** Do not change the name of the **Transaction ID** column, and do not change the text in its cells. WalletFeed uses this column to find the transactions that the spreadsheet has.

## Balances in the Balance History tab

Tiller gets the balance of each account from the **Balance History** tab, not from the transactions. Thus, WalletFeed also adds rows to this tab. When the balance of a Wallet account changes, WalletFeed adds one row for that account.

| Column | Data from Wallet |
| --- | --- |
| **Date** and **Time** | The date and the time (UTC) when WalletFeed added the row. |
| **Account** | The Wallet account, for example Apple Card. |
| **Account ID** | `walletfeed:`, then the ID of the Wallet account. The transactions of the account have the same ID. |
| **Balance ID** | `walletfeed:`, then an ID of the balance. |
| **Institution** | `Apple` |
| **Balance** | For Apple Card, the balance that you owe, with no minus sign. For Apple Cash and Savings, the balance of the account. |
| **Month** and **Week** | The first day of the month and the Sunday of the week. |
| **Type** | `Credit` for Apple Card. Empty for Apple Cash and Savings. |
| **Class** | `Liability` for Apple Card. `Asset` for Apple Cash and Savings. |

If the spreadsheet has no **Balance History** tab, WalletFeed adds only the transactions. In some Tiller templates, the tab is hidden. WalletFeed does not change or delete a row in this tab.

## New and changed transactions

WalletFeed adds a transaction to the spreadsheet only after the charge posts. It adds each transaction one time, below the last row.

WalletFeed does not change or delete a row after it adds the row. Thus, your categories and your other changes in a row stay. If Wallet changes or removes a transaction after it posts, the row in the spreadsheet does not change.

While WalletFeed is open, the spreadsheet receives new transactions in seconds. When WalletFeed is not open, iOS starts WalletFeed approximately 1 hour or less after a change in Wallet. If [Background Sync](/docs/background-sync/) is on in **Settings** › **Sync**, WalletFeed then adds the new transactions.

## Send previous transactions

A new destination also receives previous transactions from the start date in **Settings** › **Sync** › **Initial History**. **Initial History** is **All** until you change it. After you add the destination, you can send the transactions of a different period with [Send History](/docs/send-history/) on the destination screen. WalletFeed adds only the transactions that the spreadsheet does not have.

## Change or remove the destination

### Send only some transactions

1. In WalletFeed, tap **Destinations**.
2. Tap the destination.
3. Set **Filter** to on (refer to [Choose what a destination receives](/docs/choose-what-to-send/)).

### Remove the destination

1. In WalletFeed, tap **Destinations**.
2. Tap the destination.
3. Tap **Delete**.
4. Tap **Delete** again.

After you delete the destination, the spreadsheet and its rows stay in your Google Drive.

## If there is a problem

First, tap **Send Test** on the destination screen. For Tiller, **Send Test** reads the **Transactions** tab and adds no row.

### If WalletFeed shows "has no Transactions tab"

The spreadsheet that you selected has no tab with the name **Transactions**.

1. Tap **Sign In with Google** again.
2. Select the spreadsheet that Tiller fills.

### If WalletFeed shows "No spreadsheet was selected."

You closed the list of spreadsheets before you selected one.

1. Tap **Sign In with Google** again.
2. Select your Tiller spreadsheet.

### If WalletFeed shows "The Transactions tab has no Transaction ID column. Add it to row 1."

Row 1 of the **Transactions** tab has no cell with the text `Transaction ID`.

1. Open the spreadsheet in Google Sheets.
2. In row 1 of the **Transactions** tab, type `Transaction ID` in the cell above the IDs.
3. In WalletFeed, tap **Sync Now** in **Settings** › **Sync**.

### If WalletFeed shows "Signed out" or "Authentication failed"

Google did not accept the sign-in that WalletFeed has.

1. In WalletFeed, tap **Destinations**.
2. Tap the destination.
3. Tap **Sign In Again**.
4. Use the Google Account that has the spreadsheet.
5. Select the same spreadsheet.

### If the spreadsheet has the same transaction in two rows

The two rows have the same text in **Transaction ID**. Delete one of the rows. The Tiller help pages also give a tool that removes rows with the same **Transaction ID**.

### If a pending charge is not in the spreadsheet

WalletFeed adds a charge only after it posts. Wallet shows the status of each charge.
