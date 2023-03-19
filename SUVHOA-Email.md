# Overview
- Mail hosting is provided by MXroute.
- Currently, there are a limited number of accounts (like `info` and `poolcheck`) used for correspondence between the HOA board and members.
  - This can be expanded later on but hosting space on the account is limited by overall storage space, so some sort of automatic forwarding policy will likely be needed in order to remain sustainable.
- Accounts have identical storage limits under MXroute as they did with HostPapa (500MB storage, 1GB/mo send/receive).
- Accounts will be configured with a 1 year retention policy, as outlined in [Managing Email Retention](https://github.com/suvhoa/suvhoa/wiki/SUVHOA-Email#managing-email-retention).
- The Distribution List for all HOA members is maintained by TeamHOA.
  - Mailings to HOA members is initiated by the board and conducted through TeamHOA mail services.
- Due to account/profile limitations with MXroute, this is the only service in the SUVHOA technology stack that must be administered by @sysadmininator.

# Domain Setup
With the suvhoa.com domain fully migrated to Cloudflare, standard documentation for [DNS](https://mxroutedocs.com/dns/cloudflare/) and [DKIM](https://mxroutedocs.com/dns/dkim/) provided by MXroute was used to migrate/establish mail services with the provider. No special or additional steps were taken during these processes. Although the domain does not currently employ [DMARC](https://mxroutedocs.com/dns/dmarc/), it can be setup at any time if spam becomes a concern. You can verify these settings using a standard online checker such as [this one](https://dmarcian.com/domain-checker/).

# Managing Email Retention
By default, MXroute mailboxes don't have retention policies applied. The following procedure describes how to apply a 1 year limit. Existing SUVHOA accounts have this applied and it is highly recommended for all new mailboxes. Without it, there is a risk of storage quota being hit and mail flow stopping until the mailbox can be manually purged.
1. Navigate to https://mail.mxlogin.com
    - Login with the email address and account password for the specified mailbox.
    - Ensure that `Client` is set to **MXlogin**.
2. Once logged in, use the menu (left) to select **Settings** then **Folders** (under Mail).
3. On the Folders screen (right/main), select the **✏️ icon (Edit option)** for the first folder, typically Inbox.
4. Click the `Purge messages older than` dropdown and select **1 year**.
    - Click **Update**.
    - Click **Save** (upper right).
5. **Repeat steps 2-4 for remaining folders** (Spam, Sent, Junk, Drafts, Archive, and Trash).
6. **Logout** using the menu item (left).

_Note: While the interface at MXlogin can be used to perform various mail activities for the account, it can be a very cluttered interface with the ability to inadvertently activate unwanted features/apps on the account. It is highly recommended to only use this interface for setting/adjusting retention policies and to use the [Webmail](https://webmail.suvhoa.com) link for general email use for a given account._

# Email Access
Credentials for email access and services are shared at the time of account creation. Support services for individual accounts (ie. password resets) is largely self-service using the "Forgot Password" link found on the MXRoute webmail logon page. Other administrative tasks, such as new accounts or modifying existing accounts, is currently handled by a volunteer administrator at the direction of the board.

## Webmail
- Navigate to https://webmail.suvhoa.com.
  - Use your @suvhoa.com email address and password to login.
  - 📧  

## Connecting to Gmail (or other)
_While the instructions below are tailored to Gmail, the information contained within this should also work for a large variety of mail providers (ie. Outlook/Hotmail, Proton, iCloud, etc.)._

Before you begin, ensure that you have your @suvhoa.com email address and account specific password.

1. In Gmail, go into settings and select the **Accounts and Import** tab.
2. In the **Check mail from other accounts** section, click **Add a mail account**.


![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/f729cdb3a8d81bd8a7cb7d582813584b4dab8035.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/cb24c851a7c20da6d4a2427be80661740d10b9ed.png)

- The `Username` field uses the **full email address**.

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/aafccd1cd9c1939617dd5d17299ba3610dedd073.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/d7bda9b3d945fd6b6d919696f134839245bfe4fc.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/175fab5ca77ea65e03ec3d579425570d0d5b9aa5.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/6be0499b7abd10e817c16dd43313005098a5dff3.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/12547af3161f6b9ec06970af49ef46c9b4df691f.png)

4. Click **Close window** as there will be a link in the email from the Gmail team.
   1. _Alternatively, especially if you are concerned the link may not work, you can leave this window open and wait for an email from the Gmail team to arrive in your @suvhoa.com mailbox (use the webmail option above to retrieve)._
   2. Use the code from the confirmation email to finalize the process.

- Gmail will poll your account a few times an hour on average, which means the time between when an email is sent and when it shows up in Gmail could be up to 20-30 minutes.
   - You can force an immediate poll in settings, on the `Accounts and Import` tab, in the _**Check mail from other accounts**_ section.

### Double-Check Everything is Working
Typically, this section is meant to be followed after setting up your @suvhoa.com email address with Gmail or another webmail provider, but it can also be useful with the standard webmail service if you think you may be having issues sending or receiving mail.

From your @suvhoa.com account (webmail, Gmail, or other app):
- **Compose a new message**.
- Ensure that the `From:` field is using **your @suvhoa.com address**.
- In a **separate window/tab**, go to **https://www.mail-tester.com**.
  - **Copy the temporary email address** displayed on the page.
- Go back to your window/tab containing the new message and **paste the mail-tester email address** into the `To:` field.
  - _Important: The email you send should be “real”. Give the Subject and Body a little bit of life, maybe tell a short one or two sentence story, but <u>avoid words like test, blah, etc</u>._
- **Go back to the mail-tester window/tab** and click **Check your score**.
  - _If it’s a 10 then everything is working as expected!_