# Tests et jeu de données

Les tests ont été réalisés manuellement dans l'environnement **Sales Trial**, du 10 au 13 décembre 2026. Toutes les données sont fictives.

## 1. Jeu de données

**Client** : Atlas Démo Informatique

Chaque devis contient la même ligne : **10 ordinateurs portables à 1 000 TND**, soit 10 000 TND avant remise. Seule la remise change, ce qui permet de comparer les résultats.

| Devis | Remise | Total | Ce qu'il permet de tester | État final |
|---|---|---|---|---|
| Devis démo - 10 ordinateurs | 15 % | 8 500 TND | Approbation, puis relance après 5 jours | Approuvé, devis actif |
| Devis test - Refus 15 % | 15 % | 8 500 TND | Refus, puis nouvelle soumission | Refusé, devis brouillon |
| Devis test - Seuil 10 % | 10 % | 9 000 TND | Valeur limite du seuil | Validation non requise, devis actif |
| Devis test - Commande | 12 % | 8 800 TND | Processus complet jusqu'à la commande | Approuvé, devis gagné |

Le devis **Devis test - Application**, créé pour tester la suppression, n'existe plus.

## 2. Processus complet

Scénario réalisé avec **Devis test - Commande** :

| Étape | Résultat | Preuve |
|---|---|---|
| 1. Le commercial soumet le devis avec 12 % de remise | Submit for approval à Yes | [capture](captures/phase-8/05-soumission-devis.png) |
| 2. F04 passe le devis au statut Soumis | Exécution réussie | [capture](captures/phase-8/06-execution-f04.png) |
| 3. F01 demande l'approbation | Statut En cours, remise soumise de 12 % | [capture](captures/phase-8/07-devis-en-cours.png) |
| 4. Le responsable approuve | Statut Approuvé et commentaire enregistré | [capture](captures/phase-8/08-devis-approuve.png) |
| 5. Le commercial envoie le devis | Date d'envoi enregistrée, devis actif | [capture](captures/phase-9/01-devis-active.png) |
| 6. Le client accepte | Fenêtre Create Order, raison Won | [capture](captures/phase-9/02-creation-commande.png) |
| 7. La commande est créée | Commande de 8 800 TND liée au devis | [capture](captures/phase-9/03-commande-creee.png) |

## 3. Tests fonctionnels

| N° | Test | Résultat attendu | Résultat | Preuve |
|---|---|---|---|---|
| T1 | Remise de 10 % exactement | Validation non requise, aucune demande | Réussi | [capture](captures/phase-3/08-sales-hub-validation-non-requise.png) |
| T2 | Remise de 15 %, approuvée | Statut Approuvé et commentaire | Réussi | [capture](captures/phase-3/05-sales-hub-devis-approuve.png) |
| T3 | Remise de 15 %, refusée | Statut Refusé et commentaire | Réussi | [capture](captures/phase-3/06-sales-hub-devis-refuse.png) |
| T4 | Notification d'une approbation | E-mail d'approbation reçu | Réussi | [capture](captures/phase-5/04-email-approuve.png) |
| T5 | Notification d'un refus | E-mail de refus reçu | Réussi | [capture](captures/phase-5/06-email-refuse.png) |
| T6 | Devis actif envoyé depuis 6 jours | Un e-mail de relance reçu | Réussi | [capture](captures/phase-6/07-email-relance.png) |
| T7 | Devis actif envoyé le jour même | Aucune relance | Réussi | [capture](captures/phase-6/06-execution-relance.png) |
| T8 | Création d'un devis dans l'application | Devis enregistré au statut Brouillon | Réussi | [capture](captures/phase-7/08-creation-devis.png) |
| T9 | Modification d'un devis | Nouveau nom enregistré | Réussi | [capture](captures/phase-7/09-modification-devis.png) |
| T10 | Suppression d'un devis | Seul ce devis est supprimé | Réussi | [capture](captures/phase-7/10-suppression-devis.png) |
| T11 | Nouvelle soumission d'un devis refusé | Nouvelle demande et nouvelle décision | Réussi | [capture](captures/phase-8/13-nouvelle-soumission.png) |
| T12 | Transformation d'un devis en commande | Commande créée avec le même total | Réussi | [capture](captures/phase-9/03-commande-creee.png) |
| T13 | Affichage sur mobile, dans l'application Power Apps | Menu, tableau de bord et devis lisibles | Réussi | [menu](captures/phase-9/08-mobile-menu.jpeg), [tableau de bord](captures/phase-9/05-mobile-tableau-de-bord.jpeg), [devis](captures/phase-9/06-mobile-devis.jpeg) |

La relance F03 s'est aussi exécutée seule le 13 décembre 2026 à 8 h 00, sans lancement manuel.

## 4. Tests d'échec

Une erreur a été provoquée volontairement dans chaque flux, puis corrigée.

| Flux | Erreur provoquée | Résultat | Preuve |
|---|---|---|---|
| F01 | Identifiant de devis invalide | Catch exécuté, e-mail reçu, statut Failed | [capture](captures/phase-4/05-execution-echec-catch.png) |
| F02 | Identifiant du commercial invalide | Catch exécuté, e-mail reçu, statut Failed | [capture](captures/phase-5/07-execution-echec-catch.png) |
| F03 | Identifiant du commercial invalide | Catch exécuté, e-mail reçu, statut Failed | [capture](captures/phase-6/08-execution-echec-catch.png) |

## 5. Limites

- L'environnement ne contient qu'un seul utilisateur, qui est administrateur. Les droits de chaque rôle ont été vérifiés dans la configuration, mais pas avec un second compte.
- La solution exportée n'a pas été importée dans un autre environnement.
- F04 n'a pas de gestion des erreurs avec Try et Catch. Aucun test d'échec n'a donc été réalisé sur ce flux.
