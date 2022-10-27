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

- Login to your Cloudflare account.
  - If prompted, select the SUVHOA account.
- On the left-hand side, click Domain Registration > Manage Domains.
- From the domain list, click 'Manage' next to suvhoa.com
- On the 'Manage suvhoa.com' page you can control the following:
  - Registration (tab)
    - Enable/diable auto-renew.
    - Renew (manually) or extend registration.
    - Change the default payment option.
  - Contacts (tab)
    - Modify WHOIS info for all required domain contacts.
  - Configuration (tab)
    - Enable/disable DNSSEC. _*-Best to leave this enabled._
    - Unlock/Transfer domain to another registrar.

# DNS Management

# WAF and Page Rules