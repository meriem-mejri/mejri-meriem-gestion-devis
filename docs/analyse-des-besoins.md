# Analyse des besoins

## 1. Contexte

Une entreprise fictive vend du matériel informatique à des clients professionnels. Les commerciaux préparent les devis et peuvent accorder une remise pour conclure une vente.

Le cas de démonstration est un devis de 10 ordinateurs portables à 1 000 TND l'unité, avec une remise de 15 %.

## 2. Problème

Sans circuit de validation :

- une remise importante peut être envoyée au client sans l'accord du responsable ;
- la décision et sa raison ne sont pas conservées avec le devis ;
- le commercial doit demander lui-même où en est sa demande ;
- un devis resté sans réponse peut être oublié.

## 3. Objectifs

1. Faire valider toute remise supérieure à 10 %.
2. Conserver la décision, le taux soumis et le commentaire sur le devis.
3. Prévenir le commercial dès que la décision est prise.
4. Relancer les devis sans réponse du client après 5 jours.

## 4. Acteurs

| Acteur | Rôle dans le processus |
|---|---|
| **Commercial** | Crée le devis, saisit la remise, soumet le devis, le corrige en cas de refus et suit la réponse du client. |
| **Responsable commercial** | Approuve ou refuse les remises supérieures à 10 % et ajoute un commentaire. |
| **Administrateur du flux** | Reçoit une alerte lorsqu'un flux échoue. |
| **Client** | Reçoit le devis et l'accepte ou le refuse. Il n'a pas accès à l'application. |

## 5. Processus

1. Le commercial crée un devis au statut d'approbation **Brouillon**.
2. Il ajoute les produits, saisit la remise et demande la validation. Le devis passe au statut **Soumis**.
3. Le système compare la remise au seuil de 10 %.
   - Jusqu'à 10 % inclus, le devis passe à **Validation non requise**.
   - Au-delà de 10 %, il passe à **En cours** et le responsable reçoit une demande.
4. Le responsable approuve ou refuse. Le devis passe à **Approuvé** ou **Refusé**.
5. Le commercial est informé de la décision. En cas de refus, il corrige le devis et le soumet de nouveau.
6. Le devis validé est envoyé au client.
7. Si le client accepte, le devis devient une commande. Sans réponse après 5 jours, une relance est envoyée au commercial.

## 6. Règles de gestion

| N° | Règle |
|---|---|
| RG1 | Une remise inférieure ou égale à 10 % ne nécessite pas de validation. |
| RG2 | Une remise supérieure à 10 % doit être approuvée par le responsable commercial. |
| RG3 | Le taux de remise est enregistré au moment de la soumission. |
| RG4 | La décision n'est enregistrée que si le devis est toujours **En cours** et si la remise n'a pas changé pendant l'attente. |
| RG5 | La décision du responsable et son commentaire sont enregistrés sur le devis. |
| RG6 | Un devis refusé peut être corrigé puis soumis de nouveau. |
| RG7 | Seul un devis **Approuvé** ou en **Validation non requise** peut être envoyé au client. |
| RG8 | Un devis envoyé et sans réponse depuis 5 jours fait l'objet d'une relance quotidienne. |
| RG9 | Un devis accepté par le client est transformé en commande. |
