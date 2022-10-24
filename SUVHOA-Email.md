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
_To be documented_