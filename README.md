# MXroute for MyBill

Sell MXroute email hosting from your MXroute reseller account. Creates a user on your package, adds the client's domain, and handles suspend, unsuspend, terminate, package and password changes and usage.

This is the official MXroute server module for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

## What it does

- Create accounts
- Suspend accounts
- Unsuspend accounts
- Terminate accounts
- Change packages
- Change passwords
- Report disk and bandwidth usage
- Single sign-on into the control panel

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **MXroute** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the MXroute credentials below.

### Per-product settings

| Setting | Type | Required |
| --- | --- | --- |
| MXroute package | text | Yes |
| Add the service domain | select | No |

- **MXroute package** — A package from your MXroute reseller panel (Reseller → Packages).
- **Add the service domain** — MXroute asks for a verification TXT record before it accepts a new domain. Until it is in place the domain stays pending and MyBill retries on each usage sync.

## Requirements

- MyBill 1.0.61 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-mxroute/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
