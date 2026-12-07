# PayHere integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `payhere`
- Class: `Modules\PaymentGateways\Payhere\PayhereGateway`
- Installed path: `modules/payment-gateways/payhere/PayhereGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `merchant_id` (text), required — Merchant ID
- `merchant_secret` (password), required — Merchant Secret. From Integrations in your PayHere account. Each secret is tied to the domain of this site.
- `app_id` (text) — App ID. Optional. Business App with the Payment Retrieval API permission, used to confirm payments when the customer returns.
- `app_secret` (password) — App Secret

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
