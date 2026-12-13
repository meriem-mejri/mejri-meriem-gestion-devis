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
- Les rôles **Commercial - Gestion des devis** et **Responsable commercial - Gestion des devis** sont créés. Le premier limite l'accès aux devis de l'utilisateur, le second permet de lire tous les devis. L'application est partagée avec ces deux rôles.
- **Approval Status**, **Submitted Discount (%)** et **Approval Comments** sont en lecture seule sur le formulaire. Le commercial utilise **Submit for approval** pour soumettre son devis.
- L'application a été testée sur téléphone, dans l'application mobile **Power Apps**. L'environnement étant un essai, il faut activer **Show non-production apps** dans les paramètres pour la voir.
- Les rôles n'ont pas été testés avec un second compte.

## Solution exportée

Le fichier [GestiondesdevisValidationdesremises_1_0_0_1_demo.zip](GestiondesdevisValidationdesremises_1_0_0_1_demo.zip) contient la version **1.0.0.1** de la solution, au format **non managé**. Ce format permet de modifier les composants après l'import.

Les adresses e-mail de test ont été remplacées par `demo@example.com` dans F01, F02 et F03. Les étapes d'import sont décrites dans le [README principal](../README.md#installation-et-import).

## Modifier le tableau de bord

L'éditeur classique des tableaux de bord n'affichait pas les composants dans Chrome 158. Il a fonctionné dans Firefox.

## Captures

- [Concepteur de l'application](../docs/captures/phase-7/01-concepteur-application.png)
- [Vues de la table Quote](../docs/captures/phase-7/05-liste-des-vues.png)
- [Éditeur de formulaire](../docs/captures/phase-2/04-formulaire-quote-champs-approbation.png)
- [Formulaire publié](../docs/captures/phase-2/05-sales-hub-devis-champs-approbation.png)
