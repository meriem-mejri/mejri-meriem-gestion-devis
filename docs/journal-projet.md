# Journal du projet — Gestion des devis avec validation des remises

## 10 décembre 2026 — Phase 0 · Mise en place de l’environnement

### Travail réalisé

- Ouverture de l’environnement d’essai **Sales Trial** et vérification de l’accès à la vue **Mes devis** dans Dynamics 365 Sales Hub.
- Repérage de la table standard **Quote** dans Dataverse depuis Power Apps.
- Création de la solution **Gestion des devis - Validation des remises**, version **1.0.0.0**, dans Power Apps.
- Vérification de l’accès à cette même solution depuis Power Automate.

### État d’avancement

La configuration technique initiale est vérifiée. Les cinq captures de cette phase sont conservées dans [le dossier des preuves](captures/phase-0/).

Le dépôt est préparé en local. L’invitation à rejoindre l’organisation GitHub du cours est en attente.

### Prochaine étape

Créer un premier devis brouillon dans Sales Hub avec un client et des données fictifs, puis conserver une capture du résultat.

## 10 décembre 2026 — Phase 1 · Premier devis fictif dans Sales Hub

### Travail réalisé

- Création du compte client fictif **Atlas Démo Informatique**.
- Création et enregistrement du devis **Devis démo - 10 ordinateurs** en dinars tunisiens (TND).
- Ajout d’une ligne produit saisie manuellement (**Write in**) pour **10 ordinateurs portables à 1 000 TND l’unité**.
- Application d’une remise de **15 %** sur l’ensemble du devis.

### Résultat vérifié

Sales Hub affiche un montant de **10 000 TND avant remise** et un total de **8 500 TND après remise**, sans taxes ni frais de livraison pour cet essai. Le devis est enregistré au statut **In Progress**.

### Captures conservées en local

- [Compte client fictif](captures/phase-1/01-compte-client-fictif.png)
- [Devis enregistré avant ajout du produit](captures/phase-1/02-devis-brouillon.png)
- [Ligne produit, remise et total vérifiés](captures/phase-1/03-devis-produit-remise-total.png)

### Prochaine étape

Utiliser ce devis comme cas de test pour le circuit d’approbation des remises supérieures à **10 %**.

## 10 décembre 2026 — Phase 2 · Création des champs d’approbation

### Travail réalisé

Dans l’environnement **Sales Trial**, j’ai ajouté la table standard **Quote**
à la solution **Gestion des devis - Validation des remises**, puis créé trois
colonnes dans Dataverse.

| Colonne | Configuration | Rôle |
|---|---|---|
| **Statut d’approbation** | Choix local à sélection unique. Valeur par défaut **Brouillon**. | Suit la validation interne de la remise. |
| **Commentaire de décision** | Texte simple multiligne. | Enregistre le commentaire du responsable commercial. |
| **Remise soumise (%)** | Nombre décimal de 0 à 100, avec deux décimales. | Conserve le taux de remise au moment de la soumission. |

Les six statuts configurés sont **Brouillon**, **Soumis**, **En cours**,
**Approuvé**, **Refusé** et **Validation non requise**.

### Résultat vérifié

J’ai publié les personnalisations et vérifié que les trois colonnes
apparaissent dans la table **Quote** depuis la solution du projet.

### Captures conservées en local

- [Table Quote ajoutée à la solution](captures/phase-2/01-quote-dans-solution.png)
- [Paramètres de la colonne Statut d’approbation](captures/phase-2/02a-statut-approbation-parametres.png)
- [Six statuts et valeur par défaut](captures/phase-2/02b-statut-approbation-choix.png)
- [Trois colonnes visibles dans la table Quote](captures/phase-2/03-colonnes-approbation-creees.png)

### Prochaine étape

Ajouter les trois champs au formulaire de devis, publier le formulaire et
rouvrir **Devis démo - 10 ordinateurs** dans Sales Hub pour vérifier leur affichage.

## 11 décembre 2026 — Phase 2 · Publication du formulaire de devis

### Travail réalisé

Dans Power Apps, j’ai ajouté la section **Discount Approval** à l’onglet
**Summary** du formulaire principal de la table **Quote**, puis enregistré
et publié le formulaire dans l’environnement **Sales Trial**.

- **Approval Status** est modifiable sur le formulaire.
- **Submitted Discount (%)** et **Approval Comments** sont en lecture seule
  sur le formulaire. Le futur flux Power Automate les renseignera.

### Résultat vérifié

J’ai rouvert **Devis démo - 10 ordinateurs** dans Sales Hub et vérifié que
les trois champs sont visibles. Le statut d’approbation **Brouillon** est
enregistré. Les deux autres champs sont vides à ce stade. La remise du devis
est toujours de **15 %** et le total affiché est de **8 500 TND**.

### Captures conservées en local

- [04 — Section Discount Approval dans l’éditeur Power Apps](captures/phase-2/04-formulaire-quote-champs-approbation.png)
- [05 — Formulaire publié et vérifié dans Sales Hub](captures/phase-2/05-sales-hub-devis-champs-approbation.png)

### Prochaine étape

Créer le flux Power Automate qui demande l’approbation du responsable
commercial lorsqu’un devis soumis contient une remise supérieure à 10 %.

## 12 décembre 2026 — Phase 3 · Premier test du flux d’approbation

### Travail réalisé

J’ai configuré et activé le flux **F01 - Approbation des remises de devis**
dans l’environnement **Sales Trial**. Le flux se déclenche lorsqu’un devis
passe au statut **Soumis**. Une remise supérieure à **10 %** déclenche
une demande d’approbation. À **10 % ou moins**, le flux renseigne
le statut **Validation non requise**.

### Diagnostic et correction

Lors du premier essai, j’ai reçu la demande d’approbation, mais la décision
n’a pas été enregistrée sur le devis. L’historique affichait **Succeeded**,
alors que la vérification du statut avait renvoyé **False** et que la mise
à jour finale avait été ignorée.

Dans les entrées de la première action **Update a row**, j’ai constaté que
le statut d’approbation et la remise soumise n’étaient pas envoyés à
Dataverse. J’ai corrigé cette action pour enregistrer **En cours** et
copier le pourcentage de remise avant d’envoyer la demande.

- [04a — Premier essai, mise à jour finale ignorée](captures/phase-3/04a-test-condition-3-false.png)


### Résultat vérifié

J’ai soumis de nouveau **Devis démo - 10 ordinateurs** avec une remise de
**15 %**, puis approuvé la demande avec un commentaire. La branche
d’approbation s’est exécutée et j’ai vérifié dans Sales Hub que le devis
affichait **Approuvé**, une **remise soumise de 15 %** et le commentaire
saisi. Le total est resté à **8 500 TND**.

### Captures conservées en local

**Activation et configuration de F01**

- [00 — Flux F01 activé dans Sales Trial](captures/phase-3/00-flux-approbation-active.png)
- [00b — Licence d’essai et accès aux connecteurs Premium](captures/phase-3/00b-licence-essai-active.png)
- [01 — Déclencheur Dataverse filtré sur le statut Soumis](captures/phase-3/01-flux-approbation-declencheur.png)
- [01b — Vérification du statut Soumis après lecture du devis](captures/phase-3/01b-condition-statut-soumis.png)
- [02 — Vérification du seuil de remise de 10 %](captures/phase-3/02-flux-approbation-branches.png)
- [02b — Branches Approuvé et Refusé](captures/phase-3/02b-branches-decision.png)

**Test de bout en bout sur le devis à 15 %**

- [03 — Demande d’approbation dans Power Automate](captures/phase-3/03-demande-approbation-devis-15.png)
- [03b — Demande d’approbation reçue par e-mail](captures/phase-3/03b-email-demande-approbation-devis-15.jpg)
- [04 — Exécution réussie de la branche d’approbation](captures/phase-3/04-flux-approbation-execution-reussie.png)
- [05 — Décision et commentaire enregistrés dans Sales Hub](captures/phase-3/05-sales-hub-devis-approuve.png)

### Tests complémentaires vérifiés

#### Refus d’une remise de 15 %

J’ai soumis **Devis test - Refus 15 %**, sélectionné **Reject** et saisi un commentaire. F01 a exécuté la branche de refus. Dans Sales Hub, j’ai vérifié le statut **Refusé**, la remise soumise de **15 %** et le commentaire enregistré.

- [06a — Réponse de refus et commentaire avant confirmation](captures/phase-3/06a-reponse-refus-15.png)
- [06b — Exécution réussie de la branche de refus](captures/phase-3/06b-flux-branche-refus-reussie.png)
- [06 — Statut et commentaire enregistrés dans Sales Hub](captures/phase-3/06-sales-hub-devis-refuse.png)

#### Vérification du seuil exact de 10 %

J’ai soumis **Devis test - Seuil 10 %**. F01 a exécuté la branche **Validation non requise** sans créer de demande d’approbation. Dans Sales Hub, j’ai vérifié le statut **Validation non requise** et la remise soumise de **10 %**.

- [07 — Exécution réussie sans demande d’approbation](captures/phase-3/07-flux-seuil-10-sans-approbation.png)
- [08 — Statut et remise soumise enregistrés dans Sales Hub](captures/phase-3/08-sales-hub-validation-non-requise.png)

## 12 décembre 2026 — Phase 4 · Gestion des erreurs et variable de seuil dans F01

### Travail réalisé

- Ajout de la variable **varSeuilRemise** (type Float, valeur **10**) juste après
  le déclencheur. La condition de seuil compare désormais la remise à cette
  variable au lieu d'une valeur codée en dur, ce qui permet de modifier le seuil
  en un seul endroit.
- Regroupement des actions métier (**LireDevis** et les conditions) dans une
  étendue **Try**.
- Ajout d'une étendue **Catch** configurée avec **Run after** sur
  **Has failed** et **Has timed out** uniquement. Elle ne s'exécute qu'en cas
  d'échec de Try.
- Dans Catch : envoi d'un e-mail **F01 – Échec du flux d'approbation** contenant
  l'identifiant de l'exécution (`workflow()?['run']?['name']`), puis action
  **Terminate** au statut **Failed** (code **F01_ECHEC**) pour que l'échec
  reste visible dans l'historique.

### Test d'échec volontaire

J'ai remplacé temporairement le Row ID de **LireDevis** par une valeur invalide,
puis soumis un devis. **LireDevis** a échoué (*Entity Reference cannot have Id
and Key Attributes empty*), Try est passé en erreur, Catch s'est exécuté,
l'e-mail d'échec a été reçu et l'exécution s'est terminée au statut **Failed**.

### Correction et nouveau test

J'ai rétabli le Row ID avec l'expression `triggerBody()?['quoteid']`, puis
soumis de nouveau un devis à 15 % et approuvé la demande. L'exécution a réussi :
Try est vert et Catch est ignoré (**Skipped**), ce qui est le comportement attendu.

### Captures conservées en local

- [01 — Variable de seuil varSeuilRemise](captures/phase-4/01-variable-seuil-remise.png)
- [02 — Condition de seuil utilisant la variable](captures/phase-4/02-condition-seuil-variable.png)
- [03 — Structure Try / Catch du flux](captures/phase-4/03-structure-try-catch.png)
- [04 — Configuration Run after de Catch](captures/phase-4/04-catch-run-after.png)
- [05 — Exécution en échec traitée par Catch](captures/phase-4/05-execution-echec-catch.png)
- [06 — E-mail de notification d'échec](captures/phase-4/06-email-echec.png)
- [07 — Nouveau test réussi après correction](captures/phase-4/07-retest-apres-correction.png)

### Remarque sur les comptes de test

Le projet utilise des adresses de test pour simuler les deux rôles :
- la demande d'approbation est adressée à une adresse personnelle qui joue le rôle du **responsable commercial** ;
- l'e-mail d'échec est envoyé à l'adresse universitaire (**administrateur du flux**) et en copie à une seconde adresse personnelle, afin que l'alerte soit reçue même si une boîte n'est pas consultée.

### Prochaine étape

Créer le flux **F02 - Notification du commercial** qui informe le commercial de la décision (Approuvé ou Refusé).

## 12 décembre 2026 — Organisation GitHub, Kanban et documents d’analyse

### Travail réalisé

**Dépôt GitHub**

- Création du dépôt privé **mejri-meriem-gestion-devis** sur mon compte GitHub, en attendant l’invitation à l’organisation **ERP-IGL5**.
- Mise en place de la structure demandée et rédaction du fichier README.
- Versionnement des phases 0 à 4 dans des commits distincts, avec des branches pour les champs d’approbation et le flux F01.

**Suivi du projet**

- Création du tableau **Suivi du projet - Gestion des devis** dans GitHub Projects, avec les colonnes **Backlog**, **À faire**, **En cours**, **En revue** et **Terminé**.
- Création de 13 issues avec une description et une date limite.
- Fermeture des deux tâches déjà réalisées : le paramétrage de Dynamics 365 et Dataverse, et le flux F01.

**Documents d’analyse**

- Ajout de l’[analyse des besoins](analyse-des-besoins.md), du [cahier des charges](cahier-des-charges.md) et de la [modélisation](modelisation.md), rédigés avec l’assistance de Claude.
- Ouverture puis fusion de la première pull request du projet (n° 14), associée aux issues 3, 4 et 5.

### Point à corriger

Le champ **Approval Status** est modifiable sur le formulaire. Un commercial peut donc choisir **Approuvé** sans passer par le responsable. Cette correction est prévue avec les rôles de sécurité (exigence EF10 du cahier des charges).

### Captures

- [01 — Kanban avec les 13 tâches à faire](captures/github/01-kanban-debut.png)
- [02 — Kanban avec F02 en cours et deux tâches terminées](captures/github/02-kanban-en-cours.png)

### Prochaine étape

Créer le flux **F02 - Notification du commercial**, puis le tester avec un devis approuvé et un devis refusé.

## 12 et 13 décembre 2026 — Phase 5 · Flux de notification F02

### Travail réalisé

J’ai créé le flux **F02 - Notification du commercial** dans la solution du projet. Il informe le commercial par e-mail dès que le responsable a pris sa décision.

- **Déclencheur** : modification d’un devis dont le statut d’approbation devient **Approuvé** ou **Refusé**.
- **LireDevis** : lecture du devis concerné.
- **LireCommercial** : lecture du propriétaire du devis dans la table **Users**, pour obtenir son adresse e-mail.
- **Condition** : choix du message selon la décision, enregistré dans la variable **varMessage**.
- **Envoi de l’e-mail** : message, remise soumise et commentaire du responsable.
- **Try et Catch** : même gestion des erreurs que dans F01, avec le code **F02_ECHEC**.

### Tests vérifiés

| Cas | Résultat |
|---|---|
| **Devis démo - 10 ordinateurs**, approuvé | Branche **True** exécutée et e-mail d’approbation reçu |
| **Devis test - Refus 15 %**, refusé | Branche **False** exécutée et e-mail de refus reçu |
| Identifiant du commercial volontairement invalide | Try en erreur, Catch exécuté, e-mail d’échec reçu et exécution au statut **Failed** |

Dans les deux premiers cas, l’e-mail contient la remise soumise de **15 %** et le commentaire du responsable. Catch est ignoré.

Pour le test d’échec, j’ai remplacé temporairement l’identifiant de **LireCommercial** par `00000000-0000-0000-0000-000000000000`. Dataverse a renvoyé l’erreur *Entity 'systemuser' […] Does Not Exist*. Aucun e-mail de décision n’a été envoyé. J’ai ensuite rétabli l’identifiant du propriétaire du devis et enregistré le flux.

### Captures

- [01 — Déclencheur filtré sur Approuvé et Refusé](captures/phase-5/01-declencheur-f02.png)
- [02 — Structure complète du flux](captures/phase-5/02-structure-f02.png)
- [03 — Exécution pour un devis approuvé](captures/phase-5/03-execution-approuve.png)
- [04 — E-mail d’approbation](captures/phase-5/04-email-approuve.png)
- [05 — Exécution pour un devis refusé](captures/phase-5/05-execution-refuse.png)
- [06 — E-mail de refus](captures/phase-5/06-email-refuse.png)
- [07 — Échec traité par Catch](captures/phase-5/07-execution-echec-catch.png)
- [08 — E-mail de notification d’échec](captures/phase-5/08-email-echec.png)

### Prochaine étape

Créer le flux planifié **F03 - Relance quotidienne** pour les devis sans réponse après 5 jours.

## 13 décembre 2026 — Phase 6 · Flux de relance F03

### Travail réalisé

**Colonne Date d’envoi**

J’ai ajouté la colonne **Date d’envoi** (`erp_dateenvoi`, date seule) à la table **Quote**, puis au formulaire de devis sous le libellé **Sent Date**. Le commercial la renseigne avant d’activer le devis. Les dates standard ne convenaient pas : **Created On** correspond au début de la préparation du devis et **Modified On** change à chaque modification.

**Flux F03 - Relance quotidienne**

- **Recurrence** : exécution tous les jours à 8 h 00, heure de Tunis.
- **varDateLimite** : date du jour moins 5 jours.
- **ListerDevis** : recherche des devis actifs dont la date d’envoi est antérieure ou égale à cette limite.
- **PourChaqueDevis** : boucle qui lit le propriétaire de chaque devis et lui envoie un e-mail de relance.
- **Try et Catch** : même gestion des erreurs que dans F01 et F02, avec le code **F03_ECHEC**.

### Difficulté rencontrée

Lors de la première version, Power Automate a ajouté automatiquement plusieurs boucles **For each** imbriquées lorsque j’ai inséré les champs des devis. Chaque relance aurait été envoyée plusieurs fois. J’ai supprimé ces boucles et reconstruit une boucle unique, en utilisant des expressions `items('PourChaqueDevis')`.

### Tests vérifiés

| Cas | Résultat |
|---|---|
| **Devis démo - 10 ordinateurs**, actif, envoyé le 7 décembre | Un e-mail de relance reçu, avec la date d’envoi et le total de **8 500 TND** |
| **Devis test - Seuil 10 %**, actif, envoyé le jour même | Aucune relance : la boucle n’a traité qu’un seul devis |
| Identifiant du commercial volontairement invalide | Try en erreur, Catch exécuté, e-mail d’échec reçu et exécution au statut **Failed** |

Après le test d’échec, j’ai rétabli l’identifiant d’origine et enregistré le flux.

### Captures

- [01 — Colonne Date d’envoi](captures/phase-6/01-colonne-date-envoi.png)
- [02 — Champ Sent Date sur le formulaire](captures/phase-6/02-formulaire-date-envoi.png)
- [03 — Planification quotidienne](captures/phase-6/03-recurrence-f03.png)
- [04 — Structure complète du flux](captures/phase-6/04-structure-f03.png)
- [05 — Devis actif avec sa date d’envoi](captures/phase-6/05-devis-active.png)
- [06 — Exécution réussie](captures/phase-6/06-execution-relance.png)
- [07 — E-mail de relance](captures/phase-6/07-email-relance.png)
- [08 — Échec traité par Catch](captures/phase-6/08-execution-echec-catch.png)
- [09 — E-mail de notification d’échec](captures/phase-6/09-email-echec.png)

### Prochaine étape

Créer l’application **model-driven** de gestion des devis dans Power Apps.

## 13 décembre 2026 — Phase 7 · Application model-driven

### Travail réalisé

**Application Gestion des devis**

J’ai créé l’application **model-driven** **Gestion des devis** dans la solution du projet. Elle contient cinq pages : **Tableau de bord**, **Devis**, **Commandes**, **Clients** et **Produits**. J’ai aussi ajouté les flux **F02** et **F03** à la solution, qui regroupe maintenant les trois flux.

**Vues par statut d’approbation**

| Vue | Statuts affichés |
|---|---|
| **Devis en préparation** | Brouillon |
| **Devis en attente de validation** | Soumis, En cours |
| **Devis validés** | Approuvé, Validation non requise |
| **Devis refusés** | Refusé |

Une vue enregistre des colonnes et un filtre. Elle ne copie pas les données, qui restent dans Dataverse.

**Graphique et tableau de bord**

Le graphique **Devis par statut d’approbation** compte les devis de chaque statut. Je l’ai placé dans le tableau de bord **Suivi des devis**, avec les listes des devis en attente, refusés et validés. Ce tableau de bord est l’état utile au métier : le responsable y voit les devis qui attendent sa décision.

### Difficultés rencontrées

- **Publication bloquée** : une mise à jour de Microsoft était en cours d’installation dans l’environnement. L’enregistrement de l’application a fonctionné après la fin de cette mise à jour.
- **Éditeur de tableau de bord vide** : les emplacements des composants n’apparaissaient pas dans Chrome. La cause probable est la suppression de la technologie XSLT dans les versions récentes de Chrome. L’éditeur a fonctionné dans Firefox.

### Tests vérifiés

| Cas | Résultat |
|---|---|
| Ouverture du tableau de bord | Un devis Approuvé, un Refusé et un Validation non requise ; liste des devis en attente vide |
| Création du devis **Devis test - Application** | Devis enregistré avec le statut **Brouillon** |
| Modification de son nom | Nouveau nom enregistré |
| Suppression de ce devis | Devis supprimé, les trois autres devis sont conservés |

### Captures

- [01 — Concepteur de l’application](captures/phase-7/01-concepteur-application.png)
- [02 — Écran des devis](captures/phase-7/02-ecran-devis.png)
- [03 — Solution avec les trois flux](captures/phase-7/03-solution-trois-flux.png)
- [04 — Vue Devis validés et son filtre](captures/phase-7/04-vue-devis-valides.png)
- [05 — Liste des vues](captures/phase-7/05-liste-des-vues.png)
- [06 — Graphique par statut d’approbation](captures/phase-7/06-graphique-statut.png)
- [07 — Tableau de bord Suivi des devis](captures/phase-7/07-tableau-de-bord.png)
- [08 — Création d’un devis](captures/phase-7/08-creation-devis.png)
- [09 — Modification du devis](captures/phase-7/09-modification-devis.png)
- [10 — Confirmation de la suppression](captures/phase-7/10-suppression-devis.png)

### Prochaine étape

Créer les **rôles de sécurité** du commercial et du responsable commercial, et empêcher le commercial de modifier lui-même la décision.

## 13 décembre 2026 — Phase 8 · Rôles de sécurité

### Travail réalisé

**Deux rôles de sécurité**

| Rôle | Rôle copié | Accès aux devis |
|---|---|---|
| **Commercial - Gestion des devis** | Salesperson | Créer, lire, modifier et supprimer ses propres devis |
| **Responsable commercial - Gestion des devis** | Sales Manager | Lire tous les devis et modifier ceux de son unité |

J’ai copié des rôles standard, car ils contiennent déjà les droits nécessaires à Dynamics 365 Sales. J’ai ensuite limité la lecture des devis du commercial à ses propres devis.

**Soumission du devis et flux F04**

Le commercial pouvait choisir lui-même n’importe quel statut, y compris **Approuvé**. J’ai ajouté la colonne **Soumettre à validation** (`erp_soumettrevalidation`, Oui/Non), affichée sous le libellé **Submit for approval**. Le flux **F04 - Soumission du devis** détecte la valeur **Oui**, passe le devis au statut **Soumis** et remet la colonne à **Non**. Le flux F01 démarre ensuite comme avant.

**Protection de la décision**

- **Approval Status** est maintenant en lecture seule sur le formulaire, comme la remise soumise et le commentaire.
- La sécurité au niveau des colonnes est activée sur **Statut d’approbation**, **Commentaire de décision** et **Remise soumise (%)**.
- Le profil **Lecture des décisions - Gestion des devis** autorise la lecture de ces colonnes et interdit leur création et leur modification. Il est attribué à l’équipe par défaut, qui contient tous les utilisateurs. Il fait partie de la solution.

**Accès à l’application**

L’application **Gestion des devis** est partagée avec les deux nouveaux rôles. Auparavant, seuls les administrateurs pouvaient l’ouvrir.

Le champ en lecture seule protège seulement le formulaire. La sécurité des colonnes protège aussi les données en dehors du formulaire.

### Difficulté rencontrée

Lors des premiers essais, **F04** ne démarrait pas, même avec la valeur **Oui** enregistrée. Des mises à jour de Microsoft étaient en cours d’installation dans l’environnement, ce qui est la cause probable. Le flux a démarré après sa réactivation et une nouvelle soumission.

### Tests vérifiés

| Cas | Résultat |
|---|---|
| **Devis test - Commande**, 12 % de remise, **Submit for approval** à **Yes** | F04 réussi, statut **Soumis**, puis **En cours** grâce à F01 |
| Approbation de ce devis | Statut **Approuvé** et commentaire **Remise de 12 % acceptée** |
| **Devis test - Refus 15 %**, déjà refusé, soumis de nouveau après l’activation de la protection | Nouvelle demande reçue, statut **Refusé** et nouveau commentaire enregistré |
| Configuration des colonnes et du profil | Trois colonnes protégées, lecture autorisée, modification et création interdites |

### Limite

L’environnement ne contient qu’un seul utilisateur, qui est administrateur. La sécurité des colonnes ne s’applique pas à un administrateur. J’ai donc vérifié la configuration, mais pas la connexion avec un compte commercial.

### Captures

- [01 — Les deux rôles créés](captures/phase-8/01-roles-crees.png)
- [02 — Droits du commercial sur les devis](captures/phase-8/02-role-commercial-quote.png)
- [03 — Colonne Soumettre à validation](captures/phase-8/03-colonne-soumettre.png)
- [04 — Flux F04 et son déclencheur](captures/phase-8/04-flux-f04.png)
- [05 — Soumission du devis](captures/phase-8/05-soumission-devis.png)
- [06 — Exécution de F04](captures/phase-8/06-execution-f04.png)
- [07 — Devis en cours de validation](captures/phase-8/07-devis-en-cours.png)
- [08 — Devis approuvé](captures/phase-8/08-devis-approuve.png)
- [09 — Sécurité activée sur la colonne](captures/phase-8/09-securite-colonne.png)
- [10 — Profil de sécurité des colonnes](captures/phase-8/10-profil-securite-colonnes.png)
- [11 — Équipe associée au profil](captures/phase-8/11-profil-equipe.png)
- [12 — Rôles autorisés dans l’application](captures/phase-8/12-application-roles.png)
- [13 — Nouvelle soumission d’un devis refusé](captures/phase-8/13-nouvelle-soumission.png)

### Prochaine étape

Tester la transformation d’un devis accepté en commande, l’affichage sur mobile et l’export de la solution.

## 13 décembre 2026 — Phase 9 · Commande, tests et export

### Travail réalisé

**Du devis à la commande**

J’ai terminé le processus avec **Devis test - Commande**. J’ai renseigné la date d’envoi, activé le devis, puis utilisé **Create Order** pour enregistrer l’accord du client. La commande reprend le client, le produit et la remise de **12 %**, pour un total de **8 800 TND**. Le devis est passé à l’état **Won**.

**Export de la solution**

J’ai exporté la version **1.0.0.1** de la solution au format non managé. Dans le fichier publié sur GitHub, mes adresses e-mail de test sont remplacées par `demo@example.com`.

**Jeu de données et résultats**

Les données fictives et les résultats des tests sont regroupés dans [Tests et jeu de données](tests.md).

**Test sur mobile**

J’ai ouvert **Gestion des devis** sur mon téléphone, dans l’application **Power Apps**. Le menu, le tableau de bord et le formulaire de devis s’adaptent à l’écran.

### Difficultés rencontrées

- **Application absente du téléphone** : l’application mobile n’affiche par défaut que les environnements de production. J’ai activé l’option **Show non-production apps**.
- **Vues absentes de la solution** : avant l’export, une seule des quatre vues faisait partie de la solution. Les trois autres fonctionnaient dans l’application, mais elles auraient été absentes du fichier exporté. Je les ai ajoutées à la solution. J’ai aussi retiré une référence de connexion Excel qu’aucun flux n’utilisait.

### Tests vérifiés

| Cas | Résultat |
|---|---|
| Activation de **Devis test - Commande** | Devis actif, en lecture seule |
| Création de la commande | Commande liée au devis, total de **8 800 TND** |
| Ouverture de l’application sur téléphone | Menu, tableau de bord et devis lisibles |
| Contrôle de la solution avant l’export | Quatre vues présentes, aucune dépendance manquante signalée par Dataverse |

### Captures

- [01 — Devis activé](captures/phase-9/01-devis-active.png)
- [02 — Création de la commande](captures/phase-9/02-creation-commande.png)
- [03 — Commande créée](captures/phase-9/03-commande-creee.png)
- [04 — Les quatre vues dans la solution](captures/phase-9/04-vues-solution.png)
- [05 — Tableau de bord sur mobile](captures/phase-9/05-mobile-tableau-de-bord.jpeg)
- [06 — Devis sur mobile](captures/phase-9/06-mobile-devis.jpeg)
- [07 — Export de la solution](captures/phase-9/07-export-solution.png)
- [08 — Menu sur mobile](captures/phase-9/08-mobile-menu.jpeg)

### Prochaine étape

Rédiger le guide utilisateur et la documentation technique.

## 13 décembre 2026 — Phase 10 · Documentation

### Travail réalisé

- **[Guide utilisateur](guide-utilisateur.md)** : les étapes à suivre pour le commercial et le responsable, avec des captures.
- **[Documentation technique](documentation-technique.md)** : contenu de la solution, colonnes, flux, sécurité, maintenance et dépannage.

### Limites identifiées

En rédigeant la documentation, j’ai relevé deux règles que le système ne bloque pas encore : un commercial peut activer un devis non validé, et il peut modifier la remise après l’approbation. Ces limites et les évolutions possibles sont décrites dans la documentation technique.

### Prochaine étape

Rédiger le rapport, puis préparer la soutenance.

## 13 décembre 2026 — Phase 11 · Rapport

### Travail réalisé

- **[Rapport](../rapport/Rapport-Gestion-des-devis.pdf)** : analyse du besoin, modélisation, architecture, réalisation, tests, limites et gestion du projet. La [version Word](../rapport/Rapport-Gestion-des-devis.docx) est aussi dans le dépôt.
- **Diagramme d’activité** : je l’ai séparé en deux figures dans le rapport, de la création à la validation, puis de l’envoi à la commande. Il est ainsi plus lisible sur une page.

### Prochaine étape

Préparer la présentation, la vidéo de démonstration et la soutenance.

## 14 décembre 2026 — Phase 12 · Soutenance

### Travail réalisé

- **[Présentation](../presentation/Presentation-Gestion-des-devis.pdf)** : 12 diapositives sur le besoin, la solution, la démonstration, les tests et les limites. La [version PowerPoint](../presentation/Presentation-Gestion-des-devis.pptx) contient aussi mes notes.
- **[Vidéo de démonstration](../presentation/Demo-Gestion-des-devis.mp4)** : 5 min 29 s, de la soumission du devis à la commande. Elle est sans son, avec des légendes en français. J’ai coupé les temps d’attente des flux et les écrans qui montraient des adresses e-mail.
- **[Tableau de bord Power BI](../powerbi/README.md)** (bonus) : indicateurs sur les devis, les remises et les commandes, à partir des données de Dataverse.

### Prochaine étape

Répéter la soutenance.
