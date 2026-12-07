# PayHere for MyBill

Cards, eZ Cash, mCash, Genie and internet banking in Sri Lanka through PayHere checkout, confirmed by the signed server notification.

This is the official PayHere payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- PayHere website: https://www.payhere.lk
- PayHere API documentation: https://support.payhere.lk/api-&-mobile-sdk/checkout-api

## What it does

- Signed webhook notifications

## Supported currencies

LKR, USD, GBP, EUR and AUD

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **PayHere** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the PayHere credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID | text | Yes |
| Merchant Secret | password | Yes |
| App ID | text | No |
| App Secret | password | No |

- **Merchant Secret** — From Integrations in your PayHere account. Each secret is tied to the domain of this site.
- **App ID** — Optional. Business App with the Payment Retrieval API permission, used to confirm payments when the customer returns.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-payhere/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
