# Dynamics 365 et Dataverse à la place de NAV

Le sujet prévoyait Microsoft Dynamics NAV. L'enseignant a précisé que NAV n'est pas nécessaire et que **Dynamics 365 et Dataverse** suffisent. Ce dossier explique comment les exigences prévues pour NAV sont couvertes.

| Exigence prévue pour NAV | Équivalent dans ce projet | État |
|---|---|---|
| Données de base | Compte client fictif et devis de test dans Sales Hub | Terminé |
| Journaux | Non utilisés : le processus s'arrête à la commande et ne produit pas d'écriture comptable | Hors périmètre |
| Séries de numéros | Numérotation automatique des devis (`QUO-…`) et des commandes (`ORD-…`) | Standard |
| Configuration | Solution **Gestion des devis - Validation des remises** | Terminé |
| Objets personnalisés | Cinq colonnes ajoutées à la table Quote, formulaire modifié, quatre vues, application model-driven | Terminé |
| Rôles et permissions | Deux rôles de sécurité Dataverse et un profil de sécurité des colonnes | Configuré |
| Web Services (OData ou SOAP) | Connecteur Microsoft Dataverse, utilisé par Power Automate | Terminé |
| État (Report) | Tableau de bord **Suivi des devis** : graphique des devis par statut et listes de suivi | Terminé |

## Colonnes ajoutées à la table Quote

| Colonne | Type | Rôle |
|---|---|---|
| Statut d'approbation (`erp_statutdapprobation`) | Choix | Suit la validation interne de la remise |
| Commentaire de décision | Texte multiligne | Enregistre le commentaire du responsable |
| Remise soumise (%) | Décimal, de 0 à 100 | Conserve le taux au moment de la soumission |
| Date d'envoi (`erp_dateenvoi`) | Date | Sert à calculer le délai de relance |
| Soumettre à validation (`erp_soumettrevalidation`) | Oui/Non, Non par défaut | Permet au commercial de demander la validation |

## Valeurs du statut d'approbation

| Valeur | Libellé |
|---|---|
| 789310000 | Brouillon (par défaut) |
| 789310001 | Soumis |
| 789310002 | En cours |
| 789310003 | Approuvé |
| 789310004 | Refusé |
| 789310005 | Validation non requise |
