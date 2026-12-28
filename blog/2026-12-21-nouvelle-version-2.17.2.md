---
slug: nouvelle-version-2.17.2
title: New Version 2.17.2
authors: [martindev]
tags: [release, vat, billing, security, v2.17.2]
translated: true
---
# v2.17.2

We are pleased to announce the release of version **2.17.2** of ClientXCMS!

![Version 2.17.2](/img/blog/versions/v2.17.2.png)

<!-- truncate -->

### Additions

- ➕ New company country VAT mode: a business or association customer is charged the VAT rate of its company's country, or of its account's country when none is set.
- ➕ EU VAT numbers are checked against the European Commission's VIES service; the check can be turned off in the billing settings.
- ➕ The company country is filled in from the VAT number confirmed by VIES; staff can set it by hand from the customer card.
- ➕ The customer's fiscal profile shows the VAT rate applied.
- ➕ New security setting for the terms of service link at sign-up: when set, the sign-up form shows a required checkbox linking to it.
- ➕ Bulgarian language added.

### Changes

- 🔄 VAT is now calculated from the invoice's customer instead of the signed-in user, so automatic renewals and invoices edited by staff use the right rate.
- 🔄 The fiscal profile and Stripe tax rates use the VAT country that applies.
- 🔄 The default VAT country is now only required for the fixed rate mode.

### Fixes

- 🔧 Fixed the default VAT country shown in the billing settings, which did not reflect the saved value.
- 🔧 Fixed the price including tax of free trial items, which stored the VAT amount instead of the price.

### Security

- 🔒 Only a VAT number confirmed by VIES can set the company country: a made-up prefix can no longer get a lower VAT rate.
- 🔒 The VAT mode setting only accepts its expected values.
- 🔒 The terms of service link only accepts http or https addresses.
