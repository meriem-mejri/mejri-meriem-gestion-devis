# Modélisation

Les diagrammes décrivent le processus cible. Le commercial soumet un devis en choisissant **Soumettre à validation : Oui**. Le flux F04 passe alors le devis au statut Soumis.

## 1. Cas d'utilisation

```mermaid
flowchart LR
    C["👤 Commercial"]
    R["👤 Responsable commercial"]
    T["⏰ Planificateur"]
    A["👤 Administrateur du flux"]

    subgraph S["Gestion des devis"]
        U1(["Créer ou modifier un devis"])
        U2(["Soumettre le devis"])
        U3(["Contrôler le seuil de remise"])
        U4(["Approuver ou refuser la remise"])
        U5(["Notifier la décision"])
        U6(["Envoyer le devis au client"])
        U7(["Relancer un devis sans réponse"])
        U8(["Transformer le devis en commande"])
        U9(["Signaler l'échec d'un flux"])
    end

    C --- U1
    C --- U2
    C --- U6
    C --- U8
    R --- U4
    T --- U7
    A --- U9
    U2 -. "inclut" .-> U3
    U4 -. "étend" .-> U3
    U4 -. "inclut" .-> U5
```

## 2. Diagramme d'activité

```mermaid
flowchart TD
    subgraph COM["Commercial"]
        D(("Début")) --> A1["Créer le devis et saisir la remise"]
        A1 --> A2["Soumettre le devis"]
        A7["Corriger le devis"]
        A8["Envoyer le devis au client"]
        A9{"Réponse du client ?"}
        A10["Créer la commande"]
        A11["Clôturer le devis"]
    end

    subgraph SYS["Système : Dataverse et Power Automate"]
        B1{"Remise > 10 % ?"}
        B2["Statut : Validation non requise"]
        B3["Statut : En cours<br/>Enregistrer la remise soumise"]
        B4["Enregistrer la décision"]
        B5["Notifier le commercial"]
        B6["Envoyer une relance"]
    end

    subgraph RES["Responsable commercial"]
        E1{"Approuver la remise ?"}
    end

    A2 --> B1
    B1 -- Non --> B2 --> A8
    B1 -- Oui --> B3 --> E1
    E1 -- "Oui ou non, avec commentaire" --> B4 --> B5
    B5 -- Approuvé --> A8
    B5 -- Refusé --> A7 --> A2
    A8 --> A9
    A9 -- Acceptée --> A10 --> F(("Fin"))
    A9 -- Refusée --> A11 --> F
    A9 -- "Aucune après 5 jours" --> B6 --> A9
```

## 3. États d'approbation du devis

```mermaid
stateDiagram-v2
    state "En cours" as EnCours
    state "Validation non requise" as NonRequise
    state "Approuvé" as Approuve
    state "Refusé" as Refuse

    [*] --> Brouillon
    Brouillon --> Soumis : Le commercial soumet
    Soumis --> NonRequise : Remise de 10 % ou moins
    Soumis --> EnCours : Remise supérieure à 10 %
    EnCours --> Approuve : Le responsable approuve
    EnCours --> Refuse : Le responsable refuse
    Refuse --> Soumis : Correction et nouvelle soumission
    Approuve --> [*]
    NonRequise --> [*]
```

## 4. Modèle de données

```mermaid
erDiagram
    COMPTE ||--o{ DEVIS : "reçoit"
    UTILISATEUR ||--o{ DEVIS : "est propriétaire de"
    DEVIS ||--o{ LIGNE_DEVIS : "contient"
    DEVIS ||--o{ COMMANDE : "donne lieu à"

    COMPTE {
        string nom
    }
    UTILISATEUR {
        string nom
        string email
    }
    DEVIS {
        string numero
        string nom
        decimal remise_pourcentage
        money montant_total
        choix statut_approbation "ajouté"
        texte commentaire_decision "ajouté"
        decimal remise_soumise "ajouté"
        date date_envoi "ajouté"
        booleen soumettre_validation "ajouté"
    }
    LIGNE_DEVIS {
        string produit
        decimal quantite
        money prix_unitaire
    }
    COMMANDE {
        string numero
        money montant_total
    }
```

| Entité du diagramme | Table Dataverse | Origine |
|---|---|---|
| Compte | Account | Standard |
| Utilisateur | User | Standard |
| Devis | Quote | Standard, avec 5 colonnes ajoutées |
| Ligne de devis | Quote Product | Standard |
| Commande | Order | Standard |

## 5. Échanges dans F04 et F01

```mermaid
sequenceDiagram
    actor C as Commercial
    participant D as Dataverse
    participant S as F04
    participant F as F01
    actor R as Responsable commercial

    C->>D: Soumettre à validation : Oui
    D->>S: Déclenche le flux
    S->>D: Statut Soumis, case remise à Non
    D->>F: Déclenche le flux
    F->>D: Lit le devis
    alt Remise de 10 % ou moins
        F->>D: Validation non requise
    else Remise supérieure à 10 %
        F->>D: En cours et remise soumise
        F->>R: Demande d'approbation
        R-->>F: Décision et commentaire
        F->>D: Relit le devis
        opt Devis toujours En cours et remise inchangée
            F->>D: Approuvé ou Refusé, avec commentaire
        end
    end
```
