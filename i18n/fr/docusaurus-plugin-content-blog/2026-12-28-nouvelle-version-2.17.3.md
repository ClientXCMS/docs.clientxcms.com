---
slug: nouvelle-version-2.17.3
title: Nouvelle version 2.17.3
authors: [martindev]
tags: [release, vat, billing, payments, security, v2.17.3]
---
# v2.17.3

Nous sommes heureux de vous annoncer la sortie de la version **2.17.3** de ClientXCMS !

![Version 2.17.3](/img/blog/versions/v2.17.3.png)

<!-- truncate -->

Cette version corrective ne contient pas de migration de base de données. Les factures déjà créées ne changent pas.

### Mise à jour

1. Si vous utilisez un captcha, vérifiez **avant la mise à jour** que les clés enregistrées sont celles du fournisseur choisi. Avec de mauvaises clés, plus personne ne peut se connecter, vous compris.
2. Si vous avez installé ClientXCMS depuis le dépôt, lancez `composer install --no-dev --optimize-autoloader`, puis `npm run build`.
3. Après la mise à jour, renseignez le numéro de TVA de votre entreprise dans les paramètres de facturation. Tant qu'il est vide, la facturation sans TVA reste inactive.
4. Si vous vendez du dépannage ou de l'installation à des particuliers d'un autre pays, choisissez « Prestation assurée par une personne » sur ces produits.
5. Vérifiez le secret de webhook Stripe et les permissions de votre équipe.

Les [notes de version complètes](https://github.com/ClientXCMS/ClientXCMS/releases/tag/2.17.3) détaillent les permissions concernées, les limites connues et les changements prévus en 2.18.

### Ajouts

- ➕ Ajout de la facturation sans TVA (autoliquidation) pour une entreprise d’un autre pays de l’Union européenne dont le numéro de TVA est vérifié, une fois le numéro de TVA de votre entreprise renseigné.
- ➕ Ajout de la facturation sans TVA des services en ligne pour les clients hors de l’Union européenne, Royaume-Uni et Suisse compris, une fois le numéro de TVA de votre entreprise renseigné.
- ➕ Ajout d’un type sur chaque produit, « Service en ligne » ou « Prestation assurée par une personne », pour appliquer la bonne TVA à chacun sur une même facture.
- ➕ Chaque taux de TVA affiche sa date et sa source, et se modifie dans les réglages.
- ➕ Ajout du détail par taux de TVA (montant hors taxes et TVA) sur le PDF des factures et des avoirs.
- ➕ Ajout du bouton « Relancer le renouvellement » et de la raison du refus sur la fiche d’un service dont le renouvellement payé a été refusé par le serveur.
- ➕ Un paiement qui ne correspond pas à sa facture apparaît dans l’historique de celle-ci.
- ➕ Le client est prévenu de ne pas payer une seconde fois lorsque PayPal doit encore confirmer son paiement.
- ➕ Un administrateur peut désactiver la double authentification d’un membre de l’équipe.
- ➕ Ajout du réglage « Thème par défaut » (clair ou sombre) dans la configuration du thème.
- ➕ Une alerte s’affiche sur le tableau de bord lorsque le secret de webhook Stripe est manquant.

### Modifications

- 🔄 Mise à jour des taux de TVA : Estonie 24 %, Finlande 25,5 %, Roumanie 21 %, Slovaquie 23 %, Guadeloupe, Martinique et La Réunion 8,5 %, Guyane et Mayotte 0 %.
- 🔄 Le SIREN n’est demandé que si la facturation électronique est activée.
- 🔄 Un avoir se fait uniquement sur une facture payée, sans dépasser son total.
- 🔄 Le solde du client ne paie que les factures dans la devise de la boutique, et règle une facture déjà émise en entier ou pas du tout.
- 🔄 Un produit sans tarif dans la devise du client est retiré du panier à la commande.
- 🔄 Le domaine inclus dans un pack payé au mois est renouvelé d’un an une fois douze mois du pack payés, et non plus à chaque paiement.
- 🔄 Une suspension posée par l’équipe reste en place même si le client paie, renouvelle, résilie ou demande une amélioration.
- 🔄 Chaque compte protégé par la double authentification devra saisir son code une fois après la mise à jour.
- 🔄 Mise à jour de Symfony et des bibliothèques de clés d’accès, de SFTP et de Markdown.

### Corrections

- 🔧 Correction du prix des améliorations de service : le client paie la différence entre les deux offres pour les jours restants, jamais un montant négatif, et le renouvellement n’est compté qu’une seule fois.
- 🔧 Lorsqu’un renouvellement et une amélioration sont facturés pour la même période, le paiement de l’un annule l’autre, sauf si la facture contient aussi autre chose.
- 🔧 Un renouvellement payé est appliqué une seule fois, et un domaine n’est renouvelé qu’une fois par paiement, pour la durée payée.
- 🔧 Le montant versé avec le solde du client lui est rendu, une seule fois, lorsque la facture est annulée ou supprimée.
- 🔧 Le reste d’une facture en partie payée avec le solde peut être réglé par PayPal Express.
- 🔧 Une facture payée n’est plus annulée lorsque le client quitte une page de paiement ou pendant le nettoyage automatique.
- 🔧 Payer une ancienne facture ne rouvre plus un service terminé.
- 🔧 Correction du PDF des factures : montants de 1 000 € et plus, et boutique sans adresse renseignée.
- 🔧 Correction du PDF des avoirs : textes en français, et montants hors taxes et TVA dont la somme correspond au montant saisi.
- 🔧 Une ligne de brouillon garde le prix saisi tant que sa période ne change pas.
- 🔧 Correction de la livraison d’un essai gratuit commandé avec une option payante.
- 🔧 Un module en échec sur un service n’empêche plus le traitement des services suivants par les tâches automatiques.
- 🔧 Le client ne voit que les durées de facturation qui ont un prix.
- 🔧 Correction de l’action en masse « Soustraire des jours ».
- 🔧 Correction du fonctionnement de hCaptcha, avec un message clair si le fournisseur ne répond pas.
- 🔧 Correction du changement de mode clair ou sombre de la boutique.

### Sécurité

- 🔒 Un paiement ne règle une facture que s’il correspond à son montant et à sa devise.
- 🔒 Le secret de webhook du compte Stripe est désormais obligatoire.
- 🔒 Débiter la carte enregistrée d’un client demande la permission « Voir les moyens de paiement ». Changer ou supprimer son moyen de paiement demande aussi « Gérer les clients ».
- 🔒 La livraison en masse demande la permission « Livrer les services » et ne livre que les services en attente. L’amélioration d’un service depuis l’administration demande « Gérer les services ».
- 🔒 Le serveur de courriel, l’adresse du site et les métadonnées techniques ne se modifient plus qu’avec un rôle administrateur.
- 🔒 Chaque code de double authentification n’est accepté qu’une seule fois.
- 🔒 Une option à curseur n’accepte que les valeurs prévues par son pas.
- 🔒 Le mot de passe choisi à la commande n’est plus réaffiché.
- 🔒 Les images envoyées par un client dans un ticket s’ouvrent par un lien.
- 🔒 Les noms et adresses des clients n’acceptent plus les chevrons.
- 🔒 Une nouvelle installation demande un code affiché sur le serveur par la commande `php artisan clientxcms:install-secret`.
