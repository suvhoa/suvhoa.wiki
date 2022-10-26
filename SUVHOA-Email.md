# Overview
- Mail hosting is provided by MXroute.
- Currently, there are a limited number of accounts (like `info` and `poolcheck`) used for correspondence between the HOA board and members.
  - This can be expanded later on but hosting space on the account is limited by overall storage space, so some sort of automatic forwarding policy will likely be needed in order to remain sustainable.
- Accounts have identical storage limits under MXroute as they did with HostPapa (500MB storage, 1GB/mo send/receive).
- The Distribution List for all HOA members is maintained by TeamHOA.
  - Mailings to HOA members is initiated by the board and conducted through TeamHOA mail services.
- Due to account/profile limitations with MXroute, this is the only service in the SUVHOA technology stack that must be administered by @sysadmininator.

# Domain Setup
With the suvhoa.com domain fully migrated to Cloudflare, standard documentation for [DNS](https://mxroutedocs.com/dns/cloudflare/) and [DKIM](https://mxroutedocs.com/dns/dkim/) provided by MXroute was used to migrate/establish mail services with the provider. No special or additional steps were taken during these processes. Although the domain does not currently employ [DMARC](https://mxroutedocs.com/dns/dmarc/), it can be setup at any time if spam becomes a concern. You can verify these settings using a standard online checker such as [this one](https://dmarcian.com/domain-checker/).

# Email Access (board members)
_To be documented_

## Webmail
_To be documented_

## Connecting to Gmail (or other)
_While the instructions below are tailored to Gmail, the information contained within this should also work for a large variety of mail providers (ie. Outlook/Hotmail, Proton, iCloud, etc.)._

Before you begin, ensure that you have your @suvhoa.com email address and account specific password.

1. In Gmail, go into settings and select the “Accounts and Import” tab.
2. In the “Check mail from other accounts” section, click “Add a mail account”.


![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/f729cdb3a8d81bd8a7cb7d582813584b4dab8035.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/cb24c851a7c20da6d4a2427be80661740d10b9ed.png)

- The Username field uses the full email address.

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/aafccd1cd9c1939617dd5d17299ba3610dedd073.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/d7bda9b3d945fd6b6d919696f134839245bfe4fc.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/175fab5ca77ea65e03ec3d579425570d0d5b9aa5.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/6be0499b7abd10e817c16dd43313005098a5dff3.png)

![](https://mxrouteprod.b-cdn.net/wp-content/uploads/2021/05/12547af3161f6b9ec06970af49ef46c9b4df691f.png)

4. Click “Close window” as there will be a link in the email from the Gmail team.
   1. Alternatively, especially if you are concerned the link may not work, you can leave this window open and wait for an email from the Gmail team to arrive in your @suvhoa.com mailbox (use the webmail option above to retrieve).
   2. Use the code from the confirmation email to finalize the process.

- Gmail will poll your account a few times an hour on average, which means the time between when an email is sent and when it shows up in Gmail could be up to 20-30 minutes.
   - You can force an immediate poll in settings, on the “Accounts and Import” tab, in the “Check mail from other accounts” section.

### Double-check everything is working
_ THIS SECTION NEEDS CLEANUP_
After clicking on the verification link and confirming, refresh your whole gmail tab.

Compose a new message, and “From:” should now be a drop-down whereby you can select your new address.

Go to https://www.mail-tester.com/, and use your new alias to send an email to the address shown on the page. The email should be “real”, so avoid words like test, blah, etc.

Now go back to mail-tester page and click “Then check your score”. If it’s a 10 then everything worked!