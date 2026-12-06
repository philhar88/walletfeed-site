# WalletFeed: Apple Card export and spending for iPhone

Export your Apple Card transactions, as they happen

Set it up once. From then on, every Apple Card, Apple Cash and Savings transaction goes straight from your iPhone to your spreadsheet, budgeting app or files, even when the app is closed. No account to create. And your transactions never touch our servers.

[Download on the App Store](https://apps.apple.com/app/apple-store/id6827429675?pt=125538749&ct=site&mt=8)

## Destinations

Add a destination, and it receives each new and changed transaction, straight from your iPhone. Destinations need WalletFeed Pro.

- Budgeting apps: BankSync, Lunch Money, PocketSmith, Firefly III, Sure, Toshl Finance, Wallet by BudgetBakers, YNAB and Tiller. BankSync also offers Sign In with BankSync.
- Accounting: QuickBooks Online, as credit card expenses and credits
- Sheets and databases: Google Sheets, Airtable, Notion, Coda, Supabase and Linear
- Automations: Zapier, Make and signed [webhooks](https://walletfeed.app/docs/webhooks/)
- Files: One CSV file, an Excel workbook a year, or a CSV, OFX, QIF or Quicken CSV file a month, in iCloud Drive or another folder
- Developers: AWS (Amazon S3, SQS, Kinesis Data Streams, DynamoDB and EventBridge), and GitHub, with Beancount, hledger or CSV files, kept up to date in a private repository

## Always up to date

- Background Sync: Your destinations update within the hour, even when WalletFeed is closed.
- Send History: By default, a new destination also receives your earlier transactions, at a pace the service accepts. With Send set to Each Transaction, Zapier, Make and Linear start 30 days back.
- Changes in place: When a charge posts, changes or is declined, WalletFeed updates or removes it by its Wallet ID, so nothing arrives twice.
- Shortcuts: Sync after each card tap, or get recent transactions in a shortcut.
- Export a file, free: Search your transactions and export a CSV file when you need one, with no subscription.

## Privacy

- Straight from your iPhone: Transactions go from your iPhone to the destinations you add, and nowhere else. Keys and sign-ins stay in the Keychain on your iPhone.
- No account: There’s nothing to sign up for, and WalletFeed doesn’t know who you are.
- No tracking: WalletFeed has no analytics, advertising or third-party code.
- No copy on a WalletFeed server: WalletFeed reads transactions from Wallet on your iPhone when it needs them and doesn’t keep a copy.
- On your iPhone: Apple Intelligence features run on the device, and nothing is sent to a server.

Read the [privacy policy](https://walletfeed.app/privacy/).

## Spending, free

WalletFeed also shows where your money goes.

- Spending: This month by day, category and merchant, compared with the same point last month.
- Accounts: Each account’s balance over a week to a year in a chart, with its credit, next payment, interest and fees.
- Transactions: Transactions from the Wallet accounts you share, grouped by month.
- Recurring Charges: Subscriptions and other charges that repeat, found in your history.
- Subscriptions: Every charge that repeats, with its next date and what they all cost each month and each year.
- Recurring Charge Alerts: A notification when a charge starts repeating or its price changes.
- Monthly Installments: Apple Card Monthly Installments charges, in their own section of Spending.
- Spending widget: This month’s spending and the same point last month, on your Home Screen or Lock Screen.
- Tax Pack: A year’s totals for each account. With the Yearly plan after its free trial, or Lifetime, share them as files for a tax preparer or an AI assistant.
- Siri and Shortcuts: Ask Siri to show your spending, search your transactions or send your question to Ask Spending.

## Apple Intelligence

- Ask Spending: Ask “dining this month vs last” to see a chart, the categories, the matching transactions and a summary.
- Monthly Summary: A short summary of your month, written from figures WalletFeed calculates.
- Search: Type “dining over $50 last month” to see those transactions and their total.
- Recurring charge names: “NETFLIX.COM 866-579” appears as Netflix, with the kind of service.

WalletFeed calculates every chart, total and list. Apple Intelligence runs on your iPhone and sees only what each feature needs. Requires an iPhone that supports Apple Intelligence, with Apple Intelligence turned on.

## Pricing

- Yearly: $4.99/year, 1 week free
- Monthly: $0.99/month, 1 week free
- Lifetime: $19.99, One payment

WalletFeed Pro adds destinations, Background Sync, Send History and the Shortcuts actions that send or get transactions. The spending features are free, including the Apple Intelligence ones. Yearly, after its free trial, and Lifetime also include the [Tax Pack](https://walletfeed.app/docs/tax-pack/)’s files. It works with Family Sharing. WalletFeed runs on iPhone with iOS 26 or later, in the US.

## Questions

- [How do new purchases reach my apps while WalletFeed is closed?](https://walletfeed.app/faq/#background-sync): After a change in Wallet, Apple’s FinanceKit starts WalletFeed in the background, and Background Sync updates your destinations within about an hour.
- [What happens when a charge posts, changes or is declined?](https://walletfeed.app/faq/#changes): WalletFeed matches each charge by its Wallet ID and updates it in place, so it doesn’t arrive twice. A declined charge is removed.
- [Does WalletFeed stay within each service’s limits?](https://walletfeed.app/faq/#limits): Yes. WalletFeed puts many transactions in one request where a service accepts that, and it spaces its requests to fit each service’s limits.
- [What’s the difference between Monthly and Each Transaction?](https://walletfeed.app/faq/#monthly): Monthly sends one Linear issue, or one Zapier or Make event, a month. Each Transaction sends every change as it happens.
- [Which accounts can WalletFeed read?](https://walletfeed.app/faq/#accounts): WalletFeed reads Apple Card, Apple Cash and Savings, the Wallet accounts that Apple’s FinanceKit lets apps read in the US.
- [Is there a version for iPad, Mac, Android or the web?](https://walletfeed.app/faq/#other-devices): No. Apple makes Wallet transactions available to apps only on iPhone.

Read the [FAQ](https://walletfeed.app/faq/).

## Guides

- [Apple Card and Plaid](https://walletfeed.app/guides/apple-card-plaid/): The apps that connect to Apple Card through Plaid, and what to do if yours can’t.
- [Download Apple Card transactions](https://walletfeed.app/guides/export-apple-card-transactions/): From Wallet, card.apple.com or WalletFeed, as a CSV file or a statement.
- [Budgeting apps for Apple Card](https://walletfeed.app/guides/apple-card-budget-apps/): The apps that connect to Apple Card, Apple Cash and Savings.
- [Apple Card to Google Sheets](https://walletfeed.app/guides/apple-card-to-google-sheets/): Send each purchase to a spreadsheet in your Google Drive.
- [Apple Card to Lunch Money](https://walletfeed.app/guides/apple-card-to-lunch-money/): Send transactions to your Lunch Money budget.
- [Apple Card to PocketSmith](https://walletfeed.app/guides/apple-card-to-pocketsmith/): Send transactions to a PocketSmith account.
- [Apple Card to YNAB](https://walletfeed.app/guides/apple-card-to-ynab/): Send transactions to an account in your YNAB plan.
- [Apple Card to QuickBooks Online](https://walletfeed.app/guides/apple-card-to-quickbooks/): Send posted transactions to a credit card account in QuickBooks Online.
- [Apple Card to Notion](https://walletfeed.app/guides/apple-card-to-notion/): Add each purchase to a Notion database.
- [Apple Card to a CSV file](https://walletfeed.app/guides/apple-card-to-csv/): Keep a CSV file that WalletFeed updates.
- [Apple Card for your taxes](https://walletfeed.app/guides/apple-card-taxes/): A year’s interest, fees, purchases and refunds, and one file of every transaction.
- [All guides](https://walletfeed.app/guides/): Budgeting apps, accounting, spreadsheets, files, automations and AWS.
