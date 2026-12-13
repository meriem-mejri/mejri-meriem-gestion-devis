# F04 - Soumission du devis

## Objectif

Permettre au commercial de soumettre son devis sans lui donner le droit de modifier le statut d'approbation.

## Pourquoi ce flux

Au départ, le commercial choisissait lui-même **Soumis** dans la liste des statuts. Il pouvait donc aussi choisir **Approuvé**. Le statut est maintenant protégé, et le commercial utilise la colonne **Soumettre à validation** (**Submit for approval** sur le formulaire). Le flux change le statut à sa place.

## Déclencheur

Connecteur **Microsoft Dataverse**, déclencheur **When a row is added, modified or deleted** :

| Paramètre | Valeur |
|---|---|
| Change type | Added or Modified |
| Table name | Quotes |
| Scope | Organization |
| Select columns | `erp_soumettrevalidation` |
| Filter rows | `erp_soumettrevalidation eq true and (erp_statutdapprobation eq 789310000 or erp_statutdapprobation eq 789310004)` |

Seuls les devis au statut **Brouillon** ou **Refusé** peuvent être soumis. Un devis déjà en cours ou approuvé est ignoré.

## Déroulement

```mermaid
flowchart TD
    A["Le commercial choisit Submit for approval : Yes"] --> S{"Statut Brouillon ou Refusé ?"}
    S -- Non --> X["Le flux ne démarre pas"]
    S -- Oui --> U["Update a row<br/>Statut : Soumis<br/>Soumettre à validation : Non"]
    U --> F["F01 démarre"]
```

La colonne est remise à **Non** pour permettre une nouvelle soumission après un refus.

## Protection de la décision

Les colonnes **Statut d'approbation**, **Commentaire de décision** et **Remise soumise (%)** sont protégées par la sécurité au niveau des colonnes. Le profil **Lecture des décisions - Gestion des devis** autorise leur lecture et interdit leur création et leur modification. Les flux peuvent les modifier, car ils utilisent la connexion d'un administrateur, à qui cette protection ne s'applique pas.

## Limites

- Le flux contient une seule action et n'a pas d'étendue Try et Catch. En cas d'échec, le devis garde son statut et l'erreur est visible dans l'historique des exécutions.
- L'environnement ne contient qu'un administrateur. La protection n'a pas été testée avec un compte commercial.

## Tests réalisés

| Cas | Résultat obtenu | Preuve |
|---|---|---|
| Brouillon avec 12 % de remise, soumis par la case | Statut Soumis, case remise à Non, puis En cours grâce à F01 | [soumission](../docs/captures/phase-8/05-soumission-devis.png), [exécution](../docs/captures/phase-8/06-execution-f04.png), [devis](../docs/captures/phase-8/07-devis-en-cours.png) |
| Approbation de ce devis | Statut Approuvé et commentaire enregistré | [capture](../docs/captures/phase-8/08-devis-approuve.png) |
| Nouvelle soumission d'un devis refusé, avec la protection des colonnes active | Nouvelle décision et nouveau commentaire enregistrés par les flux | [capture](../docs/captures/phase-8/13-nouvelle-soumission.png) |
