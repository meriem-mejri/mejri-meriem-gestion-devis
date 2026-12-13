# Cahier des charges

## 1. Objet

Réaliser une solution de gestion des devis avec validation des remises, basée sur **Dynamics 365 Sales**, **Dataverse**, **Power Apps** et **Power Automate**. Le besoin est décrit dans l'[analyse des besoins](analyse-des-besoins.md).

## 2. Périmètre

**Inclus**

- Création et suivi des devis
- Validation des remises supérieures à 10 %
- Notification du commercial
- Relance des devis sans réponse
- Transformation du devis accepté en commande

**Exclu**

- Facturation et paiement
- Gestion du stock et livraison
- Accès direct du client à l'application
- Connexion à Microsoft Dynamics NAV ([justification](../nav/README.md))

## 3. Exigences fonctionnelles

| N° | Exigence | Outil | État |
|---|---|---|---|
| EF1 | Créer, consulter, modifier et supprimer un devis | Dynamics 365 Sales, Power Apps | Terminé |
| EF2 | Soumettre un devis à validation | Formulaire de devis, F04 | Terminé |
| EF3 | Comparer la remise au seuil de 10 % | F01 | Terminé |
| EF4 | Approuver ou refuser une remise avec un commentaire | F01, Approvals | Terminé |
| EF5 | Enregistrer la décision sur le devis | F01, Dataverse | Terminé |
| EF6 | Informer le commercial de la décision | F02 | Terminé |
| EF7 | Relancer les devis sans réponse après 5 jours | F03 | Terminé |
| EF8 | Transformer un devis accepté en commande | Dynamics 365 Sales | Terminé, fonction standard testée |
| EF9 | Adapter l'affichage et les droits au rôle de l'utilisateur | Power Apps, Dataverse | Droits configurés, non testés avec un second compte |
| EF10 | Empêcher le commercial de modifier lui-même la décision | Dataverse, sécurité des colonnes | Configuré, non testé avec un second compte |

## 4. Exigences techniques

| N° | Exigence | État |
|---|---|---|
| ET1 | Regrouper les composants dans une solution Power Platform | Terminé |
| ET2 | Proposer une application model-driven d'au moins 4 écrans, utilisable sur mobile ou tablette | Terminé, affichage mobile testé |
| ET3 | Réaliser au moins trois flux : approbation, notification et flux planifié | Terminé, avec un quatrième flux de soumission |
| ET4 | Gérer les erreurs des flux avec Try, Catch et **Run after** | Terminé pour F01, F02 et F03 |
| ET5 | Utiliser des conditions, des boucles et des variables | Terminé |
| ET6 | Définir des rôles de sécurité distincts | Terminé |
| ET7 | Versionner le projet sur GitHub et le suivre dans un Kanban | En cours |

## 5. Contraintes

- Les données utilisées sont fictives.
- L'environnement ne contient qu'un seul utilisateur. Les acteurs sont simulés avec des adresses de test.
- L'environnement **Sales Trial** est un essai de 30 jours. La solution doit être exportée avant son expiration.
- Les flux utilisent le connecteur Dataverse, qui nécessite une licence Premium ou un essai.
- Le projet doit être terminé le **14 décembre 2026**. La soutenance a lieu le **15 décembre 2026**.

## 6. Critères d'acceptation

| N° | Scénario | Résultat attendu | État |
|---|---|---|---|
| CA1 | Soumettre un devis avec 10 % de remise | Validation non requise, sans demande d'approbation | Vérifié |
| CA2 | Soumettre un devis avec 15 % de remise, puis approuver | Statut Approuvé et commentaire enregistré | Vérifié |
| CA3 | Soumettre un devis avec 15 % de remise, puis refuser | Statut Refusé et commentaire enregistré | Vérifié |
| CA4 | Provoquer une erreur dans F01 | E-mail d'alerte reçu et exécution au statut Failed | Vérifié |
| CA5 | Approuver ou refuser un devis | Le commercial reçoit un e-mail avec la décision | Vérifié |
| CA6 | Laisser un devis envoyé sans réponse pendant 5 jours | Une relance est envoyée | Vérifié |
| CA7 | Se connecter avec chaque rôle | Les droits et l'affichage correspondent au rôle | Configuration vérifiée, connexion avec chaque rôle non testée |
| CA8 | Accepter un devis | Une commande est créée | Vérifié |

## 7. Livrables

- Dépôt GitHub à jour et Kanban
- Solution Power Platform exportée
- Guide utilisateur et documentation technique
- Rapport en PDF et support de présentation
- Démonstration du processus complet
