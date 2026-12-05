# Troubleshooting

WalletFeed shows a message when it cannot read Wallet or send transactions to a destination.

## Correct problems with Wallet and Apple Intelligence

### If WalletFeed does not show your cards

WalletFeed shows only the Wallet accounts that you let it read. It can read only Apple Card, Apple Cash and Savings in the US.

Until you tap **Share** or **Don't Share** on the iOS screen **Share Wallet Data**, **Settings** › **Wallet** shows **Choose Accounts**. To let WalletFeed read your accounts, do these steps:

1. In WalletFeed, tap **Settings** (the gear button) at the top of the screen.
2. In the **Wallet** section, tap **Choose Accounts**.

   ![WalletFeed Settings, with Choose Accounts in the Wallet section.](https://walletfeed.app/docs/troubleshooting/walletfeed-settings.webp)

   Result: iOS shows **Share Wallet Data**.

3. Set the switch to on for each account that you let WalletFeed read.

   ![The Share Wallet Data screen, with switches for Apple Card, Apple Cash and Savings, and the Share button.](https://walletfeed.app/docs/troubleshooting/walletfeed-wallet-access.webp)

4. Tap **Share**.

After you tap **Share** or **Don't Share**, iOS does not show **Share Wallet Data** again. Then **Settings** › **Wallet** shows **Open Settings**. To change the accounts that WalletFeed can read, do these steps:

1. On your iPhone, open the Settings app.
2. Tap **Privacy & Security** › **Wallet** › **WalletFeed**.
3. Select the accounts that you let WalletFeed read.
4. Select the start date of each account.
5. Open WalletFeed.

For more information, refer to [Wallet accounts](/docs/wallet-accounts/).

### If WalletFeed does not show Ask Spending

WalletFeed shows Ask Spending only on an iPhone that can use Apple Intelligence, and only when Apple Intelligence is active.

1. On your iPhone, open the Settings app.
2. Tap **Apple Intelligence & Siri**.
3. Activate Apple Intelligence.
4. Open WalletFeed.
5. Tap **Settings** (the gear button) at the top of the screen.
6. In the **Privacy & Security** section, find **Summarize Spending**.

   ![WalletFeed Settings, with the Summarize Spending switch in the Privacy & Security section.](https://walletfeed.app/docs/troubleshooting/walletfeed-settings-2.webp)

   If WalletFeed shows **Summarize Spending**, WalletFeed can use Apple Intelligence. **Spending** then shows the field **Ask about your spending**.

   If WalletFeed does not show **Summarize Spending**, it cannot use Apple Intelligence at this time.

When **Summarize Spending** is off, **Spending** shows Ask Spending, but Apple Intelligence does not write the Monthly Summary. The Monthly Summary then shows two facts from WalletFeed.

Without Apple Intelligence, you can use **Spending** and **Search**. **Search** then finds the words that you type. For more information, refer to [Ask Spending](/docs/ask-spending/).

## Correct problems with destinations

### If a destination shows "Authentication failed"

The service did not let WalletFeed use the key, the token or the sign-in of the destination. The message can also tell you what to do, for example "Authentication failed. Replace the token." or "Authentication failed. Sign in again."

Some causes are:

- A deleted key
- An expired key
- A key that can only read data, for example a **Read Only** key in Sure.

If you do not select a different **Expiration** when you make a key in BankSync, BankSync stops the key after 90 days.

The destination screen has a button that corrects the problem:

| Destination | Button |
| --- | --- |
| A destination with an API key, for example Sure | **Replace Key** |
| A destination with a token, for example Lunch Money, or GitHub with a token | **Replace Token** |
| A destination with a sign-in, for example Google Sheets, or GitHub with **Sign In with GitHub** | **Sign In Again** |
| Zapier or Make | **Replace URL** |
| Webhook | **URL** and **Authorization** |

To use a new key, token or URL, do these steps:

1. In the service, make a new key, token or URL (refer to the guide for the destination in [Destinations](/docs/destinations/)).
2. In WalletFeed, tap **Destinations**.

   ![The Destinations screen, with "Authentication failed" below the n8n destination.](https://walletfeed.app/docs/troubleshooting/walletfeed-destinations-failure.webp)

3. Tap the destination.

   ![The n8n destination screen, with "Authentication failed" below Last Sync, and the URL and Authorization rows.](https://walletfeed.app/docs/troubleshooting/walletfeed-destination-failure.webp)

4. Tap **Replace Key**, **Replace Token** or **Replace URL**.
5. Paste the new key, token or URL.
6. Tap **Replace**.

For a webhook, do steps 1, 2 and 3. Then do these steps:

1. Tap **URL** or **Authorization**.
2. Type the new value.
3. Tap **Save**.

A destination with a sign-in can also show "Signed out. Open the destination and tap Sign In Again." A GitHub destination with **Sign In with GitHub** shows this message if it sends nothing to GitHub for 6 months. To correct this problem, do these steps:

1. In WalletFeed, tap **Destinations**.
2. Tap the destination.
3. Tap **Sign In Again**.
4. Get access to the same account that you used for the destination.

It is not necessary to delete the destination. After you correct the problem, WalletFeed sends the changes that the destination did not receive.

If the destination screen shows **Sending History** and **Try Again**, tap **Try Again**.

### If Destinations shows "Sync Requires Pro"

You do not have WalletFeed Pro at this time. WalletFeed sends transactions to destinations only with WalletFeed Pro.

1. In **Destinations**, tap **Upgrade**.
2. If you have a plan, tap **Restore Purchases** below the plans.

   Result: If the App Store finds your plan, the **WalletFeed Pro** screen closes.

3. If you do not have a plan, select a plan.
4. Complete the purchase.

For the plans, refer to [WalletFeed Pro](/docs/walletfeed-pro/).

### If WalletFeed Pro is not there after you used a TestFlight build

A TestFlight build uses the test store of Apple. A purchase in a TestFlight build is a test. Apple does not charge you, and a subscription from the test store stops after some days. A TestFlight build cannot find a purchase from the App Store, and the App Store version cannot find a purchase from a TestFlight build. In a TestFlight build, the **WalletFeed Pro** screen shows "In this test build, purchases are free. Real ones need the App Store version."

1. Open [WalletFeed on the App Store](https://apps.apple.com/app/id6827429675).
2. Tap **Update**.

   If the App Store shows only **Open**, open the TestFlight app, tap **WalletFeed**, and tap **Stop Testing**. Then install WalletFeed from the App Store.

3. Open WalletFeed.
4. If WalletFeed shows the **WalletFeed Pro** screen, tap **Restore Purchases** below the plans.

Your destinations and settings stay.

### If a destination shows "Off"

On the destination screen, **Enabled** is off. Thus, WalletFeed does not send transactions to the destination.

1. In **Destinations**, tap the destination.
2. Set **Enabled** to on.

   ![The Lunch Money destination screen, with the Enabled switch on.](https://walletfeed.app/docs/troubleshooting/walletfeed-destination-detail.webp)

### If destinations receive changes only while WalletFeed is open

**Background Sync** is off, or your iPhone started again and you did not type its passcode after that.

While WalletFeed is open, destinations receive changes in seconds. When WalletFeed is not open, iOS starts WalletFeed approximately 1 hour or less after a change in Wallet.

WalletFeed shows the **Sync** section in **Settings** only with WalletFeed Pro.

1. In WalletFeed, tap **Settings** (the gear button) at the top of the screen.
2. In the **Sync** section, set **Background Sync** to on.

   ![WalletFeed Settings, with the Background Sync switch on in the Sync section.](https://walletfeed.app/docs/troubleshooting/walletfeed-background-sync.webp)

3. After your iPhone starts again, type its passcode one time.

For more information, refer to [Background Sync](/docs/background-sync/).

To send each purchase seconds after you tap your iPhone to make the purchase, do these steps:

1. In **Settings** › **Sync**, tap **Automations**.

   ![The Automations screen, with the steps for After Each Card Tap.](https://walletfeed.app/docs/troubleshooting/walletfeed-automations.webp)

2. In **After Each Card Tap**, do the steps on the screen.

### If you get the notification "Sync Stopped"

For 3 days, WalletFeed did not send the changes to all your destinations correctly, and **Remind If Sync Stops** is on in **Settings** › **Sync**. This can occur when only one destination has a problem.

The notification tells you "A destination hasn't synced in 3 days. Open WalletFeed to check."

1. Open WalletFeed.

   Result: WalletFeed sends the changes to your destinations.

2. Tap **Destinations**.
3. If a destination shows a message, find the message on this page.

If you do not let WalletFeed send notifications, **Remind If Sync Stops** stays off.

### If you get the notification "Can't Sync"

WalletFeed cannot send to a destination, and **Failure Alerts** is on in **Settings** › **Sync**. The title of the notification is the name of the destination and "Can't Sync", for example **Budget Can't Sync**.

The text of the notification tells you the problem:

- If the text ends with "Open WalletFeed to fix it.", you must do the steps that follow.
- If the text ends with "WalletFeed keeps trying.", the destination did not receive data for more than 6 hours. WalletFeed tries again, and you do not have to do something. If the problem continues, do the steps that follow.
- If the text contains "while sending history", WalletFeed cannot send the earlier transactions of the destination, and you must do the steps that follow. New changes can continue to go to the destination.
- If the text has other steps, do those steps. If the text has no other steps, do the steps that follow.

1. Open WalletFeed.
2. Tap **Destinations**.
3. Tap the destination.
4. Find the message of the destination, or of its **History** row, on this page. Then do the steps for that message.

When the destination receives data again, WalletFeed removes the notification. For a history problem, WalletFeed removes the notification when it sends the next part of the history.

You get one notification when the errors start. If the problem changes to one that you must correct, you get one more notification.

### If WalletFeed shows "Notifications are off for WalletFeed."

In the iOS Settings app, notifications for WalletFeed are off. Your switches in **Settings** stay on, but you do not get notifications.

1. In WalletFeed, tap **Settings** (the gear button) at the top of the screen.
2. Below the switch, tap **Open Settings**.
3. Tap **Notifications**.
4. Set **Allow Notifications** to on.

### If a destination shows "Can't open the folder. Choose it again."

At this time, WalletFeed cannot open the folder that contains the CSV, OFX, QIF or Quicken CSV file.

1. In WalletFeed, tap **Destinations**.
2. Tap the destination.
3. Tap **Change Folder**.
4. Select the same folder again.
5. If WalletFeed shows "Couldn't open this folder.", select a different folder.

After you select the folder, WalletFeed saves all the transactions of the destination in the folder again.

### If a file changes only when you open WalletFeed

WalletFeed did not get access to the folder in the background. WalletFeed does not show a message for this problem.

1. Open WalletFeed.

   Result: WalletFeed changes the file while WalletFeed is open.

iOS can also start WalletFeed to change the file while your iPhone gets power from a charger. An automation from **Settings** › **Sync** › **Automations** also changes the file.

### If BankSync does not make the Apple Card table

BankSync did not make the table in approximately 30 seconds, for example because the workspace is at the table limit of its plan.

WalletFeed shows "You're signed in, but BankSync hasn't created or shared the Apple Card table." The message also gives the table limit of your plan, for example "The Free plan allows one table."

1. Tap **Open BankSync**.
2. In BankSync, delete a table that you do not use, or select a plan that has more tables.
3. In WalletFeed, tap **Try Again**.
4. If WalletFeed does not show the message again, tap **Add**.

If WalletFeed shows the message again, do these steps:

1. Tap **Sign In Again**.
2. In BankSync, give WalletFeed access to the workspace. Only the owner or an admin of the workspace can give this access.
3. In WalletFeed, tap **Add**.

API keys are available only on BankSync's Standard plan or a higher plan. With one of these plans, you can tap **Use an API Key Instead**. For more information, refer to [Send Apple Card transactions to BankSync](/guides/apple-card-to-banksync/).

### If a GitHub destination shows "changed in the repository"

With **Send** set to **Each Transaction**, **Hourly** or **Daily**, WalletFeed updates a file only while the repository has the file that WalletFeed wrote. A person or a workflow changed or deleted the file, and WalletFeed stopped its updates of that file. The message gives the month, for example "November 2026 changed in the repository, so WalletFeed stopped updating it." For a file of a day, the message is "A file for November 2026 changed in the repository, so WalletFeed stopped updating it." WalletFeed shows the message one time.

1. To keep your file, add the subsequent changes from Wallet to the file by hand.
2. To get the file from WalletFeed again, delete the file in GitHub. Then delete the destination, and add it again.

To prevent this message, make your changes after the month ends, keep them in a different file, or set **Send** to **Monthly**. For more information, refer to [Send Apple Card transactions to GitHub](/guides/apple-card-to-github/#options-for-send).

### If a GitHub destination shows "GitHub refused the commit"

The branch of the destination has protection, or a rule of the repository accepts changes only in a pull request. With **Send** set to **Each Transaction**, **Hourly** or **Daily**, the message gives the branch, for example "GitHub refused the commit to main. Set Send to Monthly, then choose Pull Request."

1. In WalletFeed, tap **Destinations**.
2. Tap the GitHub destination.
3. Set **Send** to **Monthly**.
4. In **Each Month**, select **Pull Request**.

If **Path** has `{dd}`, the message is "GitHub refused the commit to main. A pull request needs a Path with no {dd}." For the steps, refer to [Send Apple Card transactions to GitHub](/guides/apple-card-to-github/#if-the-destination-shows-github-refused-the-commit-to-main).

### If a GitHub destination shows "The repository is gone, or WalletFeed can't reach it"

The destination uses **Sign In with GitHub**. The repository is not in GitHub, or it is not one of the repositories of WalletFeed.

1. In WalletFeed, tap **Destinations**.
2. Tap the GitHub destination.
3. Tap **Choose Repositories**.
4. On the GitHub page, select the repository of the destination.

### If a Xero destination shows "Xero can't open"

Xero does not let WalletFeed open the organization of the destination. For example, a person removed WalletFeed in Xero, or the trial of the organization ended. The message gives the name of the organization, for example "Xero can't open Demo Company (US). Sign in again, or check its Xero plan."

1. In Xero, make sure that the organization has a trial or a paid plan.
2. In WalletFeed, tap **Destinations**.
3. Tap the Xero destination.
4. Tap **Sign In Again**.
5. On the Xero page, select the organization of the destination, and give WalletFeed access to it.

If WalletFeed shows "Xero didn't connect an organization. Sign in again and choose one.", you did not select an organization on the Xero page. Xero can also show a limit of connections. For more information, refer to [Send Apple Card transactions to Xero](/guides/apple-card-to-xero/).

## Prevent copies of transactions

### If Zapier, Make or a webhook receives a transaction two times

If WalletFeed stops before it sends all the changes, WalletFeed sends the same changes a second time after it starts again.

Zapier and Make do not find copies. Thus, a Zap or a scenario that adds a row for each change can add a transaction two times. **Send History** also sends previous transactions again. With **Send** set to **Monthly**, a Zap or a scenario can receive the same month two times. It can use the `month` field to find a month that it received before.

1. Open the Zap or the scenario.
2. Before the step that adds a row, add a step that finds the row by its `id`.
3. If the step finds the row, update that row.
4. If the step does not find the row, add a new row.

A webhook server must update the row that has the same `id` as the transaction (`data.id`). The server can use the `webhook-id` header to find an event that WalletFeed sent two times. For more information, refer to [Webhook format](/docs/webhooks/).

### If your app shows each imported transaction two times

You imported the same QIF file two times, and a QIF file has no transaction ID.

1. In your app, delete the second copy of each transaction.
2. Import each QIF file only one time, after the end of its month.

An OFX file has an ID for each transaction. Actual, GnuCash and Moneydance use this ID and do not add a transaction two times. A CSV file has a **WalletFeed ID** column, but only some apps use it to find copies.

### If Quicken for Windows shows each transaction two times

You imported the same Quicken CSV file two times. Quicken adds all the transactions in a CSV file each time that you import the file.

1. In Quicken, delete the transactions of the second import.
2. Import each Quicken CSV file only one time.

WalletFeed writes each Quicken CSV file one time, 5 days after its month ends, and does not change it after that. For more information, refer to [Import Apple Card transactions into Quicken for Windows](/guides/apple-card-to-quicken-for-windows/).

### If YNAB shows a transaction two times

The YNAB app also connects to Wallet, and it puts your transactions in YNAB. If the YNAB app and WalletFeed send the same Wallet account to one YNAB account, YNAB keeps the two copies. YNAB does not join a copy from the YNAB app with a copy from WalletFeed.

1. In YNAB, delete one copy of each transaction.
2. For each YNAB account, use WalletFeed or the YNAB connection to Wallet. Do not use the two together.

The [guide for YNAB](/guides/apple-card-to-ynab/) gives more information.

### If a destination shows a transaction two times

WalletFeed finds each transaction in the destination by its ID. If WalletFeed cannot find that ID, it adds the transaction again.

WalletFeed keeps the ID in these locations:

| Destination | Location of the ID |
| --- | --- |
| Google Sheets | Column A, **WalletFeed ID** |
| Airtable, Notion and Coda | The **WalletFeed ID** field, property or column |
| PocketSmith | The `wf:` note |
| Wallet by BudgetBakers | The `wf:` text at the end of the note |
| YNAB | An ID that YNAB keeps for each transaction from WalletFeed. YNAB does not show it. |
| QuickBooks Online | The **Ref no.**, which starts with `WF` |
| Linear | The WalletFeed item in **Resources**, and the **WalletFeed ID** row or line in the description, in the team that you selected |

In Notion, WalletFeed also cannot find a row that you moved to the archive.

1. In the service, find the two copies of the transaction.
2. Delete the copy that has no ID or a changed ID.
3. Do not change or delete the ID of the other transactions.

## Send an e-mail to customer support

If the steps on this page do not correct the problem, send a report from WalletFeed. The report is an e-mail that you send from your e-mail account.

1. On your iPhone, open WalletFeed.
2. Tap **Settings** (the gear button) at the top of the screen.
3. In the **About** section, tap **Report a Problem**.
4. Type the problem.

   ![The Report a Problem screen in WalletFeed, with a description of the problem, Include Diagnostics set to on and the Send button.](https://walletfeed.app/docs/troubleshooting/walletfeed-report-a-problem.webp)

5. Tap **Send**.

   Result: Mail shows the e-mail to support@walletfeed.app.

6. Tap the send button in Mail.

WalletFeed adds diagnostics to the e-mail. The diagnostics give the versions of WalletFeed and iOS, the model of your iPhone, some settings and the status of each destination. They do not include transactions, keys or the names of your accounts and destinations.

For a destination that could not send, the diagnostics also give the type of the last error and its time. An example is `Error Detail: HTTP 422 (2026-10-30T14:02:11Z)`. While **Send History** waits after an error, the line `History Error Detail:` gives the same data.

- To see the diagnostics before you send the e-mail, tap **Preview**.
- To send the e-mail without the diagnostics, set **Include Diagnostics** to off.

If Mail on your iPhone has no e-mail account, WalletFeed shows the address of customer support, **Share Report** and **Copy Report**. Send the report to that address from a different app.

You can also send an e-mail to [support@walletfeed.app](mailto:support@walletfeed.app) from a different app. In the e-mail, include these items:

- The model of your iPhone
- The version of iOS on your iPhone
- The destination that has the problem, for example Google Sheets.

Do not send API keys, tokens or information about your transactions. In WalletFeed, **Settings** › **Support** opens the support page.
