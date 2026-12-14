# Gestion des devis avec validation des remises

Projet individuel du module **ERP (IGL5)**, réalisé par **Meriem Mejri**.

> **Projet terminé.** Les quatre flux Power Automate (approbation, notification, relance et soumission) et l'application model-driven sont terminés et testés. Les rôles de sécurité sont configurés, et le processus est testé du devis à la commande. Voir [État d'avancement](#état-davancement).

## Sommaire

- [Présentation du projet](#présentation-du-projet)
- [Architecture de la solution](#architecture-de-la-solution)
- [État d'avancement](#état-davancement)
- [Installation et import](#installation-et-import)
- [Comptes et rôles de démonstration](#comptes-et-rôles-de-démonstration)
- [Captures d'écran](#captures-décran)
- [Structure du dépôt](#structure-du-dépôt)
- [Organisation du travail](#organisation-du-travail)
- [Ressources externes](#ressources-externes)

## Présentation du projet

Un commercial prépare un devis et peut accorder une remise au client. Au-delà d'un certain taux, cette remise doit être validée par le responsable commercial avant l'envoi du devis.

**Règles de gestion**

- Remise **inférieure ou égale à 10 %** : aucune validation n'est requise.
- Remise **supérieure à 10 %** : le responsable commercial approuve ou refuse, avec un commentaire.
- En cas de refus, le commercial corrige le devis et le soumet de nouveau.
- Une fois accepté par le client, le devis devient une commande.

**Cas de démonstration** : 10 ordinateurs portables à 1 000 TND l'unité, avec une remise de 15 %, soit un total de 8 500 TND. Toutes les données sont fictives.

**Statuts d'approbation** : Brouillon, Soumis, En cours, Approuvé, Refusé, Validation non requise.

## Architecture de la solution

```mermaid
flowchart LR
    C([Commercial])
    R([Responsable commercial])

    subgraph D365["Dynamics 365 Sales"]
        SH["Sales Hub<br/>Formulaire de devis"]
    end

    subgraph PA["Power Apps"]
        APP["Application model-driven<br/>Gestion des devis"]
    end

    subgraph DV["Dataverse"]
        Q[("Table Quote<br/>+ 5 colonnes ajoutées")]
    end

    subgraph FL["Power Automate"]
        F01["F01<br/>Approbation des remises"]
        F02["F02<br/>Notification du commercial"]
        F03["F03<br/>Relance quotidienne"]
        F04["F04<br/>Soumission du devis"]
    end

    C --> SH
    C --> APP
    SH <--> Q
    APP <--> Q
    Q -- "Soumettre à validation : Oui" --> F04
    F04 -- "statut Soumis" --> Q
    Q -- "statut Soumis" --> F01
    F01 -- "demande d'approbation" --> R
    R -- "décision et commentaire" --> F01
    F01 -- "met à jour le devis" --> Q
    Q --> F02
    F02 -- "e-mail" --> C
    Q --> F03
    F03 -- "e-mail de relance" --> C
```

Le sujet prévoyait Microsoft Dynamics NAV. L'enseignant a précisé que Dynamics 365 et Dataverse suffisent. Les correspondances entre les deux approches sont expliquées dans [nav/README.md](nav/README.md).

## État d'avancement

| Élément | État |
|---|---|
| Environnement Sales Trial et solution Dataverse | Terminé |
| Colonnes d'approbation et formulaire de devis | Terminé |
| F01 – Approbation des remises, avec gestion des erreurs | Terminé et testé |
| F02 – Notification du commercial, avec gestion des erreurs | Terminé et testé |
| F03 – Relance quotidienne après 5 jours sans réponse, avec gestion des erreurs | Terminé et testé |
| F04 – Soumission du devis par le commercial | Terminé et testé |
| Application model-driven : tableau de bord, devis, commandes, clients et produits | Terminé et testé, sur ordinateur et sur mobile |
| Rôles de sécurité et protection des colonnes de décision | Configuré, non testé avec un second compte |
| Transformation du devis en commande | Testé |
| Export de la solution | Terminé, import non testé |
| Analyse des besoins, cahier des charges et diagrammes | Terminé |
| [Guide utilisateur](docs/guide-utilisateur.md) et [documentation technique](docs/documentation-technique.md) | Terminé |
| [Rapport](rapport/Rapport-Gestion-des-devis.pdf) | Terminé |
| [Présentation](presentation/Presentation-Gestion-des-devis.pdf) | Terminé |
| [Vidéo de démonstration](presentation/Demo-Gestion-des-devis.mp4) | Terminé |
| [Tableau de bord Power BI](powerbi/README.md) (bonus) | Terminé |

Le détail de chaque étape est consigné dans le [journal du projet](docs/journal-projet.md). Les résultats et les données utilisées sont dans [Tests et jeu de données](docs/tests.md).

## Installation et import

Fichier à importer : [GestiondesdevisValidationdesremises_1_0_0_1_demo.zip](powerapps/GestiondesdevisValidationdesremises_1_0_0_1_demo.zip). Cette solution non managée contient l'application, les flux, les colonnes, les vues, le tableau de bord et les rôles.

> Les adresses e-mail des flux ont été remplacées par `demo@example.com`. L'import n'a pas été testé dans un autre environnement.

**Prérequis**

- Un environnement Dataverse où **Dynamics 365 Sales** est installé, car la solution étend la table standard Quote.
- Une licence Power Automate donnant accès aux **connecteurs Premium** (connecteur Microsoft Dataverse).
- Les connecteurs **Microsoft Dataverse**, **Approvals** et **Office 365 Outlook**.

**Étapes**

1. Dans [Power Apps](https://make.powerapps.com), sélectionner l'environnement cible.
2. Ouvrir **Solutions → Import solution** et choisir le fichier `.zip` de la solution.
3. Créer ou sélectionner les connexions demandées.
4. Publier les personnalisations.
5. Ouvrir F01, F02 et F03, remplacer `demo@example.com` par des adresses réelles, puis activer les quatre flux.
6. Attribuer aux utilisateurs les rôles **Commercial - Gestion des devis** et **Responsable commercial - Gestion des devis**.
7. Dans le profil de sécurité des colonnes **Lecture des décisions - Gestion des devis**, ajouter l'équipe ou les utilisateurs concernés.

## Comptes et rôles de démonstration

| Rôle | Responsabilités | Rôle de sécurité Dataverse |
|---|---|---|
| **Commercial** | Crée le devis, saisit la remise, soumet le devis et le corrige en cas de refus. | **Commercial - Gestion des devis** : accès à ses propres devis |
| **Responsable commercial** | Reçoit la demande d'approbation, approuve ou refuse et ajoute un commentaire. | **Responsable commercial - Gestion des devis** : lecture de tous les devis |
| **Administrateur du flux** | Reçoit l'alerte en cas d'échec d'un flux. | **System Administrator** |

Le statut, le commentaire de décision et la remise soumise sont protégés par la sécurité au niveau des colonnes : les deux rôles peuvent les lire, mais seuls les flux les modifient.

L'environnement ne contient qu'un seul utilisateur, qui est administrateur. Mon compte universitaire ne me permet pas d'en créer d'autres. Les acteurs sont donc simulés avec des adresses de test, et les rôles n'ont pas été testés avec un second compte. Aucun mot de passe n'est publié dans ce dépôt.

## Captures d'écran

**Devis approuvé dans Sales Hub**

![Devis approuvé avec la remise soumise et le commentaire du responsable](docs/captures/phase-3/05-sales-hub-devis-approuve.png)

**Flux F01 et sa gestion des erreurs**

![Structure Try et Catch du flux F01](docs/captures/phase-4/03-structure-try-catch.png)

**Tableau de bord de l'application**

![Tableau de bord Suivi des devis avec le graphique et les listes par statut](docs/captures/phase-7/07-tableau-de-bord.png)

| Phase | Contenu | Captures |
|---|---|---|
| 0 | Environnement et solution | [phase-0](docs/captures/phase-0/) |
| 1 | Client et devis fictifs | [phase-1](docs/captures/phase-1/) |
| 2 | Colonnes d'approbation et formulaire | [phase-2](docs/captures/phase-2/) |
| 3 | Flux F01 et tests | [phase-3](docs/captures/phase-3/) |
| 4 | Gestion des erreurs et variable de seuil | [phase-4](docs/captures/phase-4/) |
| 5 | Flux F02 et tests | [phase-5](docs/captures/phase-5/) |
| 6 | Date d'envoi, flux F03 et tests | [phase-6](docs/captures/phase-6/) |
| 7 | Application model-driven, vues et tableau de bord | [phase-7](docs/captures/phase-7/) |
| 8 | Rôles de sécurité, flux F04 et protection des colonnes | [phase-8](docs/captures/phase-8/) |
| 9 | Commande, test du processus complet et export | [phase-9](docs/captures/phase-9/) |

## Structure du dépôt

```text
├── README.md
├── docs/            Journal, cahier des charges, diagrammes, guides, captures
├── nav/             Choix de Dynamics 365 et Dataverse à la place de NAV
├── powerapps/       Solution exportée et application model-driven
├── powerautomate/   Description et export des flux
├── powerbi/         Tableau de bord Power BI (bonus)
├── rapport/         Rapport final (PDF)
└── presentation/    Support de soutenance et vidéo de démonstration
```

## Organisation du travail

- Le suivi se fait dans GitHub Projects : **Suivi du projet - Gestion des devis**.
- Chaque tâche correspond à une issue, avec une description et une date limite.
- Chaque fonctionnalité est développée sur sa propre branche, puis fusionnée dans `main`.
- Les phases 0 à 4 ont été réalisées du 10 au 12 décembre 2026, avant la création du dépôt. Elles ont été versionnées le 12 décembre 2026.

## Ressources externes

- [Microsoft Learn – Connecteur Microsoft Dataverse](https://learn.microsoft.com/connectors/commondataserviceforapps/)
- [Microsoft Learn – Approbations dans Power Automate](https://learn.microsoft.com/power-automate/get-started-approvals)
- [Microsoft Learn – Table Quote](https://learn.microsoft.com/power-apps/developer/data-platform/reference/entities/quote)
- Assistance à la configuration, à la rédaction et à l'organisation du dépôt : Claude (Anthropic)
