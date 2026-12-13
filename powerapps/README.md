# Power Apps

## Application Gestion des devis

Application **model-driven** créée dans la solution **Gestion des devis - Validation des remises**. Elle affiche les données de Dataverse et complète les flux Power Automate.

| Page | Table ou composant | Utilité |
|---|---|---|
| **Tableau de bord** | Tableau de bord Suivi des devis | Voir la répartition des devis et ceux qui attendent une décision |
| **Devis** | Quote | Créer, consulter, modifier et supprimer les devis |
| **Commandes** | Order | Consulter les commandes issues des devis acceptés |
| **Clients** | Account | Gérer les clients |
| **Produits** | Product | Consulter les produits proposés dans les devis |

## Vues de la table Quote

Chaque vue filtre les devis sur la colonne **Statut d'approbation**. Les six statuts sont couverts et un devis n'apparaît que dans une seule vue.

| Vue | Statuts affichés |
|---|---|
| Devis en préparation | Brouillon |
| Devis en attente de validation | Soumis, En cours |
| Devis validés | Approuvé, Validation non requise |
| Devis refusés | Refusé |

## Tableau de bord Suivi des devis

C'est l'état utile au métier. Il contient :

- le graphique **Devis par statut d'approbation**, qui compte les devis de chaque statut ;
- les listes **Devis en attente de validation**, **Devis refusés** et **Devis validés**.

![Tableau de bord Suivi des devis](../docs/captures/phase-7/07-tableau-de-bord.png)

## État actuel

- L'application est publiée. La création, la modification et la suppression d'un devis ont été testées.
- La section **Discount Approval** est publiée sur le formulaire principal du devis.
- L'affichage selon le rôle, le test sur mobile et l'export de la solution (`.zip`) restent à réaliser.

## Modifier le tableau de bord

L'éditeur classique des tableaux de bord n'affichait pas les composants dans Chrome 158. Il a fonctionné dans Firefox.

## Captures

- [Concepteur de l'application](../docs/captures/phase-7/01-concepteur-application.png)
- [Vues de la table Quote](../docs/captures/phase-7/05-liste-des-vues.png)
- [Éditeur de formulaire](../docs/captures/phase-2/04-formulaire-quote-champs-approbation.png)
- [Formulaire publié](../docs/captures/phase-2/05-sales-hub-devis-champs-approbation.png)
