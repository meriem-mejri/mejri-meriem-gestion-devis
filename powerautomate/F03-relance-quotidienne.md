# F03 - Relance quotidienne

## Objectif

Rappeler au commercial les devis envoyés depuis au moins 5 jours et restés sans réponse du client.

## Déclencheur

Déclencheur planifié **Recurrence** : tous les jours à 8 h 00, fuseau **(UTC+01:00) West Central Africa**.

## Sélection des devis

La variable **varDateLimite** contient la date du jour moins 5 jours :

```text
formatDateTime(addDays(utcNow(), -5), 'yyyy-MM-dd')
```

L'action **ListerDevis** applique ensuite ce filtre à la table Quotes :

```text
statecode eq 1 and erp_dateenvoi le varDateLimite
```

- `statecode eq 1` : le devis est **actif**, donc finalisé et envoyé au client. Les brouillons et les devis acceptés ou refusés sont exclus.
- `erp_dateenvoi le varDateLimite` : la date d'envoi remonte à au moins 5 jours.

La colonne **Date d'envoi** a été créée pour ce flux. **Created On** correspond au début de la préparation du devis, et **Modified On** change à chaque modification.

## Déroulement

```mermaid
flowchart TD
    A["Tous les jours à 8 h 00"] --> V["Calculer varDateLimite"]
    V --> L["ListerDevis<br/>Devis actifs envoyés depuis 5 jours ou plus"]
    L --> B{"Reste-t-il un devis à traiter ?"}
    B -- Oui --> C["LireCommercial<br/>Propriétaire du devis"]
    C --> E["Envoyer l'e-mail de relance"]
    E --> B
    B -- Non --> F["Fin"]
```

La boucle **PourChaqueDevis** envoie un e-mail par devis, avec la date d'envoi et le montant total. La relance est répétée chaque jour tant que le devis reste actif.

## Gestion des erreurs

- L'étendue **Try** regroupe la recherche des devis et la boucle.
- L'étendue **Catch** s'exécute seulement si Try échoue ou expire (**Run after** : *has failed*, *has timed out*).
- Catch envoie un e-mail avec l'identifiant de l'exécution, puis termine le flux au statut **Failed** (code `F03_ECHEC`).

## Tests réalisés

| Cas | Résultat obtenu | Preuve |
|---|---|---|
| Devis actif envoyé il y a 6 jours | Un e-mail de relance reçu | [devis](../docs/captures/phase-6/05-devis-active.png), [exécution](../docs/captures/phase-6/06-execution-relance.png), [e-mail](../docs/captures/phase-6/07-email-relance.png) |
| Devis actif envoyé le jour même | Aucune relance, la boucle traite un seul devis | [exécution](../docs/captures/phase-6/06-execution-relance.png) |
| Identifiant du commercial invalide | Catch exécuté, e-mail d'échec reçu, statut Failed | [exécution](../docs/captures/phase-6/08-execution-echec-catch.png), [e-mail](../docs/captures/phase-6/09-email-echec.png) |
