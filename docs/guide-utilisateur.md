# Guide utilisateur

Ce guide s'adresse au **commercial** et au **responsable commercial** qui utilisent l'application **Gestion des devis**. Les boutons et les champs sont en anglais, comme dans l'environnement de démonstration.

## Sommaire

- [1. Ouvrir l'application](#1-ouvrir-lapplication)
- [2. Commercial : créer un devis](#2-commercial--créer-un-devis)
- [3. Commercial : soumettre le devis](#3-commercial--soumettre-le-devis)
- [4. Responsable : approuver ou refuser](#4-responsable--approuver-ou-refuser)
- [5. Commercial : corriger un devis refusé](#5-commercial--corriger-un-devis-refusé)
- [6. Commercial : envoyer le devis au client](#6-commercial--envoyer-le-devis-au-client)
- [7. Commercial : créer la commande](#7-commercial--créer-la-commande)
- [8. Suivre les devis](#8-suivre-les-devis)
- [9. Utiliser l'application sur téléphone](#9-utiliser-lapplication-sur-téléphone)
- [10. Comprendre les statuts](#10-comprendre-les-statuts)
- [11. Questions fréquentes](#11-questions-fréquentes)

## 1. Ouvrir l'application

1. Se connecter à [Power Apps](https://make.powerapps.com) avec son compte professionnel.
2. Vérifier en haut à droite que l'environnement est **Sales Trial**.
3. Ouvrir **Apps**, puis **Gestion des devis**.

Le menu de gauche contient cinq pages : **Tableau de bord**, **Devis**, **Commandes**, **Clients** et **Produits**.

![Liste des devis dans l'application](captures/phase-7/02-ecran-devis.png)

## 2. Commercial : créer un devis

1. Ouvrir **Devis**, puis cliquer sur **New**.
2. Remplir le nom (**Name**), le client (**Potential Customer**) et la devise (**Currency**), puis cliquer sur **Save**.
3. Dans la zone **Products**, ajouter les produits avec leur quantité et leur prix.
4. Saisir la remise dans **(-) Discount (%)**, puis cliquer sur **Save**.

Le total est calculé automatiquement. Le statut d'approbation du nouveau devis est **Brouillon**.

![Création d'un devis](captures/phase-7/08-creation-devis.png)

## 3. Commercial : soumettre le devis

1. Vérifier la remise et les produits.
2. Dans la section **Discount Approval**, choisir **Yes** dans **Submit for approval**.
3. Cliquer sur **Save**.
4. Après quelques instants, cliquer sur **Refresh**.

| Remise | Résultat |
|---|---|
| 10 % ou moins | Le statut devient **Validation non requise**. Le devis peut être envoyé. |
| Plus de 10 % | Le statut devient **En cours**. Le responsable reçoit une demande. |

Les champs **Approval Status**, **Submitted Discount (%)** et **Approval Comments** sont en lecture seule. Ils sont remplis automatiquement.

> Ne pas modifier la remise pendant que le devis est **En cours**. Si la remise change, la décision du responsable n'est pas enregistrée.

![Soumission d'un devis](captures/phase-8/05-soumission-devis.png)

## 4. Responsable : approuver ou refuser

La demande arrive par e-mail et dans la page **Approvals** de Power Automate. Elle indique le nom du devis et la remise demandée.

1. Ouvrir la demande.
2. Choisir **Approve** pour accepter ou **Reject** pour refuser.
3. Ajouter un commentaire qui explique la décision.
4. Confirmer la réponse.

Le statut du devis devient **Approuvé** ou **Refusé**. Le commercial reçoit un e-mail avec la décision et le commentaire.

![Refus d'une remise avec un commentaire](captures/phase-3/06a-reponse-refus-15.png)

## 5. Commercial : corriger un devis refusé

1. Ouvrir le devis et lire **Approval Comments**.
2. Corriger la remise ou les produits.
3. Choisir de nouveau **Yes** dans **Submit for approval**, puis cliquer sur **Save**.

Une nouvelle demande est créée si la remise dépasse encore 10 %.

![Devis refusé après une nouvelle soumission](captures/phase-8/13-nouvelle-soumission.png)

## 6. Commercial : envoyer le devis au client

Le devis doit être au statut **Approuvé** ou **Validation non requise**.

1. Saisir la date du jour dans **Sent Date**, puis cliquer sur **Save**.
2. Cliquer sur **Activate Quote**. Le devis passe en lecture seule.
3. Envoyer le devis au client. Le bouton **Export to PDF** permet de produire le document.

Si le client n'a pas répondu après 5 jours, le commercial reçoit un e-mail de relance chaque matin à 8 h. La relance s'arrête lorsque la commande est créée ou que le devis est fermé.

![Devis activé avec sa date d'envoi](captures/phase-9/01-devis-active.png)

## 7. Commercial : créer la commande

1. Ouvrir le devis accepté par le client.
2. Cliquer sur **Create Order**.
3. Vérifier la raison **Won** et la date, puis cliquer sur **OK**.

La commande reprend le client, les produits et la remise. Elle est disponible dans la page **Commandes**.

![Commande créée à partir du devis](captures/phase-9/03-commande-creee.png)

Si le client refuse, cliquer sur **Close Quote** pour fermer le devis.

## 8. Suivre les devis

Le **Tableau de bord** affiche le nombre de devis par statut, puis les devis en attente, refusés et validés.

![Tableau de bord Suivi des devis](captures/phase-7/07-tableau-de-bord.png)

Dans la page **Devis**, cliquer sur le nom de la vue pour en choisir une autre :

| Vue | Utilité |
|---|---|
| Devis en préparation | Devis à terminer ou à soumettre |
| Devis en attente de validation | Devis qui attendent une décision |
| Devis refusés | Devis à corriger |
| Devis validés | Devis qui peuvent être envoyés au client |

Le commercial voit ses propres devis. Le responsable voit tous les devis.

## 9. Utiliser l'application sur téléphone

1. Installer l'application **Power Apps** de Microsoft et se connecter.
2. Dans les paramètres, activer **Show non-production apps**, car **Sales Trial** est un environnement d'essai.
3. Actualiser la liste, puis ouvrir **Gestion des devis**.

<img src="captures/phase-9/05-mobile-tableau-de-bord.jpeg" alt="Tableau de bord sur téléphone" width="260"> <img src="captures/phase-9/06-mobile-devis.jpeg" alt="Devis sur téléphone" width="260">

## 10. Comprendre les statuts

| Statut | Signification | Action suivante |
|---|---|---|
| **Brouillon** | Le devis est en préparation | Le commercial le soumet |
| **Soumis** | La demande vient d'être envoyée | Attendre quelques instants |
| **En cours** | Le responsable doit répondre | Attendre la décision |
| **Approuvé** | La remise est acceptée | Envoyer le devis au client |
| **Refusé** | La remise est refusée | Corriger et soumettre de nouveau |
| **Validation non requise** | La remise ne dépasse pas 10 % | Envoyer le devis au client |

## 11. Questions fréquentes

**Le statut ne change pas après la soumission.** Attendre une minute, puis cliquer sur **Refresh**. Vérifier que le devis est enregistré et que son statut est **Brouillon** ou **Refusé**. Si rien ne change, prévenir l'administrateur.

**Je ne peux pas modifier le statut d'approbation.** C'est normal. Seule la réponse du responsable peut le changer.

**J'ai modifié la remise pendant l'attente et le devis reste En cours.** La décision n'a pas été enregistrée, car elle concernait l'ancien taux. Prévenir l'administrateur.

**Je reçois une relance pour un devis déjà accepté.** Créer la commande avec **Create Order** pour arrêter les relances.
