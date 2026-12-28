+++
title = "Connect Apple Card, Apple Cash and Savings to Grok Bot"
nav_title = "Grok Bot"
seo_title = "Apple Card to Grok Bot: send transactions to your bot"
description = "Connect Apple Card, Apple Cash and Savings to Grok Bot. WalletFeed sends your transactions from your iPhone to your Grok Bot webhook, after you agree."
group = "AI chatbots"
order = 60
related = ["guides/apple-card-to-grok", "guides/apple-card-to-webhook", "docs/background-sync", "docs/webhooks"]
updated = 2026-12-28
+++

To connect Apple Card, Apple Cash and Savings to Grok Bot, install the WalletFeed Grok Bot template. Then add the **Grok Bot** destination in WalletFeed. WalletFeed sends your transactions directly from your iPhone to the webhook of your own Grok Bot. No WalletFeed server receives them.

Grok Bot is a third-party cloud AI service. WalletFeed sends your data to Grok Bot only after you agree.

## Before you start

You must have these items:

- An iPhone with iOS 26 or a newer version. WalletFeed is available only in the US.
- WalletFeed 1.8 or a newer version on your iPhone, with [access to your Wallet accounts](/docs/wallet-accounts/).
- [WalletFeed Pro](/docs/walletfeed-pro/), a subscription with a 1-week free trial, or a one-time Lifetime purchase.
- Grok Bot, and the WalletFeed Grok Bot template: [WalletFeed Grok Bot template](https://grok.bot/TODO-WALLETFEED-TEMPLATE-URL).

> **Note:** The address of the WalletFeed Grok Bot template is not available yet. This page gets the address before WalletFeed 1.8 is on the App Store.

## Tasks for Grok Bot

With your transactions in Grok Bot, you can ask Grok Bot to do these tasks:

- Give you insights about your spending.
- Answer your queries about the transactions in its ledger on your Grok Bot computer.
- Help you with your budgets.
- Send you a digest of your spending each day or each week.

Grok Bot does not give you an alert at the moment of a purchase. While WalletFeed is open, WalletFeed sends changes in seconds. When WalletFeed is not open, iOS starts WalletFeed approximately 1 hour or less after a change in Wallet, if [Background Sync](/docs/background-sync/) is on. Then WalletFeed sends the change to Grok Bot.

## Storage of your transactions

- Your iPhone sends your transactions directly to the webhook URL of your Grok Bot. The transactions do not go through a WalletFeed server.
- Grok Bot keeps the transactions locally on your own Grok Bot computer. No WalletFeed server keeps them.
- Grok Bot is a third-party cloud AI service. After Grok Bot receives your transactions, the terms and the privacy policy of Grok Bot apply.

## Your URL and key stay on your iPhone

- WalletFeed keeps the webhook URL and the webhook key in the Keychain on your iPhone. iOS encrypts the Keychain.
- The webhook URL and the webhook key do not go to iCloud Keychain or to your other devices.
- WalletFeed has no account, and no WalletFeed server keeps the webhook URL or the webhook key. No person at WalletFeed can see or get them.
- Your iPhone sends the webhook URL and the webhook key only to your Grok Bot, in each request to your Grok Bot.
- When you delete the destination, WalletFeed deletes the webhook URL and the webhook key from your iPhone.

## Step 1: Install the WalletFeed Grok Bot template

1. Open the [WalletFeed Grok Bot template](https://grok.bot/TODO-WALLETFEED-TEMPLATE-URL).
2. Install the template in Grok Bot.

   Result: Your Grok Bot makes a personal webhook routine. Then it gives you a WalletFeed address that starts with `walletfeed://destinations/add?kind=webhook&preset=grok-bot&url=`. The webhook URL of your routine comes after `url=`.

3. Copy the webhook key that your Grok Bot gives you.

## Step 2: Open the WalletFeed address in WalletFeed

1. On your iPhone, open the WalletFeed address from your Grok Bot.
2. If WalletFeed shows **WalletFeed Pro**, get [WalletFeed Pro](/docs/walletfeed-pro/).

   Result: WalletFeed opens the **Grok Bot** form. The **URL** field has the webhook URL of your routine.

You can also open the **Grok Bot** form without this address:

1. On your iPhone, open WalletFeed.
2. Tap **Destinations** at the bottom of the screen.
3. Tap **+** at the top of the screen.
4. In **Automations**, tap **Grok Bot**.
5. In the **URL** field, paste the webhook URL of your routine.

The URL must start with `https://`. If it does not, you cannot tap **Send Test** or **Add**.

## Step 3: Paste the webhook key

1. In **Webhook Key (Optional)**, paste the webhook key.

You can paste the key in one of these forms:

- The key only.
- `Bearer` and the key.
- The full `Authorization: Bearer` header line.

WalletFeed changes each form into the `Authorization: Bearer` header for your Grok Bot.

## Step 4: Send a test, then agree

1. Tap **Send Test**.

   Result: WalletFeed sends one test request of the type `transactions.batch` to your Grok Bot. In the test request, `livemode` is `false`. If your Grok Bot accepts the request, WalletFeed shows a green checkmark.

2. Tap **Add**.
3. In the message **Send Transactions to Grok Bot?**, read the data that Grok Bot will receive. Then tap **Send**.

   The message names Grok Bot as a third-party cloud AI service. It also says that data goes directly from your iPhone to the Grok Bot webhook URL in the **URL** field. If you tap **Cancel**, WalletFeed sends no data to Grok Bot.

   Result: **Destinations** shows the **Grok Bot** destination.

## Data that Grok Bot receives

When you add a **Grok Bot** destination, the switches **New**, **Changed** and **Removed** are on. The switch **History** is off. Thus, Grok Bot does not get your earlier transactions, unless you set **History** to on.

For each time that WalletFeed sends data, WalletFeed puts the new, changed and removed transactions into one request of the type `transactions.batch`. If one delivery has more than 100 transactions, WalletFeed sends more than one request. Each request has 100 transactions or less. Thus, the number of routine runs in Grok Bot stays small.

Each transaction in the request has the same data as a [webhook](/docs/webhooks/) request, and a `change` value. The `change` value is `created` or `updated`. The `deleted` list has the ID of each removed transaction.

If **History** is on, WalletFeed sends transactions from the start date. The start date is 30 days before today, or a date after that day. WalletFeed sends these transactions as history pages.

## If there is a problem

To make sure that WalletFeed can send data to your Grok Bot, tap **Send Test** in the destination. If your Grok Bot accepts the test request, WalletFeed shows a green checkmark.

### If you cannot tap Send Test or Add

The URL does not start with `https://`, or the URL has no server name.

1. Copy the webhook URL from your Grok Bot again.
2. Paste the URL in the **URL** field.

### If Send Test shows an error

Your Grok Bot did not accept the request. For example, the webhook key is not correct, or the URL is not the URL of your routine.

1. Copy the webhook URL and the webhook key from your Grok Bot again.
2. In the destination, paste them again.
3. Tap **Send Test**.

### If Grok Bot does not receive new transactions

Something stops the transactions. For example, the destination is off, or **Background Sync** is off.

1. Open WalletFeed. While WalletFeed is open, it sends changes in seconds.
2. If **Destinations** shows **Sync Requires Pro**, tap **Upgrade**.
3. If the destination shows **Off**, set **Enabled** to on in the destination.
4. In WalletFeed, tap **Settings** (the gear button) at the top of **Destinations**.
5. Make sure that **Background Sync** is on.
6. Tap **Sync Now**.
