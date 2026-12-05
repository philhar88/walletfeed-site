# Send Apple Card transactions to Lunch Money

WalletFeed sends your Apple Card, Apple Cash and Savings transactions from your iPhone to Lunch Money. Each Wallet account goes to a different Lunch Money account, and WalletFeed writes the balance of each account from Wallet. You make an access token in Lunch Money, then you paste the token in WalletFeed.

## Before you start

You must have these items:

- An iPhone with iOS 26 or a newer version. WalletFeed is available only in the US.
- WalletFeed on your iPhone, with access to your Apple Card, Apple Cash or Savings account.
- [WalletFeed Pro](/docs/walletfeed-pro/) (a subscription with a 1-week free trial, or a one-time Lifetime purchase). You must have WalletFeed Pro to send transactions to Lunch Money.
- A Lunch Money account and its password. Lunch Money has a 30-day free trial, and you can start the trial without a payment card. You can make an access token during the trial.

> **Note:** During the free trial, each Lunch Money page shows "Enter your billing information to avoid interruption in service!" This information is not necessary for an access token.

## Your access token stays on your iPhone

- WalletFeed keeps the access token in the Keychain on your iPhone. iOS encrypts the Keychain.
- The access token does not go to iCloud Keychain or to your other devices.
- WalletFeed has no account, and no WalletFeed server keeps the access token. No person at WalletFeed can see or get the access token.
- Your iPhone sends the access token only to Lunch Money, in each request to Lunch Money.
- When you delete the destination, WalletFeed deletes the access token from your iPhone. You can also delete the token in Lunch Money.

## Step 1: Open the Lunch Money form in WalletFeed

1. On your iPhone, open WalletFeed.
2. Tap **Destinations**.
3. Tap **+** at the top of the screen.

   ![The Destinations screen with no destinations, and the + icon at the top.](https://walletfeed.app/guides/apple-card-to-lunch-money/walletfeed-destinations-empty-pro.webp)

4. Below **Budgeting**, tap **Lunch Money**.

   ![The Add Destination screen with Lunch Money in the Budgeting list.](https://walletfeed.app/guides/apple-card-to-lunch-money/walletfeed-add-destination.webp)

5. If WalletFeed shows **WalletFeed Pro**, get [WalletFeed Pro](/docs/walletfeed-pro/).

   Result: After you get WalletFeed Pro, WalletFeed shows the Lunch Money form.

## Step 2: Make an access token in Lunch Money

A Lunch Money access token gives access to all of the data in one budget. The token is for the budget that is open when you make the token. With the token, WalletFeed gets the list of your Lunch Money accounts and can make an account for each Wallet account. WalletFeed also adds, changes and deletes the transactions that it sends, and it writes the balance of each account.

You can delete the token in Lunch Money (refer to [Delete the token in Lunch Money](#delete-the-token-in-lunch-money)). After you delete the token, WalletFeed cannot connect to Lunch Money with it.

To make the token on your iPhone, do these steps:

1. In the Lunch Money form, tap **Open Developers**.

   ![The Lunch Money form in WalletFeed, with the Access Token field and the Open Developers link.](https://walletfeed.app/guides/apple-card-to-lunch-money/walletfeed-setup-lunch-money.webp)

   Result: Your web browser opens Lunch Money.

2. If Lunch Money shows "Welcome back!", get access to your Lunch Money account with your e-mail address and your password.

   ![The Lunch Money login page, with the LOGIN button highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-login.webp)

   Result: Lunch Money shows **Home**. Lunch Money does not go back to the **Developers** page.

3. If Lunch Money does not show the **Developers** page, tap **☰** › **DEVELOPERS**.

   The menu icon (**☰**) is at the top right of the page. In the menu, **DEVELOPERS** is below **SETTINGS**.

   ![On an iPhone, the Lunch Money menu, with DEVELOPERS highlighted below SETTINGS.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-iphone-menu-developers.webp)

   Result: Lunch Money shows the **Developers** page.

4. Tap the green circle at the top of the page.

   The circle shows the first letter of the name of your budget. It is to the left of **☰**.

   ![On an iPhone, the top of the Lunch Money Developers page, with the green budget circle highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-iphone-green-circle.webp)

   Result: Lunch Money shows **Switch Accounts**. The open budget has "(Current)" after its name.

5. If you have more than one budget, tap the budget for your transactions.

   Above the list of budgets, Lunch Money shows **Create new budget account**. Do not tap it.

   ![On an iPhone, the Switch Accounts dialog in Lunch Money, with the open budget highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-iphone-switch-accounts.webp)

6. If you have only one budget, tap **CLOSE**.
7. Scroll to **NEW ACCESS TOKEN**.

   Lunch Money shows **NEW ACCESS TOKEN** below the form "Submit your contribution to Lunch Money". Do not use that form. That form sends a project to Lunch Money and does not make a token.

8. In **Label for access token (optional)**, type `WalletFeed`.

   The label helps you find the WalletFeed token in **ACTIVE ACCESS TOKENS**. It is not necessary to select an item in **What will you use this API key for? (optional)**.

   ![The new access token form in Lunch Money, with the label WalletFeed highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-token-label.webp)

9. Tap **REQUEST NEW ACCESS TOKEN**.

   ![On an iPhone, the new access token form below the SUBMIT button, with REQUEST NEW ACCESS TOKEN highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-iphone-request-token.webp)

   Result: Lunch Money shows the token in a box. Above the box, Lunch Money shows "This is your access token. Please save it now as this is the only time it will be shown to you!"

   > **Caution:** Do not tap **GOT IT!** before you tap **Copy**. After you tap **GOT IT!**, Lunch Money cannot show the token again.

10. In the box with the token, tap **Copy**.

    Lunch Money shows **Copy** in small text at the right end of the box.

    ![On an iPhone, the new access token in Lunch Money, with Copy highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-iphone-token-shown-copy.webp)

    Result: **Copy** changes to **Copied!**.

11. Tap **GOT IT!**.

    ![The Lunch Money token box after you copy the token, with the GOT IT! button highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-token-copied-got-it.webp)

    Result: Lunch Money closes the box. **ACTIVE ACCESS TOKENS** shows the WalletFeed token.

## Step 3: Paste the token in WalletFeed

1. Open WalletFeed again.
2. If WalletFeed does not show the Lunch Money form, do [Step 1](#step-1-open-the-lunch-money-form-in-walletfeed) again.
3. Touch and hold **Access Token**.
4. Tap **Paste**.

   Result: WalletFeed connects to Lunch Money with the token. Then WalletFeed shows a row for each Wallet account.

5. For each Wallet account, select the Lunch Money account that receives its transactions.

   WalletFeed shows one row for each Wallet account that it can read, for example **Apple Card**, **Apple Cash** and **Savings**. Each Wallet account goes to a different Lunch Money account. Thus, the balance of each Lunch Money account agrees with one card or account.

   At first, each row sends. For each Wallet account, WalletFeed selects the Lunch Money account with the same name, or the item for a new account. If you do not want the data of a Wallet account in Lunch Money, select **Don't Send** for its row.

   Each row shows **Don't Send**, an item for a new account, and your Lunch Money accounts that no other row uses. With **Don't Send**, WalletFeed sends no data from that Wallet account. The item for a new account is **New Apple Card Account**, **New Apple Cash Account** or **New Apple Savings Account**.

   For Apple Card, the new account is a credit account. For Apple Cash and Savings, the new account is a cash account. WalletFeed does not show the new account item if an account in the list has that name.

   The list does not show closed accounts or accounts that cannot have transactions. WalletFeed replaces the balance of each Lunch Money account that you select with the balance from Wallet.

6. Tap **Add**.

   Result: WalletFeed makes the new accounts. Then WalletFeed shows **Send Transactions to Lunch Money?** The message tells you the data that Lunch Money receives, the Wallet accounts and the start date. The message also says "It also receives each account's balance." If you tap **Cancel**, WalletFeed removes the new destination and does not send transactions.

   After **Cancel**, the Lunch Money form stays open. If WalletFeed made an account, the row shows that account. When you tap **Add** again, WalletFeed does not make a second account.

7. Tap **Send**.

   Result: WalletFeed starts to send your transactions to Lunch Money. In **Destinations**, the name of the new destination starts with "Lunch Money".

   ![The Destinations screen with Lunch Money and three other destinations.](https://walletfeed.app/guides/apple-card-to-lunch-money/walletfeed-destinations.webp)

## Data that Lunch Money receives

Lunch Money shows the transactions from WalletFeed on the **TRANSACTIONS** page, below **FINANCES**.

![The Lunch Money Transactions page with six sample transactions from WalletFeed in the Apple Card account.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-walletfeed-result.webp)

WalletFeed adds each transaction to the Lunch Money account that you selected for its Wallet account. Lunch Money does not receive data from a Wallet account that has **Don't Send**.

| From Wallet | In Lunch Money |
| --- | --- |
| The date of the transaction, in the time zone of your iPhone | **DATE** |
| The merchant name, or the description if there is no merchant name | **PAYEE** |
| The card statement text | Original payee name |
| The amount | **AMOUNT** |
| The currency | Currency |
| The ID of the transaction in Wallet | External ID |
| Wallet status, transaction type, merchant category code, WalletFeed category, description, account name, posted date, and for a purchase abroad the value, currency and exchange rate | Custom metadata |
| The WalletFeed category, if you have a category with the same name | **Category**, only for a new transaction |

Lunch Money shows a purchase with a minus sign, for example -$7.75. It shows a refund in green, for example $49.00. A payment to your card also goes to Lunch Money as money in.

WalletFeed uses the external ID to find the transaction again when the transaction changes. Apps that use the Lunch Money API can read the custom metadata.

If you have a category with the same name as the WalletFeed category, WalletFeed sets it on a new transaction. For example, Dining or Restaurants. Lunch Money also uses your rules on each new transaction. Thus, a rule can set a different category. Lunch Money shows each new transaction as unreviewed.

A payment to your card, or a transfer between your accounts, is not a purchase and is not income. If you have the **Payment, Transfer** category, WalletFeed sets it on each new payment and transfer. Each new Lunch Money budget has this category. Lunch Money does not include the transactions in this category in your income or your spending. WalletFeed also uses a category with the name **Credit Card Payment**, **Transfers** or **Transfer**.

After WalletFeed adds a transaction, WalletFeed does not change the payee, category, notes, tags or review status. When the date, amount, currency or custom metadata changes in Wallet, WalletFeed makes the same change in Lunch Money.

If you change the date, the amount or the currency of a transaction in Lunch Money, WalletFeed replaces your change with the data from Wallet. This occurs each time that WalletFeed sends the transaction again. For example, WalletFeed sends a transaction again when the charge posts, or when you use **Send History**.

### Balances

WalletFeed also writes the balance of each Lunch Money account. Lunch Money shows the balance on the **Accounts** page and uses it for your net worth.

| From Wallet | In Lunch Money |
| --- | --- |
| For Apple Card, the balance that Wallet shows, with pending charges | The balance of the credit account. Lunch Money counts it as money that you owe. |
| For Apple Cash and Savings, the balance of the account | The balance of the cash account |
| The time when Wallet calculated the balance | The date of the balance |
| The currency of the Wallet account | The currency of the balance |

A new account starts with a balance of $0.00. WalletFeed writes the balance when it sends data for the first time. Then WalletFeed writes the balance each time that the balance changes in Wallet.

When WalletFeed adds, changes or deletes a transaction, the balance of the account does not change. Thus, the balance always comes from Wallet.

If you type a balance in Lunch Money, your balance stays until the balance changes in Wallet. Then WalletFeed replaces it.

A destination that you added before WalletFeed 1.5 has one Lunch Money account for all of its Wallet accounts. WalletFeed does not write the balance of that account. To get the balances, refer to [If the balance in Lunch Money is not correct](#if-the-balance-in-lunch-money-is-not-correct).

Your transactions go from your iPhone directly to Lunch Money. WalletFeed has no account, and no WalletFeed server keeps your transactions or keys. After Lunch Money receives your transactions, the terms of Lunch Money are applicable to them.

## New and changed transactions

While WalletFeed is open, Lunch Money receives changes in seconds. When WalletFeed is not open, iOS starts WalletFeed approximately 1 hour or less after a change in Wallet. If [Background Sync](/docs/background-sync/) is on in **Settings** › **Sync**, WalletFeed then sends the change.

The balances obey the same times. When the balance of a Wallet account changes, for example after a purchase, WalletFeed writes the new balance in Lunch Money.

Wallet shows a new charge as pending until the charge posts. Lunch Money does not show a pending status for transactions from WalletFeed. Thus, Lunch Money shows a pending charge as a usual transaction. WalletFeed sends the Wallet status in the custom metadata.

When the charge posts, WalletFeed uses the same transaction in Lunch Money. If the amount or the date changes, WalletFeed changes the transaction in Lunch Money. To send charges only after they post, you can set **Filter** to on and **Include Pending** to off (refer to [Send only some transactions](#send-only-some-transactions)).

Lunch Money receives a refund as a different transaction. If Wallet shows a charge as declined or expired, WalletFeed deletes the charge from Lunch Money. WalletFeed also deletes a transaction that Wallet removes. When WalletFeed deletes a transaction, the balance of the account does not change. But WalletFeed does not delete a transaction that you divided or put in a group in Lunch Money.

## Send previous transactions

A new destination also receives previous transactions from the start date in **Settings** › **Sync** › **Initial History**. **Initial History** is **All** until you change it. If you change **Initial History** before you add Lunch Money, the new destination receives transactions from the new start date.

To send previous transactions after you add Lunch Money, do these steps:

1. In **Destinations**, tap the Lunch Money destination.

   ![The Lunch Money destination in WalletFeed with Replace Token, Filter, Send History, Send Test and Delete.](https://walletfeed.app/guides/apple-card-to-lunch-money/walletfeed-destination-detail.webp)

2. Tap **Send History**.
3. Tap **30 Days**, **90 Days**, **1 Year** or **All**.

   Result: WalletFeed shows **Sending History** and the number of transactions that it sent.

4. To stop WalletFeed before it sends all of the transactions, tap **Send History** › **Stop Sending**.

WalletFeed sends previous transactions to Lunch Money in groups of 50. It waits 45 seconds between groups. Lunch Money does not receive the same transaction two times. If you changed the date, the amount or the currency of a transaction in Lunch Money, **Send History** replaces your change with the data from Wallet.

For more information, refer to [Send previous transactions](/docs/send-history/).

## Change or remove the destination

You change the Lunch Money destination on its screen in **Destinations**. The screen shows each Wallet account of the destination with its Lunch Money account. For more information about this screen, refer to [Destinations](/docs/destinations/).

### Send only some transactions

1. In **Destinations**, tap the Lunch Money destination.
2. Set **Filter** to on.
3. Set the filter controls (refer to the table).

| Control | Result |
| --- | --- |
| **Include** | WalletFeed sends all transactions, only purchases or only credits. |
| **Minimum** | WalletFeed sends only transactions of this amount or more. |
| **Include Pending** | If **Include Pending** is off, WalletFeed sends charges only after they post. |
| **Categories** | WalletFeed sends only transactions in the categories that you select. |
| **Exclude** | WalletFeed does not send transactions from the merchants that you type. You must type a comma between two merchants. |

The Lunch Money destination receives only the Wallet accounts that its screen shows, also when **Filter** is off. Thus, **Filter** does not show **Accounts**. A destination that you added before WalletFeed 1.5 shows **Accounts**, and you select the Wallet accounts there. The filter does not change the balances.

If Apple Intelligence is active, you can also type a rule in words:

1. In the field that shows "Travel over $50, not Uber", type the rule.
2. Tap the Apple Intelligence icon at the end of the field.

WalletFeed uses the filter only for the transactions that it sends after you set the filter. For more information, refer to [Filter the transactions for a destination](/docs/choose-what-to-send/).

### Stop the destination for a time

1. In **Destinations**, tap the Lunch Money destination.
2. Set **Enabled** to off.

   Until you set **Enabled** to on again, WalletFeed does not send transactions to Lunch Money.

### Replace the token

If you deleted the token in Lunch Money, or if Lunch Money does not accept the token, do these steps:

1. Make a new access token for the same budget (refer to [Step 2](#step-2-make-an-access-token-in-lunch-money)).

   If the new token is for a different budget, WalletFeed cannot get access to the account.

2. Open WalletFeed again.
3. In **Destinations**, tap the Lunch Money destination.
4. Tap **Replace Token**.
5. Touch and hold **Access Token**.
6. Tap **Paste**.
7. Tap **Replace**.

   Result: Before WalletFeed puts the new token in the Keychain, WalletFeed connects to Lunch Money with the token. Then **Replace Token** shows a green checkmark.

### Remove Lunch Money from WalletFeed

1. In **Destinations**, tap the Lunch Money destination.
2. Tap **Delete**.
3. Tap **Delete** again.

   Result: WalletFeed removes the destination and deletes the token from your iPhone. The transactions that WalletFeed sent stay in Lunch Money. Until you delete the token in Lunch Money, Lunch Money accepts the token.

### Delete the token in Lunch Money

1. On your iPhone, open [the Lunch Money Developers page](https://my.lunchmoney.app/developers).
2. If Lunch Money shows "Welcome back!", get access to your Lunch Money account with your e-mail address and your password.
3. If Lunch Money does not show the **Developers** page, tap **☰** › **DEVELOPERS**.
4. In **ACTIVE ACCESS TOKENS**, find the row for WalletFeed.

   Each row shows the label of the token and "Last activity". After WalletFeed uses the token, "Last activity" shows a date and a time.

   ![The list of active access tokens in Lunch Money, with the REVOKE button for WalletFeed highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-active-token-revoke.webp)

5. In the row for WalletFeed, tap **REVOKE**.

   Result: Lunch Money does not show a message before it deletes the token. Then Lunch Money shows "Successfully revoked token".

   ![On an iPhone, Lunch Money shows the message Successfully revoked token.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-iphone-token-revoked.webp)

After you delete the token, the Lunch Money destination in WalletFeed shows "Authentication failed" when WalletFeed tries to send transactions. To send transactions again, you must make a new token and [replace the token](#replace-the-token) in WalletFeed.

## If there is a problem

To make sure that WalletFeed can send transactions to Lunch Money, do these steps:

1. In **Destinations**, tap the Lunch Money destination.
2. Tap **Send Test**.

   Result: If Lunch Money receives the test transaction, WalletFeed shows a green checkmark.

> **Note:** **Send Test** adds a test transaction of $4.20 to the first Lunch Money account of the destination. The payee of the test transaction is WalletFeed. If you tap **Send Test** again, WalletFeed does not add a second test transaction. **Send Test** does not send a balance. You can delete the test transaction in Lunch Money. When you delete a transaction in Lunch Money, Lunch Money changes the balance of the account by the amount of the transaction. WalletFeed writes the balance from Wallet again when the balance changes in Wallet.

### If WalletFeed shows "Token rejected (HTTP 401)"

Lunch Money does not accept the token, for example because you copied only a part of the token. WalletFeed then shows "Token rejected (HTTP 401). Request a new one in Lunch Money."

1. Make a new access token in Lunch Money (refer to [Step 2](#step-2-make-an-access-token-in-lunch-money)).
2. Open WalletFeed again.
3. Touch and hold **Access Token**.
4. Tap **Paste**.

### If the destination shows "Authentication failed"

Lunch Money does not accept the token of the destination, for example because a person deleted the token in Lunch Money. While WalletFeed sends previous transactions, the destination also shows "Authentication failed. Replace the token."

1. Make a new access token in Lunch Money (refer to [Step 2](#step-2-make-an-access-token-in-lunch-money)).
2. Replace the token in WalletFeed (refer to [Replace the token](#replace-the-token)).

### If you did not copy the token

Lunch Money shows a token only one time.

1. In Lunch Money, open the **Developers** page again (refer to [Step 2](#step-2-make-an-access-token-in-lunch-money)).
2. In the row for the token that you did not copy, tap **REVOKE**.
3. Make a new access token (refer to [Step 2](#step-2-make-an-access-token-in-lunch-money)).

### If WalletFeed shows "The account is gone from Lunch Money"

Lunch Money does not have the account for this destination. For example, a person removed the account in Lunch Money, or the token is for a different budget. The destination and **Replace Token** then show "The account is gone from Lunch Money. Add this destination again."

If the destination has more than one Lunch Money account, the message starts with the name of the account. For example, "Apple Cash is gone from Lunch Money. Add this destination again."

1. Remove the destination (refer to [Remove Lunch Money from WalletFeed](#remove-lunch-money-from-walletfeed)).
2. Add Lunch Money again (refer to [Step 1](#step-1-open-the-lunch-money-form-in-walletfeed)).

### If the transactions go to an incorrect budget

The token is for the budget that was open when you made the token.

1. Remove the destination (refer to [Remove Lunch Money from WalletFeed](#remove-lunch-money-from-walletfeed)).
2. Do [Step 1](#step-1-open-the-lunch-money-form-in-walletfeed), Step 2 and Step 3 again.

   In Step 2, tap the correct budget in **Switch Accounts** before you make the token.

The transactions in the incorrect budget stay there. You can delete them in Lunch Money.

### If Lunch Money does not receive new transactions

WalletFeed cannot send transactions to Lunch Money. For example, the destination is off, or **Background Sync** is off.

1. Open WalletFeed. While WalletFeed is open, it sends changes in seconds.
2. If **Destinations** shows **Sync Requires Pro**, tap **Upgrade**.
3. If the Lunch Money destination shows **Off**, set **Enabled** to on in the destination.
4. If **Filter** is on, make sure that the filter includes the new transactions.
5. Tap the gear icon at the top of **Destinations**.
6. Make sure that **Background Sync** is on.
7. Tap **Sync Now**.

After your iPhone starts again, WalletFeed cannot send transactions to destinations until you type your passcode one time.

### If the balance in Lunch Money is not correct

WalletFeed writes the balance that Wallet shows. For Apple Card, this balance includes pending charges. WalletFeed writes the balance again when the balance changes in Wallet.

If you changed the balance in Lunch Money, your balance stays until the balance changes in Wallet. After your subsequent purchase or payment, WalletFeed writes the balance from Wallet. WalletFeed also writes the balance of each account again after you use **Send History** (refer to [Send previous transactions](#send-previous-transactions)).

If you added the destination before WalletFeed 1.5, WalletFeed does not write the balance. That destination sends all of its Wallet accounts to one Lunch Money account. To get an account and a balance for each Wallet account, do these steps:

1. Remove the destination (refer to [Remove Lunch Money from WalletFeed](#remove-lunch-money-from-walletfeed)).
2. Add Lunch Money again (refer to [Step 1](#step-1-open-the-lunch-money-form-in-walletfeed)).
3. In the row for **Apple Card**, select the Lunch Money account that received your transactions.

   Result: Lunch Money does not receive the Apple Card transactions in that account two times.

The transactions from your other Wallet accounts stay in the first account. If you send those Wallet accounts to new Lunch Money accounts, Lunch Money receives their transactions again. You can delete their transactions from the first account in Lunch Money.

If you keep the destination, you can type the balance in Lunch Money:

1. On a computer, open [Lunch Money](https://my.lunchmoney.app) in a web browser.
2. Click **SETUP** at the top of the page.

   Result: Lunch Money shows **Accounts**.

3. Click the account that receives your transactions, for example **Apple Card**.

   ![The Lunch Money Accounts page, with the Apple Card credit account highlighted.](https://walletfeed.app/guides/apple-card-to-lunch-money/lunch-money-accounts-apple-card.webp)

   Result: Lunch Money shows **Edit Account**.

4. In **CURRENT BALANCE**, type the correct balance.
5. Click **SAVE CHANGES**.

### If the destination shows "Too many requests"

Lunch Money accepts a maximum of 100 requests each minute.

1. Wait until WalletFeed tries again.

   Result: WalletFeed tries again at the time that it shows, or when it starts to send changes again.

[Download WalletFeed on the App Store](https://apps.apple.com/app/apple-store/id6827429675?pt=125538749&ct=site&mt=8&ppid=f6c41ea8-4e73-43a2-a80e-11e7cd43261f)
