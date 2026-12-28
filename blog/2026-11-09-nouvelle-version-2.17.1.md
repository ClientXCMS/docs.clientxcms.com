---
slug: nouvelle-version-2.17.1
title: New Version 2.17.1
authors: [martindev]
tags: [release, integrations, dependencies, security, v2.17.1]
translated: true
---
# v2.17.1

We are pleased to announce the release of version **2.17.1** of ClientXCMS!

![Version 2.17.1](/img/blog/versions/v2.17.1.png)

<!-- truncate -->

### Additions

- ➕ Added integration events for the customer lifecycle: registration, suspension, ban and reactivation, shown in the administration and the action logs.

### Changes

- 🔄 Updated Axios from 1.18.1 to 1.21.0.
- 🔄 Updated Laravel Vite Plugin from 3.1.3 to 3.2.1.
- 🔄 Updated Vite from 8.2.2 to 8.3.4.
- 🔄 Updated Preline Accordion from 4.2.0 to 5.0.0.
- 🔄 Updated Chart.js from 4.4.1 to 4.6.1.
- 🔄 Updated League CommonMark from 2.10.1 to 2.10.7.
- 🔄 Updated PhpSpreadsheet from 1.30.6 to 1.30.7.
- 🔄 Updated phpseclib from 3.0.55 to 3.0.58.
- 🔄 Updated Symfony HTTP Foundation from 7.4.18 to 7.4.23.
- 🔄 Updated Symfony YAML from 7.4.14 to 7.4.23.
- 🔄 Updated several transitive dependencies, including brace-expansion, follow-redirects, markdown-it, PostCSS Selector Parser and source-map-js.

### Fixes

- 🔧 Fixed adding payment fees to invoices that have already been issued, which was not possible.
- 🔧 Fixed the initialization of Passkeys when the package classes are not available.

### Security

- 🔒 Updated JavaScript and PHP dependencies together to fix several known vulnerabilities, including in Axios, CommonMark, phpseclib, Symfony, follow-redirects, markdown-it and PostCSS Selector Parser.
