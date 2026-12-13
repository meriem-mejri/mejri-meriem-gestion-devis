# Documentation technique

Ce document s'adresse à la personne qui installe, modifie ou dépanne la solution. L'utilisation est décrite dans le [guide utilisateur](guide-utilisateur.md).

## 1. Vue d'ensemble

| Couche | Outil | Rôle |
|---|---|---|
| Gestion commerciale | Dynamics 365 Sales | Tables Quote, Order, Account et Product, calcul des totaux, création des commandes |
| Données | Dataverse | Stockage, colonnes ajoutées, rôles et sécurité des colonnes |
| Interface | Power Apps, application model-driven | Pages, vues, formulaire et tableau de bord |
| Automatisation | Power Automate | Soumission, approbation, notification et relance |

Le schéma d'architecture est dans le [README](../README.md#architecture-de-la-solution). Les diagrammes sont dans la [modélisation](modelisation.md).

## 2. Contenu de la solution

| Propriété | Valeur |
|---|---|
| Nom affiché | Gestion des devis - Validation des remises |
| Nom unique | `GestiondesdevisValidationdesremises` |
| Version exportée | 1.0.0.1, non managée |
| Éditeur | Projet ERP, préfixe `erp_` |
| Fichier | [GestiondesdevisValidationdesremises_1_0_0_1_demo.zip](../powerapps/GestiondesdevisValidationdesremises_1_0_0_1_demo.zip) |

| Composant | Nombre | Détail |
|---|---|---|
| Colonnes | 5 | Ajoutées à la table standard Quote |
| Formulaire | 1 | Formulaire principal Quote, avec la section Discount Approval |
| Vues | 4 | Une par étape du processus |
| Graphique et tableau de bord | 2 | Devis par statut d'approbation, Suivi des devis |
| Application et plan de site | 2 | Gestion des devis |
| Flux | 4 | F01 à F04 |
| Références de connexion | 4 | Dataverse, Approvals et deux références Outlook, dont une n'est pas utilisée |
| Rôles de sécurité | 2 | Commercial, Responsable commercial |
| Profil de sécurité des colonnes | 1 | Lecture des décisions - Gestion des devis |

Dataverse a aussi ajouté automatiquement cinq composants de recherche (`DVTableSearch`). Ils ne sont pas utilisés par le processus.

## 3. Données

Colonnes ajoutées à la table **Quote** :

| Nom affiché | Nom logique | Type | Écrite par |
|---|---|---|---|
| Statut d'approbation | `erp_statutdapprobation` | Choix | F01 et F04 |
| Remise soumise (%) | `erp_remisesoumise` | Décimal | F01 |
| Commentaire de décision | `erp_commentairededecision` | Texte multiligne | F01 |
| Soumettre à validation | `erp_soumettrevalidation` | Oui/Non | Commercial, puis F04 |
| Date d'envoi | `erp_dateenvoi` | Date | Commercial |

Les valeurs du statut vont de 789310000 à 789310005. Elles sont détaillées dans [nav/README.md](../nav/README.md#valeurs-du-statut-dapprobation).

Le **statut d'approbation** suit la décision interne. Il est différent du **statut du devis** (Draft, Active, Won, Closed), géré par Dynamics 365.

## 4. Flux

| Flux | Déclencheur | Résultat | Code d'erreur |
|---|---|---|---|
| [F04 - Soumission](../powerautomate/F04-soumission-devis.md) | Soumettre à validation = Oui | Statut Soumis | Aucun |
| [F01 - Approbation](../powerautomate/F01-approbation-remises.md) | Statut = Soumis | Décision et commentaire | `F01_ECHEC` |
| [F02 - Notification](../powerautomate/F02-notification-commercial.md) | Statut = Approuvé ou Refusé | E-mail au commercial | `F02_ECHEC` |
| [F03 - Relance](../powerautomate/F03-relance-quotidienne.md) | Tous les jours à 8 h 00 | E-mail de relance | `F03_ECHEC` |

Les flux ne s'appellent pas entre eux. Chacun réagit à une modification du devis dans Dataverse :

```mermaid
flowchart LR
    A["Soumettre à validation : Oui"] --> F04
    F04 -- "Soumis" --> F01
    F01 -- "Validation non requise" --> X["Devis prêt"]
    F01 -- "Approuvé ou Refusé" --> F02
    F02 --> E["E-mail au commercial"]
```

**Choix techniques**

- Les déclencheurs utilisent **Select columns** et **Filter rows**. Un flux ne démarre que si la colonne utile change et si la valeur correspond.
- F01 relit le devis après la réponse du responsable. La décision est ignorée si la remise a changé pendant l'attente.
- Dans F01, le seuil est enregistré dans la variable **varSeuilRemise**.
- Dans F01, F02 et F03, les actions métier sont dans une étendue **Try**. L'étendue **Catch** s'exécute si Try échoue ou expire.

## 5. Sécurité

| Élément | Commercial | Responsable commercial |
|---|---|---|
| Rôle copié | Salesperson | Sales Manager |
| Lire les devis | Ses devis | Tous les devis |
| Modifier les devis | Ses devis | Devis de son unité |
| Statut, commentaire et remise soumise | Lecture seule | Lecture seule |

La protection des décisions repose sur deux niveaux :

1. **Formulaire** : les champs sont en lecture seule à l'écran.
2. **Sécurité des colonnes** : Dataverse refuse la modification, même en dehors du formulaire.

Les flux écrivent dans ces colonnes avec la connexion d'un administrateur, à qui la sécurité des colonnes ne s'applique pas.

## 6. Installation

Les étapes d'import sont dans le [README](../README.md#installation-et-import). Après l'import, vérifier que :

- les adresses `demo@example.com` sont remplacées dans F01, F02 et F03 ;
- les quatre flux sont activés ;
- les rôles sont attribués aux utilisateurs ;
- le profil **Lecture des décisions - Gestion des devis** est associé à l'équipe des utilisateurs.

Sans ce profil, un utilisateur non administrateur ne peut pas lire le statut d'approbation.

## 7. Maintenance

| Besoin | Où intervenir |
|---|---|
| Changer le seuil de 10 % | F01, variable **varSeuilRemise** |
| Changer le responsable | F01, action d'approbation, champ **Assigned to** |
| Changer le délai de 5 jours | F03, variable **varDateLimite** |
| Changer l'heure de la relance | F03, déclencheur **Recurrence** |
| Changer le destinataire des alertes | F01, F02 et F03, e-mail de l'étendue **Catch** |
| Modifier les colonnes d'une vue | Solution, table Quote, **Views** |

## 8. Dépannage

| Problème | Vérification |
|---|---|
| Le devis reste à Brouillon après la soumission | Vérifier que F04 est activé. S'il est activé mais ne démarre pas, le désactiver puis le réactiver. |
| Le devis reste à Soumis | Consulter l'historique d'exécution de F01. |
| Le devis reste à En cours | Vérifier que le responsable a répondu et que la remise n'a pas changé. |
| Le commercial ne reçoit pas l'e-mail | Consulter l'historique de F02 et l'adresse du propriétaire du devis. |
| Un e-mail d'échec est reçu | Chercher l'exécution avec l'identifiant indiqué dans l'e-mail. |
| L'éditeur du tableau de bord est vide | Utiliser Firefox au lieu de Chrome. |

## 9. Limites et évolutions possibles

| Limite | Évolution possible |
|---|---|
| Un commercial peut activer un devis non validé ou modifier la remise après l'approbation. Le respect de cette règle dépend de l'utilisateur. | Ajouter un contrôle dans Dataverse avant l'activation et verrouiller la remise après la soumission. |
| Si la remise change pendant l'attente, le devis reste En cours. | Remettre automatiquement le devis à Brouillon et prévenir le commercial. |
| Une exécution de flux ne peut pas attendre une réponse plus de 30 jours. | Relancer le responsable avant cette limite. |
| F04 n'a pas de gestion des erreurs avec Try et Catch. | Reprendre la structure de F01. |
| L'adresse du responsable est saisie dans F01. | Utiliser le responsable du commercial ou une variable d'environnement. |
| Les rôles n'ont pas été testés avec un second compte. | Ajouter un utilisateur de test par rôle. |
