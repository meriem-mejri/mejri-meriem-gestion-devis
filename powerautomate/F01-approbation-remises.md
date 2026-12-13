# F01 - Approbation des remises de devis

## Objectif

Demander l'accord du responsable commercial lorsqu'un devis soumis contient une remise supérieure à 10 %.

## Déclencheur

Connecteur **Microsoft Dataverse**, déclencheur **When a row is added, modified or deleted** :

| Paramètre | Valeur |
|---|---|
| Change type | Modified |
| Table name | Quotes |
| Scope | Organization |
| Select columns | `erp_statutdapprobation` |
| Filter rows | `erp_statutdapprobation eq 789310001` (Soumis) |

Le statut Soumis est enregistré par le flux [F04 - Soumission du devis](F04-soumission-devis.md), à la demande du commercial.

Grâce à ce filtre, le flux ne réagit pas à ses propres mises à jour du statut.

## Déroulement

```mermaid
flowchart TD
    A["Devis au statut Soumis"] --> V["Initialiser varSeuilRemise = 10"]
    V --> L["Lire le devis"]
    L --> S{"Toujours Soumis ?"}
    S -- Non --> X["Fin"]
    S -- Oui --> T{"Remise > varSeuilRemise ?"}
    T -- Non --> N["Statut : Validation non requise"]
    T -- Oui --> E["Statut : En cours<br/>Copie de la remise soumise"]
    E --> P["Demande d'approbation"]
    P --> R["Relire le devis"]
    R --> K{"Toujours En cours<br/>et remise inchangée ?"}
    K -- Non --> X
    K -- Oui --> D{"Décision"}
    D -- Approuver --> OK["Statut : Approuvé<br/>+ commentaire"]
    D -- Refuser --> KO["Statut : Refusé<br/>+ commentaire"]
```

Le devis est relu après la réponse pour éviter d'approuver une remise modifiée pendant l'attente.

## Gestion des erreurs

- L'étendue **Try** regroupe les actions métier.
- L'étendue **Catch** s'exécute seulement si Try échoue ou expire (**Run after** : *has failed*, *has timed out*).
- Catch envoie un e-mail avec l'identifiant de l'exécution, puis termine le flux au statut **Failed** (code `F01_ECHEC`).

## Tests réalisés

| Cas | Résultat obtenu | Preuve |
|---|---|---|
| Remise de 15 %, approuvée | Statut Approuvé, commentaire enregistré | [capture](../docs/captures/phase-3/05-sales-hub-devis-approuve.png) |
| Remise de 15 %, refusée | Statut Refusé, commentaire enregistré | [capture](../docs/captures/phase-3/06-sales-hub-devis-refuse.png) |
| Remise de 10 % exactement | Validation non requise, aucune demande envoyée | [capture](../docs/captures/phase-3/08-sales-hub-validation-non-requise.png) |
| Identifiant de devis invalide | Catch exécuté, e-mail reçu, statut Failed | [capture](../docs/captures/phase-4/05-execution-echec-catch.png) |
| Nouveau test après correction | Try réussi, Catch ignoré | [capture](../docs/captures/phase-4/07-retest-apres-correction.png) |
