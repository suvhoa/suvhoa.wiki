# Overview
All services and management options in this section are configured via Cloudflare.
- suvhoa.com is registered with [Cloudflare Registrar](https://developers.cloudflare.com/registrar/).
- suvhoa.com DNS records are managed via [Cloudflare DNS](https://developers.cloudflare.com/dns/).
- Other Cloudflare technologies used are:
  - [SSL/TLS](https://developers.cloudflare.com/ssl/)
  - [Web Application Firewall](https://developers.cloudflare.com/waf/) (WAF)
  - [Page Rules / URL Forwarding](https://developers.cloudflare.com/rules/)

# Domain Registration
Since the suvhoa.com domain is already registered, this section will not cover new registrations or how the domain was migrated from its previous registrar. The focus will be on quickly getting to registration related details, such as domain contacts, WHOIS privacy, and renewals/billing.

- **Login to your Cloudflare account**.
  - If prompted, **select the SUVHOA account**.
- On the left-hand side, click **Domain Registration > Manage Domains**.
- From the domain list, click **Manage** next to suvhoa.com
- On the `Manage suvhoa.com` page you can control the following:
  - `Registration` (tab)
    - Enable/disable auto-renew.
    - Renew (manually) or extend registration.
    - Change the default payment option.
  - `Contacts` (tab)
    - Modify WHOIS info for all required domain contacts.
  - `Configuration` (tab)
    - Enable/disable DNSSEC. _*-Best to leave this enabled._
    - Unlock/Transfer domain to another registrar.

# DNS Management
_**DNS records are largely set and forget**_, but should the need arise to modify anything in this area, the steps below will guide you to the necessary config screens:
- **Login to your Cloudflare account**.
  - If prompted, **select the SUVHOA account**.
- On the left-hand side, click **Websites**, then click the **suvhoa.com** site button.
- On the left-hand side, click **DNS**.
  - Here you will see sections dedicated to:
    - `DNS management` for suvhoa.com _*-If DNS ever needs adjustments; this is where it'll happen._
    - `Cloudflare Nameservers` _*-These are default and cannot be changed but may be needed to enable other services later on._
    - `Enable/disable DNSSEC` _*-Best to leave this enabled._
    - `Email Security` _*-Note this is not currently used for SUVHOA email services._

# Other Cloudflare Technologies Used
## SSL/TLS
These settings control website security and certificates. _**The defaults for many of the options in here are already set to best practices**_.
- **Login to your Cloudflare account**.
  - If prompted, **select the SUVHOA account**.
- On the left-hand side, click **Websites**, then click the **suvhoa.com** site button.
- On the left-hand side, click **SSL/TLS**.
  - The default view is `Overview`, which contains the `SSL/TLS` encryption mode.
  - This should be set to _**Full**_. _*-Note that Full (Strict), while desirable, is currently not turnkey with Github pages._
- On the left-hand side, click **Edge Certificates**.
  - `Edge Certificates` (section) shows the current state of site certificates. _*-These should be auto-renewed by Cloudflare._
  - `Always Use HTTPS` (section): **Enabled**
  - `HTTP Strict Transport Security (HSTS)`: **Disabled** _*-Be sure to read up on this technology before changing it._
  - `Minimum TLS Version`: **TLS 1.2** _*-This will need to be upgraded eventually, but doing so can cause older devices to not work with the site._
  - `Opportunistic Encryption`: **Enabled**
  - `TLS 1.3`: **Enabled**
  - `Automatic HTTPS Rewrites`: **Enabled**
  - `Disable Universal SSL` _*-Should be left alone. Can break site certificates._

## Web Application Firewall (WAF)
While no policies or rules are configured under the WAF section directly, the Settings screen contains a default set of controls that are helpful in protecting the site and visiting users.
- **Login to your Cloudflare account**.
  - If prompted, **select the SUVHOA account**.
- On the left-hand side, click **Websites**, then click the **suvhoa.com** site button.
- On the left-hand side, click **Security**, then click **Settings**.
  - `Security Level`: **Medium**
  - `Challenge Passage`: **30 minutes**
  - `Browser Integrity Check`: **Enabled**
  - `Privacy Pass Support`: **Enabled**

## Page Rules / URL Forwarding
_**A single page rule has been configured for initial site deployment**_, which handles redirecting users to the appropriate webmail URL when loading SUVHOA email. Instructions on how to get to this area and existing rule are below. Modification of the rule and any future rules (limit of 3 for free plans) should be planned carefully and follow any considerations outlined by [Cloudflare documentation](https://support.cloudflare.com/hc/articles/218411427) on the subject.
- **Login to your Cloudflare account**.
  - If prompted, **select the SUVHOA account**.
- On the left-hand side, click **Websites**, then click the **suvhoa.com** site button.
- On the left-hand side, click **Rules**, then click **Page Rules**.
  - Here you will find the existing `URL Forwarding` rule that takes SUVHOA email users to the appropriate URL for accessing mail services.
  - _Note to site administrators: consider testing and implementing a URL Rewrite rule instead. The webmail page at MXRoute may not fully support it, but it will provide a more seamless URL experience within the browser._