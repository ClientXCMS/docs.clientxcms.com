---
slug: nouvelle-version-2.17.3
title: New Version 2.17.3
authors: [martindev]
tags: [release, vat, billing, payments, security, v2.17.3]
translated: true
---
# v2.17.3

We are pleased to announce the release of version **2.17.3** of ClientXCMS!

![Version 2.17.3](/img/blog/versions/v2.17.3.png)

<!-- truncate -->

This maintenance release contains no database migration. Existing invoices do not change.

### Updating

1. If you use a captcha, check **before updating** that the saved keys belong to the selected provider. With the wrong keys, nobody can sign in, including you.
2. If you installed ClientXCMS from the repository, run `composer install --no-dev --optimize-autoloader`, then `npm run build`.
3. After updating, enter your company's VAT number in the billing settings. While it is empty, invoicing without VAT stays inactive.
4. If you sell troubleshooting or installation to individuals in another country, set these products as a service provided by a person.
5. Check the Stripe webhook secret and your staff permissions.

The [full release notes](https://github.com/ClientXCMS/ClientXCMS/releases/tag/2.17.3) (in French) detail the permissions involved, the known limitations and the changes planned for 2.18.

### Additions

- ➕ Invoices without VAT (reverse charge) for a company in another European Union country whose VAT number is verified, once your own company's VAT number is set.
- ➕ Online services invoiced without VAT for customers outside the European Union, including the United Kingdom and Switzerland, once your own company's VAT number is set.
- ➕ New type on each product, online service or service provided by a person, so that each one gets the right VAT on the same invoice.
- ➕ Each VAT rate shows its date and source, and can be edited in the settings.
- ➕ Invoice and credit note PDFs show the amount excluding tax and the VAT for each rate.
- ➕ When the server refuses a paid renewal, the service page shows the reason and a button to run the renewal again.
- ➕ A payment that does not match its invoice is shown in the invoice history.
- ➕ Customers are told not to pay a second time when PayPal still has to confirm their payment.
- ➕ An administrator can disable the two-factor authentication of another staff member.
- ➕ New default theme setting (light or dark) in the theme configuration.
- ➕ The dashboard shows an alert when the Stripe webhook secret is missing.

### Changes

- 🔄 Updated VAT rates: Estonia 24%, Finland 25.5%, Romania 21%, Slovakia 23%, Guadeloupe, Martinique and Réunion 8.5%, French Guiana and Mayotte 0%.
- 🔄 The SIREN is only required when electronic invoicing is enabled.
- 🔄 A credit note can only be issued on a paid invoice, up to its total.
- 🔄 The customer balance only pays invoices in the store currency, and pays an issued invoice in full or not at all.
- 🔄 A product with no price in the customer's currency is removed from the basket at checkout.
- 🔄 The domain included in a pack paid monthly is renewed for one year once twelve months of the pack are paid, instead of at each payment.
- 🔄 A suspension set by staff stays in place even if the customer pays, renews, cancels or requests an upgrade.
- 🔄 Each account protected by two-factor authentication will have to enter its code once after the update.
- 🔄 Updated Symfony and the passkey, SFTP and Markdown libraries.

### Fixes

- 🔧 Fixed service upgrade prices: the customer pays the difference between the two products for the remaining days, never a negative amount, and the renewal is only counted once.
- 🔧 When a renewal and an upgrade are invoiced for the same period, paying one cancels the other, unless the invoice also contains something else.
- 🔧 A paid renewal is applied only once, and a domain is renewed only once per payment, for the paid period.
- 🔧 The amount paid from the customer balance is given back, only once, when the invoice is cancelled or deleted.
- 🔧 The rest of an invoice partly paid from the balance can be paid with PayPal Express.
- 🔧 A paid invoice is no longer cancelled when the customer leaves a payment page or during the automatic cleanup.
- 🔧 Paying an old invoice no longer reopens an ended service.
- 🔧 Fixed invoice PDFs for amounts of €1,000 and above, and for stores with no address.
- 🔧 Fixed credit note PDFs: French text, and amounts excluding tax and VAT that add up to the amount entered.
- 🔧 A draft line keeps the price entered until its period is changed.
- 🔧 Fixed the delivery of a free trial ordered with a paid option.
- 🔧 A module that fails on one service no longer stops scheduled tasks from processing the next services.
- 🔧 Customers only see the billing periods that have a price.
- 🔧 Fixed the mass action that subtracts days from services.
- 🔧 Fixed hCaptcha, with a clear message when the provider does not respond.
- 🔧 Fixed the light and dark mode switch of the store.

### Security

- 🔒 A payment only settles an invoice when it matches its amount and currency.
- 🔒 The webhook secret of the Stripe account is now required.
- 🔒 Charging a customer's saved card requires the permission to view payment methods. Changing or deleting a customer's payment method also requires the permission to manage customers.
- 🔒 Mass delivery requires the permission to deliver services and only delivers pending services. Upgrading a service from the administration requires the permission to manage services.
- 🔒 The mail server, the site address and technical metadata can only be changed with an administrator role.
- 🔒 Each two-factor authentication code is accepted only once.
- 🔒 A slider option only accepts the values allowed by its step.
- 🔒 The password chosen when ordering is no longer displayed again.
- 🔒 Images sent by a customer in a ticket open through a link.
- 🔒 Customer names and addresses no longer accept angle brackets.
- 🔒 A new installation asks for a code shown on the server by the `php artisan clientxcms:install-secret` command.
