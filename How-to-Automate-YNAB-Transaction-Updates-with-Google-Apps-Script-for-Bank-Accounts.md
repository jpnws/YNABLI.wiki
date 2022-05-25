**Automate YNAB transaction updates for bank account purchases, payments, deposits, withdrawals, transfers, statement credits, and refund credits.**

# Introduction

[YNAB (You Need a Budget)](https://www.youneedabudget.com/) is a personal budgeting app. It already has a feature that can automatically pull and sync transactions from a connected bank. However, sometimes the transactions do not get synced until hours or even days later. Using the implementation described in this article, we can update the transactions within minutes upon a purchase, payment, deposit, withdrawal or outgoing/incoming transfers, statement credits, and refund credits for bank accounts.

# Pre-requisites

* You must have a Gmail account and it must be the email address where the email alerts are delivered.

# Create a Gmail Filter and Label

1. Log in to Gmail and go to **Settings**.
2. Go to **Filters and Blocked Addresses** and **Create a new filter**.
3. Set the **From** field to **Chase** and click **Continue**.
4. Check the following boxes.
    * *Skip the Inbox (Archive it)*.
    * *Apply the label*. Create a new label called **Chase**.
    * *Never send it to Spam*. (optional)
    * *Never mark it as important*. (optional)
    * *Categorize as: Primary*. (optional)
    * *Also apply filter to matching messages*. (optional)

# Generate a YNAB Personal Access Token

1. Go to YNAB's **Account Settings** and then to **Developer Settings**.
2. Under **Personal Access Tokens**, create a **New Token**.
3. Copy and store the generated token somewhere safe.

# Get the Budget ID and Account ID.

1. Go back to your main YNAB budget page and select your Chase account.
2. Once you're on the Chase transactions page, examine the URL.
    * **Example:** *app.youneedabudget **(dot)** com/abc1def2-1234-1234-7abc-bud3get61ab34/**accounts**/abc1d23e-1a23-12ab-a1b2-acc3ount678c*
    * **Budget ID** = abc1def2-1234-1234-7abc-bud3get61ab34
    * **Account ID** = abc1d23e-1a23-12ab-a1b2-acc3ount678c
3. Copy and store the budget and account IDs somewhere safe.

# Get the Bank Account Number

<details closed>
<summary><strong>Chase Checking Account</strong></summary>
<ol>
<li>
Log in to Chase website and copy the last 4 digits of your bank account number.
<ul>
<li>
The number needs to be for the checking account that is connected with YNAB for which you're automating the transaction updates.
</li>
</ul>
</li>
<li>Store the last 4 digits somewhere safe.</li>
</ol>
</details>

# Enable Bank Alerts

<details closed>
    <summary><strong>Chase Checking Account</strong></summary>
<ol>
   <li>Log in to Chase and go to **Profile & Settings**.</li>
   <li>Select **Alerts** from the sidebar and click **Choose alerts**.</li>
   <li>On **Show alerts for** dropdown menu, select your checking account.</li>
   <li>Scroll down and expand each of the sections and go through the following steps.</li>
   <li>
     Select the **Email** checkbox for the following alerts.
     <ul>
         <li>An online deposit has been submitted to this account</li>
         <li>An ATM deposit has posted to this account</li>
     </ul>
   </li>
<li>
Set the dollar amount to 0.00 and select **Email** checkbox for the following alerts.
<ul>
<li>A direct deposit greater than $\__\__\__\___ (USD) has posted to this account</li>
<li>An incoming wire transfer exceeds $\__\__\__\___ (USD)</li>
<li>A bill payment exceeds $\__\__\__\___ (USD)</li>
<li>An outgoing wire transfer exceeds $\__\__\__\___ (USD)</li>
<li>A debit card transaction exceeds $\__\__\__\___ (USD)</li>
<li>An ATM withdrawal exceeds $\__\__\__\___ (USD)</li>
<li>An external transfer exceeds $\__\__\__\___ (USD)</li>
</ul>
</li>
</ol>

> Note: I have never used Chase's bill payment feature to pay any bills, so I do not have any bill payment alert emails from them. It would be great if someone could tell me a few unique keywords from the bill payment email's **subject** and some **keywords near the dollar amount** and the **payee** within the email body - careful not to disclose any of your sensitive info. Or, you can always check out the [GitHub repo](https://github.com/jiparkdev/YNABLI) and do a pull request after making the changes on your own.


</details>

# Set up Google Apps Script

## Create a New Apps Script Project

1. Go to **My Projects** page: https://script.google.com/home/my.
2. Click the **New Project** button.
3. Rename the title of your project to whatever you like.
    * For example: YNABLI-Chase-Checking
4. Remove all the automatically generated default code from the project.
5. Go here: https://github.com/jiparkdev/YNABLI/blob/main/YNABLI-Chase-Checking.gs
    * Copy the entire code and paste it into your project.
    * The script should save automatically, but you can also ctrl+s to save it manually.

## Set the Script Timezone

1. Go to **Project Settings** for your project.
2. Click the **Time zone** dropdown menu.
3. Pick your timezone. Typically, your home time zone.
4. Keep the Project Settings page open for the next steps.

## Set the Script Properties

1. Go to **Project Settings** for your project.
2. Then scroll down to the **Script Properties** section.
3. Click **Edit script properties** and click **Add script property** as needed.
4. Add a property named **ACCESS_TOKEN** and paste in your YNAB's access token.
6. Add a property named **ACCOUNT_ID** and paste in your YNAB's account ID.
7. Add a property named **BUDGET_ID** and paste in your YNAB's budget ID.
8. Add a property named **LAST4_ACCT_NUM** and paste in last 4 of bank account.
9. Click **Save script properties**.
10. Keep your apps script open for the next steps.

## Automating Script Executions

> I've set the script to execute every 5 minutes, but you can always configure the execution schedule to your liking. But, always be sure to run the **main** function.

1. Go to  **Triggers** page for your script.
2. Click **Add Trigger**.
3. **Choose which function to run:** main
4. **Choose which deployment should run:** Head
5. **Select event source:** Time-driven
6. **Select type of time based trigger:** Minutes timer
7. **Select minute interval:** Every 5 minutes
8. **Failure notification settings:** Notify me daily
9. Click the **Save** button.
10. At this point, a popup will appear requesting to choose a Google account for this script. Choose the Gmail account that the script will access.
11. You'll probably see the message ***Google hasn't verified this app***.
12. Click the _**Advanced**_ link and click _**[your project name] (unsafe)**_ link.
13. You'll be taken to a page that says *[your project name]* wants to access your Google Account. Click the **Allow** button.
> You might get a **Security alert** email from Google after this. Open the email, click ***Check activity*** and click ***Yes, it was me***.

# Conclusion

From now on the script will run at a set time interval. At every execution, it will go through your *unread* emails that are labeled *Chase*, parse them, add the transactions to YNAB, and then set the emails to *read*.

> If you want to set up another checking account, you need to go through the above **Enable Chase Alerts** and **Set up Google Apps Script** steps for it with a new project, with a different script name, and with a different last 4 digits of checking account.