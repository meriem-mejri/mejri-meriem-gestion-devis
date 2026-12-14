# Tableau de bord Power BI – Gestion des devis (bonus)

Fichier : `Tableau-de-bord-devis.pbix` (Power BI Desktop, mode Import).

## Source de données
Connecteur natif **Dataverse** (point de terminaison TDS) sur l'environnement *Sales Trial* de Dynamics 365 Sales.

| Table Power BI | Table Dataverse | Description |
|---|---|---|
| Devis | `quote` | Devis avec la remise soumise (`erp_remisesoumise`), le statut d'approbation (`erp_statutdapprobation`) et la date d'envoi (`erp_dateenvoi`). Colonne calculée Power Query **Tranche de remise** (seuil 10 %). |
| Commandes | `salesorder` | Commandes créées à partir des devis acceptés. |
| Clients | `account` | Comptes clients liés aux devis. |

Relations : `Clients[accountid]` 1→* `Devis[customerid]` ; `Devis[Quote]` 1→* `Commandes[quoteid]`.

## Mesures DAX
Voir [`mesures.tmdl`](mesures.tmdl) (script TMDL appliqué dans la vue TMDL de Power BI Desktop, descriptions incluses).

| Mesure | Description |
|---|---|
| Nombre de devis | Nombre total de devis selon les filtres appliqués. |
| Montant total des devis (TND) | Somme des montants totaux des devis, en dinars tunisiens. |
| Remise moyenne (%) | Moyenne des pourcentages de remise soumis sur les devis. |
| Devis en attente d'approbation | Devis au statut Soumis ou En cours, en attente du responsable commercial. |
| Taux d'approbation | Part des devis approuvés parmi les devis ayant reçu une décision. |
| Nombre de commandes | Nombre de commandes générées à partir des devis. |
| Taux de conversion devis-commande | Rapport entre le nombre de commandes et le nombre de devis. |
| Montant des commandes (TND) | Somme des montants des commandes, en dinars tunisiens. |

## Page « Tableau de bord - Gestion des devis et validation des remises »
- 6 indicateurs clés (nombre de devis, montant total, remise moyenne, taux d'approbation, taux de conversion, devis en attente)
- Anneau : répartition des devis par statut d'approbation
- Histogramme : devis selon la règle de remise (seuil 10 %)
- Barres : montant des devis par client
- Table : détail des devis (remise, statut, montant, état)

![Tableau de bord](captures/01-tableau-de-bord.jpg)
![Modèle](captures/02-modele-relations.jpg)

## Ouvrir / actualiser
1. Ouvrir le `.pbix` dans Power BI Desktop.
2. Accueil > **Actualiser** puis se connecter avec un compte ayant accès à l'environnement Dataverse.
3. Démonstration : approuver un devis dans l'application « Gestion des devis », puis actualiser : l'anneau et les indicateurs se mettent à jour.
