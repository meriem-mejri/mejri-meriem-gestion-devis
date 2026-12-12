# F02 - Notification du commercial

## Objectif

Informer le commercial par e-mail dès que le responsable a approuvé ou refusé la remise.

## Déclencheur

Connecteur **Microsoft Dataverse**, déclencheur **When a row is added, modified or deleted** :

| Paramètre | Valeur |
|---|---|
| Change type | Modified |
| Table name | Quotes |
| Scope | Organization |
| Select columns | `erp_statutdapprobation` |
| Filter rows | `erp_statutdapprobation eq 789310003 or erp_statutdapprobation eq 789310004` |

Le flux démarre seulement lorsque le statut devient **Approuvé** (789310003) ou **Refusé** (789310004).

## Déroulement

```mermaid
flowchart TD
    A["Devis Approuvé ou Refusé"] --> V["Initialiser varMessage"]
    V --> L["LireDevis"]
    L --> C["LireCommercial<br/>Propriétaire du devis"]
    C --> D{"Statut = Approuvé ?"}
    D -- Oui --> M1["varMessage : remise approuvée"]
    D -- Non --> M2["varMessage : remise refusée"]
    M1 --> E["Envoyer l'e-mail au commercial"]
    M2 --> E
```

Le destinataire est lu dans la table **Users** à partir du propriétaire du devis. Chaque commercial reçoit donc les décisions sur ses propres devis.

L'e-mail contient le message, la remise soumise et le commentaire du responsable.

## Gestion des erreurs

- L'étendue **Try** regroupe la lecture des données, la condition et l'envoi de l'e-mail.
- L'étendue **Catch** s'exécute seulement si Try échoue ou expire (**Run after** : *has failed*, *has timed out*).
- Catch envoie un e-mail avec l'identifiant de l'exécution, puis termine le flux au statut **Failed** (code `F02_ECHEC`).

## Tests réalisés

| Cas | Résultat obtenu | Preuve |
|---|---|---|
| Devis approuvé | E-mail d'approbation reçu | [exécution](../docs/captures/phase-5/03-execution-approuve.png), [e-mail](../docs/captures/phase-5/04-email-approuve.png) |
| Devis refusé | E-mail de refus reçu | [exécution](../docs/captures/phase-5/05-execution-refuse.png), [e-mail](../docs/captures/phase-5/06-email-refuse.png) |
| Identifiant du commercial invalide | Catch exécuté, e-mail d'échec reçu, statut Failed | [exécution](../docs/captures/phase-5/07-execution-echec-catch.png), [e-mail](../docs/captures/phase-5/08-email-echec.png) |
