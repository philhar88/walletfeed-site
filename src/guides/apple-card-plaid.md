+++
title = "Does Plaid support Apple Card? The apps that connect, and what to do for the rest"
nav_title = "Apps that use Plaid"
seo_title = "Apple Card and Plaid: which apps connect, and what to do"
description = "For most apps, there is no Plaid connection to Apple Card. See the iPhone apps that do connect, and how to get your transactions into every other app."
group = "Budgeting apps"
order = 70
related = ["guides/apple-card-budget-apps", "guides/export-apple-card-transactions", "guides/apple-card-to-tiller", "guides/apple-card-to-google-sheets", "guides/apple-card-api", "guides/apple-card-to-chatgpt", "guides/apple-card-rocket-money", "guides/apple-card-monarch", "guides/apple-card-copilot", "docs/walletfeed-pro"]
updated = 2026-12-05
+++

For most apps, there is no Plaid connection to Apple Card. Plaid can't connect to Apple Card with your login, the way it connects to a bank. So no website, desktop app or Android app can connect your Apple Card to Plaid. A few iPhone apps, such as Rocket Money, YNAB and Monarch, read Apple Card on the iPhone itself.

For every other app, WalletFeed can send the transactions. WalletFeed is an iPhone app that reads your Apple Card, Apple Cash and Savings transactions. It sends each new or changed transaction to your budgeting app, spreadsheet or server automatically, so it works as if there were a connection. WalletFeed doesn't use Plaid.

## Apps that connect to Apple Card on iPhone

You can't add Apple Card to Plaid by itself. You connect it inside an iPhone app that built the connection, on iOS 17.4 or newer.

As of November 26, 2026, the help pages of these apps give an Apple Card connection. Each help page has the setup steps.

| App | Accounts on its help page |
| --- | --- |
| [Rocket Money](https://help.rocketmoney.com/en/articles/11504643-important-changes-to-apple-card-integration) | Apple Card, through Plaid |
| [YNAB](https://support.ynab.com/en_us/apple-connections-rkShEfrUh) | Apple Card, Apple Cash and Savings |
| [Monarch](https://help.monarch.com/hc/en-us/articles/24178098173076-Syncing-Your-Apple-Card-Cash-and-Savings) | Apple Card, Apple Cash and Savings |
| [Copilot](https://help.copilot.money/en/articles/9038131-apple-card-apple-cash-and-savings) | Apple Card, Apple Cash and Savings |
| [PocketGuard](https://pocketguard.com/help/how-to-link-your-apple-card-apple-cash-and-or-savings-with-pocketguard/) | Apple Card, Apple Cash and Savings |
| [Quicken Simplifi](https://support.simplifi.quicken.com/en/articles/9859332-how-to-add-your-apple-wallet-accounts) | Apple Card |
| [Origin](https://support.useorigin.com/hc/en-us/articles/35772490810637-Apple-card-account-disconnected-or-missing-transactions-Here-s-how-to-fix-it) | Apple Card and Apple Cash |

Only the Rocket Money page names Plaid. WalletFeed also has guides for [Rocket Money](/guides/apple-card-rocket-money/), [Monarch](/guides/apple-card-monarch/), [Copilot](/guides/apple-card-copilot/) and [YNAB](/guides/apple-card-to-ynab/).

## Apps that don't connect to Apple Card

As of November 26, 2026, [Tiller](https://help.tiller.com/en/articles/432693-tiller-supported-financial-institutions-and-accounts) and [EveryDollar](https://everydollar.help.ramseysolutions.com/hc/en-us/articles/360038329931-Bank-Status-Page) say on their help pages that they don't support a connection to Apple Card. ChatGPT connects financial accounts through Plaid, and the [OpenAI help page for Finances](https://help.openai.com/en/articles/20001222-finances-in-chatgpt) doesn't list Apple Card.

For more apps, see [Budgeting apps that support Apple Card and Apple Cash](/guides/apple-card-budget-apps/).

## Get your transactions into an app that doesn't connect

- **You need the transactions once.** Use a file. Wallet exports each statement as a CSV, OFX, QFX or QBO file. **Export CSV** in WalletFeed makes a CSV file of a period that you select. Both are free. For the steps, see [Download your Apple Card transactions](/guides/export-apple-card-transactions/).
- **You want your tool kept up to date.** Use WalletFeed Pro. Follow the guide for [Tiller](/guides/apple-card-to-tiller/), [Google Sheets](/guides/apple-card-to-google-sheets/), [Lunch Money](/guides/apple-card-to-lunch-money/), [QuickBooks Online](/guides/apple-card-to-quickbooks/), [Notion](/guides/apple-card-to-notion/), [ChatGPT](/guides/apple-card-to-chatgpt/) or a [webhook](/guides/apple-card-to-webhook/), or find your tool in [all guides](/guides/).

If WalletFeed has no destination for your app, check which files the app imports. WalletFeed can keep a [CSV](/guides/apple-card-to-csv/), [OFX](/guides/apple-card-to-ofx/) or [QIF](/guides/apple-card-to-qif/) file updated.

WalletFeed runs only in the US, on an iPhone with iOS 26 or newer. A [WalletFeed Pro](/docs/walletfeed-pro/) subscription has a 1-week free trial, then costs $0.99 a month or $4.99 a year. A one-time Lifetime purchase costs $19.99 and has no trial.

## WalletFeed compared with a Plaid connection

| | A bank connection through Plaid | WalletFeed |
| --- | --- | --- |
| New transactions while the app is closed | Yes | Yes, about 1 hour or less after a change, with [Background Sync](/docs/background-sync/) on |
| A pending charge updates when it posts | Yes | Yes, usually with the same transaction ID |
| Account balances | Yes | Only on a [webhook](/docs/webhooks/#balance-updated), with **Balances** on |
| Where your transactions go | To Plaid, then to the app | From your iPhone directly to your destination |

WalletFeed has no account, and no WalletFeed server keeps your transactions or keys. For your own code, [Send Apple Card transactions to your app or server](/guides/apple-card-api/) gives the JSON fields and the server destinations.

## Plaid reads Apple Card only through an iPhone app

Apple Card transactions are available to apps only through FinanceKit, Apple's software that lets an iPhone app read Wallet on that iPhone. Plaid added FinanceKit to its software kit for iPhone apps in version 6.0.0, on November 14, 2024 ([Plaid's changelog](https://plaid.com/docs/changelog/)). An app gets the connection only if its developer builds it into the iPhone app.

Apple's [FinanceKit page](https://developer.apple.com/financekit/) lists these limits:

- US only, on an iPhone with iOS 17.4 or newer.
- Apple Card, but not for a participant in Apple Card Family.
- Apple Cash, but not for a child in Apple Cash Family.
- Savings.

## Common questions

### Can I connect Apple Card to Plaid on the web or on Android?

No. After an iPhone app connects, some services show the transactions on other devices. YNAB shows them in its web and Android apps, and Quicken Simplifi shows the accounts in its web app.

### Does Plaid support Apple Cash or Savings?

Plaid's developer documents list only Apple Card as an institution. The [table of apps](#apps-that-connect-to-apple-card-on-iphone) shows which apps connect to Apple Cash and Savings.

### My app can't find Apple Card. What can I do?

Update your iPhone to iOS 17.4 or newer, update the app, and search for Apple Card again in the iPhone app. A participant in Apple Card Family can't connect. If the app still can't find Apple Card, see the app's help pages.
