---
slug: nouvelle-version-2.17.2
title: Nouvelle version 2.17.2
authors: [martindev]
tags: [release, vat, billing, security, v2.17.2]
---
# v2.17.2

Nous sommes heureux de vous annoncer la sortie de la version **2.17.2** de ClientXCMS !

![Version 2.17.2](/img/blog/versions/v2.17.2.png)

<!-- truncate -->

### Ajouts

- ➕ Ajout d’un mode de TVA selon le pays de l’entreprise : un client professionnel ou une association est facturé au taux de TVA du pays de son entreprise, à défaut celui de son compte.
- ➕ Ajout de la vérification des numéros de TVA intracommunautaire auprès du service VIES de la Commission européenne, désactivable dans les paramètres de facturation.
- ➕ Le pays de l’entreprise est renseigné automatiquement depuis le numéro de TVA confirmé par VIES, avec une saisie manuelle réservée à l’équipe sur la fiche client.
- ➕ Affichage du taux de TVA appliqué dans le profil fiscal du client.
- ➕ Ajout d’un champ dans les paramètres de sécurité pour définir le lien des conditions générales d’utilisation à l’inscription : une case à cocher obligatoire avec ce lien s’affiche alors sur le formulaire d’inscription.
- ➕ Ajout de la langue bulgare.

### Modifications

- 🔄 La TVA est désormais calculée à partir du client de la facture et non plus de l’utilisateur connecté : les renouvellements automatiques et les factures modifiées par l’équipe utilisent le bon taux.
- 🔄 Le profil fiscal et les taux de TVA Stripe utilisent le pays de TVA retenu.
- 🔄 Le pays par défaut de la TVA n’est plus obligatoire que pour le mode à taux fixe.

### Corrections

- 🔧 Correction de l’affichage du pays de TVA par défaut dans les paramètres de facturation, qui ne reflétait pas la valeur enregistrée.
- 🔧 Correction du prix TTC des articles en période d’essai gratuite, qui enregistrait le montant de la TVA à la place du prix.

### Sécurité

- 🔒 Seul un numéro de TVA confirmé par VIES peut déterminer le pays de l’entreprise : un préfixe inventé ne permet plus d’obtenir un taux de TVA plus bas.
- 🔒 Le mode de TVA n’accepte plus que les valeurs prévues.
- 🔒 Le lien des conditions générales d’utilisation n’accepte que des adresses http ou https.
