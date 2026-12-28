---
slug: nouvelle-version-2.17.1
title: Nouvelle version 2.17.1
authors: [martindev]
tags: [release, integrations, dependencies, security, v2.17.1]
---
# v2.17.1

Nous sommes heureux de vous annoncer la sortie de la version **2.17.1** de ClientXCMS !

![Version 2.17.1](/img/blog/versions/v2.17.1.png)

<!-- truncate -->

### Ajouts

- ➕ Ajout d’événements d’intégration pour le cycle de vie des clients : inscription, suspension, bannissement et réactivation, avec affichage dans l’administration et les journaux d’actions.

### Modifications

- 🔄 Mise à jour d’Axios de 1.18.1 vers 1.21.0.
- 🔄 Mise à jour de Laravel Vite Plugin de 3.1.3 vers 3.2.1.
- 🔄 Mise à jour de Vite de 8.2.2 vers 8.3.4.
- 🔄 Mise à jour de Preline Accordion de 4.2.0 vers 5.0.0.
- 🔄 Mise à jour de Chart.js de 4.4.1 vers 4.6.1.
- 🔄 Mise à jour de League CommonMark de 2.10.1 vers 2.10.7.
- 🔄 Mise à jour de PhpSpreadsheet de 1.30.6 vers 1.30.7.
- 🔄 Mise à jour de phpseclib de 3.0.55 vers 3.0.58.
- 🔄 Mise à jour de Symfony HTTP Foundation de 7.4.18 vers 7.4.23.
- 🔄 Mise à jour de Symfony YAML de 7.4.14 vers 7.4.23.
- 🔄 Mise à jour de plusieurs dépendances transitives, notamment brace-expansion, follow-redirects, markdown-it, PostCSS Selector Parser et source-map-js.

### Corrections

- 🔧 Correction de l’ajout des frais de paiement sur les factures déjà émises.
- 🔧 Correction de l’initialisation des Passkeys lorsque les classes du package ne sont pas disponibles.

### Sécurité

- 🔒 Mise à jour groupée des dépendances JavaScript et PHP afin de corriger plusieurs vulnérabilités connues, notamment dans Axios, CommonMark, phpseclib, Symfony, follow-redirects, markdown-it et PostCSS Selector Parser.
