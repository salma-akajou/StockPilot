# StockPilot

StockPilot est une application web de gestion du stock des fournitures d’une entreprise.

Le projet prend pour contexte une entreprise de préparation et d’expédition de colis. L’application permet de suivre les fournitures d’emballage utilisées par ses employés : cartons, enveloppes, rouleaux de ruban adhésif, papier bulle et paquets d’étiquettes.

Elle centralise les fiches des produits, les fournisseurs, les quantités disponibles et l’historique des entrées et des sorties.

Deux profils utilisent l’application : l’administrateur, qui organise les données et les accès, et le magasinier, qui enregistre les mouvements de stock.

## Objectifs du projet

- Centraliser les informations des fournitures stockées.
- Classer les produits par catégorie.
- Consulter les quantités disponibles.
- Enregistrer les fournitures reçues dans la réserve.
- Enregistrer les fournitures distribuées aux employés.
- Mettre à jour automatiquement le stock après chaque mouvement.
- Empêcher les sorties supérieures à la quantité disponible.
- Repérer les produits en stock faible ou en rupture.
- Conserver l’historique des opérations et leur auteur.
- Enregistrer les coordonnées des fournisseurs.
- Répartir les fonctionnalités selon le rôle de l’utilisateur.

## Technologies prévues

| Technologie | Utilisation |
|---|---|
| HTML5 | Structure des pages |
| CSS3 | Personnalisation de l’interface |
| Bootstrap | Mise en page responsive et composants |
| JavaScript | Interactions, formulaires, filtres et aperçus des photos |
| PHP | Traitements côté serveur |
| MySQL | Stockage des données |
| PDO | Accès à la base de données |

L’application sera organisée selon une architecture **MVC (Modèle - Vue - Contrôleur)**.

## Profils utilisateurs

### Administrateur

L’administrateur organise les données de l’application et supervise le stock.

Il peut :

- Se connecter.
- Consulter un tableau de bord.
- Consulter les produits et leurs quantités disponibles.
- Rechercher et filtrer les produits.
- Consulter le détail d’un produit.
- Ajouter et modifier les fiches des produits.
- Archiver un produit dont le stock est à zéro.
- Réactiver un produit archivé.
- Supprimer un produit qui ne possède aucun mouvement.
- Gérer les catégories.
- Ajouter et modifier les fournisseurs.
- Supprimer un fournisseur qui n’est associé à aucun mouvement.
- Consulter l’historique des entrées et des sorties.
- Consulter les produits en stock faible ou en rupture.
- Créer les comptes des magasiniers.
- Activer ou désactiver un compte magasinier.
- Modifier son profil et son mot de passe.
- Se déconnecter.

L’administrateur ne saisit pas les entrées et les sorties de stock. Ces opérations sont réalisées par le magasinier.

### Magasinier

Le magasinier gère les opérations quotidiennes de la réserve.

Il peut :

- Se connecter.
- Consulter son tableau de bord.
- Consulter les produits et leurs quantités disponibles.
- Rechercher et filtrer les produits.
- Consulter le détail d’un produit.
- Enregistrer une entrée de stock.
- Sélectionner un fournisseur lors d’une entrée, si nécessaire.
- Enregistrer une sortie de stock.
- Indiquer le motif d’un mouvement.
- Consulter l’historique des entrées et des sorties.
- Consulter les produits en stock faible ou en rupture.
- Modifier son profil et son mot de passe.
- Se déconnecter.

Le magasinier ne peut pas modifier les fiches des produits, gérer les catégories, gérer les fournisseurs ou créer des comptes utilisateurs.

### Fournisseurs et employés de l’entreprise

Les fournisseurs livrent les fournitures. Leurs coordonnées sont enregistrées par l’administrateur, mais ils ne disposent pas de compte de connexion.

Les employés utilisent les fournitures distribuées par le magasinier. Ils ne disposent pas non plus de compte dans l’application.

Le destinataire d’une sortie peut être précisé dans son motif, par exemple : « Fournitures remises à l’équipe de préparation des colis ».

## Fonctionnalités principales

### Connexion et accès à l’application

StockPilot est une application interne.

Une seule page de connexion est prévue pour l’administrateur et les magasiniers.

Après authentification, l’utilisateur accède à un tableau de bord adapté à son rôle.

Les comptes des magasiniers sont créés par l’administrateur. Aucune inscription publique n’est prévue.

Un compte désactivé ne peut plus accéder aux fonctionnalités protégées. Ses anciens mouvements restent conservés.

### Catalogue des produits

Les produits correspondent aux fournitures d’emballage présentes dans une seule réserve.

Exemples :

| Catégorie | Produits |
|---|---|
| Cartons | Carton petit format, carton moyen format, carton grand format |
| Enveloppes | Enveloppe matelassée, pochette d’expédition |
| Protection | Rouleau de papier bulle, paquet de papier de calage |
| Fermeture | Rouleau de ruban adhésif |
| Étiquetage | Paquet d’étiquettes, rouleau d’étiquettes « Fragile » |

Chaque produit possède :

- Une référence unique.
- Un nom.
- Une description.
- Une photo facultative.
- Une catégorie.
- Une unité de comptage.
- Un seuil d’alerte.
- Un état actif ou archivé.
- Une date de création.

L’unité de comptage précise ce que représente une quantité : unité, paquet, rouleau ou boîte.

Les quantités sont toujours des nombres entiers. Par exemple, un rouleau de papier bulle est compté comme un rouleau entier ; sa longueur restante n’est pas suivie.

La liste des produits permet de rechercher par nom ou référence et de filtrer par catégorie, état du produit et situation du stock.

### Détail d’un produit

La fiche détaillée présente :

- La photo du produit, si elle existe.
- Sa référence et son nom.
- Sa description.
- Sa catégorie.
- Son unité de comptage.
- Sa quantité disponible.
- Son seuil d’alerte.
- Sa situation de stock.
- Son état actif ou archivé.
- Ses derniers mouvements.

Pour un produit actif, le magasinier peut accéder aux formulaires d’entrée et de sortie depuis cette fiche.

L’administrateur peut accéder au formulaire de modification.

### Gestion des catégories

Les catégories permettent d’organiser les produits.

Une catégorie possède un nom unique et une description facultative.

L’administrateur peut ajouter, modifier ou supprimer une catégorie.

Une catégorie ne peut être supprimée que si aucun produit, actif ou archivé, ne lui est associé.

Chaque produit appartient à une seule catégorie. Une catégorie peut regrouper plusieurs produits.

### Gestion des fournisseurs

Une fiche fournisseur contient :

- Le nom de l’entreprise.
- Le nom du contact, facultatif.
- Le téléphone.
- L’adresse e-mail.
- L’adresse, facultative.

Les fournisseurs sont associés aux entrées de stock lorsqu’une livraison est enregistrée.

Un même produit peut être reçu de différents fournisseurs au fil du temps. Le fournisseur est donc renseigné sur l’entrée concernée.

Un fournisseur associé à au moins un mouvement ne peut pas être supprimé.

Les commandes, les factures et les paiements fournisseurs ne sont pas gérés dans l’application.

### Enregistrement d’une entrée

Une entrée correspond à l’arrivée de fournitures dans la réserve.

Le magasinier renseigne :

- Le produit.
- La quantité reçue.
- Le fournisseur, facultatif.
- Le motif de l’entrée.
- Une remarque facultative.

Exemples de motifs : livraison, stock initial ou correction d’une saisie.

La date, l’heure et l’auteur sont enregistrés automatiquement.

Une entrée augmente la quantité disponible.

**Exemple :**

- Stock avant l’entrée : 30 cartons.
- Quantité reçue : 20 cartons.
- Stock après l’entrée : 50 cartons.

Chaque entrée concerne un seul produit. Si une livraison contient plusieurs produits, une entrée est enregistrée pour chaque produit.

### Initialisation du stock

Un nouveau produit possède un stock de zéro.

Pour enregistrer les fournitures déjà présentes dans la réserve, le magasinier saisit une première entrée avec le motif « Stock initial ».

La quantité ne se renseigne pas directement dans le formulaire de création du produit.

### Enregistrement d’une sortie

Une sortie correspond à la distribution de fournitures aux employés.

Le magasinier renseigne :

- Le produit.
- La quantité distribuée.
- Le motif de la sortie.
- Une remarque facultative.

Exemple de motif : « Fournitures remises à l’équipe de préparation ».

La date, l’heure et l’auteur sont enregistrés automatiquement.

Une sortie diminue la quantité disponible.

**Exemple :**

- Stock avant la sortie : 50 cartons.
- Quantité distribuée : 12 cartons.
- Stock après la sortie : 38 cartons.

Aucun fournisseur n’est associé à une sortie.

### Vérification des quantités

Avant d’enregistrer un mouvement, l’application vérifie que :

- Le produit existe et est actif.
- La quantité saisie est un entier strictement positif.
- Le motif est renseigné.
- Le stock est suffisant lorsqu’il s’agit d’une sortie.

Une sortie supérieure à la quantité disponible est refusée.

La disponibilité est vérifiée à nouveau au moment de l’enregistrement pour empêcher un stock négatif, y compris lorsque plusieurs magasiniers enregistrent des sorties simultanément.

### Calcul du stock

La quantité disponible correspond au total des entrées diminué du total des sorties.

**Stock disponible = total des entrées − total des sorties.**

Le stock évolue uniquement par l’enregistrement des mouvements. Il ne peut pas être modifié librement depuis la fiche du produit.

L’enregistrement du mouvement et la mise à jour du stock doivent rester cohérents : une opération ne doit pas être enregistrée partiellement.

### Alertes de stock

Chaque produit possède un seuil d’alerte défini par l’administrateur.

L’application calcule sa situation :

| Situation | Condition |
|---|---|
| Stock suffisant | La quantité disponible est supérieure au seuil |
| Stock faible | La quantité est supérieure à zéro et inférieure ou égale au seuil |
| Rupture de stock | La quantité disponible est égale à zéro |

Les alertes apparaissent dans le tableau de bord, la liste des produits et leur fiche détaillée.

Elles sont actualisées automatiquement après les mouvements. Aucune notification par e-mail ou SMS n’est prévue.

### Historique des mouvements

L’historique rassemble les entrées et les sorties.

Chaque mouvement présente :

- La date et l’heure.
- Le produit.
- Le type : entrée ou sortie.
- La quantité.
- Le fournisseur éventuel pour une entrée.
- Le motif.
- La remarque éventuelle.
- Le magasinier ayant enregistré l’opération.

L’historique peut être filtré par produit, type de mouvement et période.

Les mouvements enregistrés ne peuvent pas être modifiés ou supprimés.

### Correction d’une erreur

Une erreur est corrigée par un nouveau mouvement de sens inverse, accompagné d’un motif explicite.

**Exemple :**

Une sortie de 8 cartons a été saisie alors que seulement 5 cartons ont été distribués.

Le magasinier enregistre une entrée de 3 cartons avec un motif précisant l’erreur corrigée.

Le stock redevient correct et les opérations restent visibles dans l’historique.

Les mouvements de correction respectent les mêmes contrôles de quantité que les autres mouvements.

### Archivage des produits

Un produit qui n’est plus utilisé peut être archivé par l’administrateur lorsque son stock est à zéro.

Un produit archivé :

- Conserve ses informations et son historique.
- N’est plus proposé dans les formulaires d’entrée et de sortie.
- Reste consultable à l’aide du filtre des produits archivés.
- Peut être réactivé par l’administrateur.

L’unité de comptage d’un produit ne peut plus être changée après son premier mouvement, afin de conserver des quantités cohérentes.

Un produit peut être supprimé uniquement s’il ne possède aucun mouvement.

### Gestion des comptes magasiniers

L’administrateur crée un compte magasinier en renseignant :

- Le nom.
- Le prénom.
- L’adresse e-mail.
- Un mot de passe initial.
- L’état actif ou désactivé.

Le mot de passe initial est communiqué au magasinier, qui peut le modifier depuis son profil.

La désactivation bloque l’accès sans supprimer le compte ni les mouvements enregistrés par celui-ci.

### Gestion du profil

Chaque utilisateur peut modifier :

- Son nom.
- Son prénom.
- Son adresse e-mail.
- Son mot de passe.

L’adresse e-mail doit rester unique parmi les comptes enregistrés.

La modification du mot de passe nécessite le mot de passe actuel et la confirmation du nouveau.

### Tableaux de bord

Les tableaux de bord présentent notamment :

- Le nombre de produits actifs.
- Le nombre de produits en stock faible.
- Le nombre de produits en rupture.
- Les derniers mouvements.
- Les fournitures à réapprovisionner.

Le tableau de bord du magasinier propose des accès directs à l’enregistrement d’une entrée et d’une sortie.

Celui de l’administrateur propose des accès à la gestion des produits et aux autres fonctions d’administration.

Les alertes concernent les produits actifs.

### Limites fonctionnelles

Cette version concerne une seule entreprise et une seule réserve.

Elle ne prévoit pas :

- De vente de fournitures.
- De paiement ou de facturation.
- De gestion des commandes fournisseurs.
- De gestion des colis et des livraisons de l’entreprise.
- De demandes de fournitures en ligne par les employés.
- De compte pour les fournisseurs ou les équipes.
- De gestion de plusieurs entrepôts.
- De suivi des quantités partielles d’un rouleau ou d’un paquet.
- De gestion des lots ou des dates de péremption.
- De lecture de codes-barres.
- De notifications automatiques par e-mail ou SMS.

## Pages de l’application

### Partie publique

| Page | Contenu |
|---|---|
| Connexion | Authentification de l’administrateur et des magasiniers |

Aucune page d’inscription publique n’est prévue.

### Pages communes aux utilisateurs connectés

| Page | Contenu |
|---|---|
| Tableau de bord | Indicateurs, alertes et derniers mouvements, avec des accès adaptés au rôle |
| Liste des produits | Recherche, filtres, quantités et situations de stock |
| Détail d’un produit | Informations, photo, quantité, seuil et derniers mouvements |
| Historique des mouvements | Entrées et sorties avec leurs informations et leurs filtres |
| Mon profil | Modification des coordonnées et du mot de passe |

Les pages communes utilisent une structure cohérente. Les boutons et les accès sont adaptés aux droits de l’utilisateur connecté.

### Pages réservées au magasinier

| Page | Contenu |
|---|---|
| Enregistrer une entrée | Produit, quantité, fournisseur éventuel, motif et remarque |
| Enregistrer une sortie | Produit, quantité disponible, quantité distribuée, motif et remarque |

### Pages réservées à l’administrateur

| Page | Contenu |
|---|---|
| Ajouter / modifier un produit | Référence, nom, description, photo, catégorie, unité et seuil d’alerte |
| Gestion des catégories | Liste, ajout, modification et suppression des catégories inutilisées |
| Gestion des fournisseurs | Coordonnées et actions de gestion |
| Ajouter / modifier un fournisseur | Informations de l’entreprise et coordonnées du contact |
| Gestion des magasiniers | Liste des comptes et activation ou désactivation |
| Ajouter un magasinier | Création du compte et définition du mot de passe initial |

Les formulaires de modification reprennent les formulaires d’ajout avec les informations existantes préremplies.

L’archivage, la réactivation et la suppression autorisée des produits sont accessibles depuis leur gestion, sans page séparée.

## Règles de fonctionnement

- L’application concerne une seule entreprise et une seule réserve.
- Les comptes possèdent le rôle administrateur ou magasinier.
- Les fournisseurs et les équipes de l’entreprise ne possèdent pas de compte.
- Une adresse e-mail ne peut être utilisée que par un seul compte.
- Seuls les utilisateurs actifs peuvent accéder à l’application.
- L’administrateur gère les données de référence et les comptes.
- Seul un magasinier actif peut enregistrer une entrée ou une sortie.
- Chaque produit possède une référence unique.
- Chaque produit appartient à une seule catégorie.
- Chaque produit possède une unité de comptage.
- Les quantités sont exprimées en nombres entiers.
- Le seuil d’alerte est un entier positif ou nul.
- Un nouveau produit possède un stock de zéro.
- Le stock initial est enregistré par une entrée.
- Chaque mouvement concerne un seul produit et possède un seul auteur.
- Chaque mouvement possède une date et une heure enregistrées automatiquement.
- La quantité d’un mouvement est strictement positive.
- Le motif d’un mouvement est obligatoire.
- Une entrée peut être associée à un fournisseur.
- Une sortie ne peut pas être associée à un fournisseur.
- Une entrée augmente le stock et une sortie le diminue.
- Une sortie ne peut pas dépasser la quantité disponible.
- Le stock ne peut jamais être négatif.
- Les sorties simultanées ne doivent pas permettre de dépasser le stock disponible.
- Les mouvements enregistrés ne peuvent pas être modifiés ou supprimés.
- Une erreur est corrigée par un mouvement inverse avec un motif explicite.
- Un produit archivé ne peut pas recevoir de nouveau mouvement.
- Un produit ne peut être archivé que si son stock est à zéro.
- L’administrateur peut réactiver un produit archivé.
- Un produit ayant au moins un mouvement ne peut pas être supprimé.
- L’unité de comptage d’un produit ayant des mouvements ne peut plus être modifiée.
- Une catégorie associée à un produit ne peut pas être supprimée.
- Un fournisseur associé à un mouvement ne peut pas être supprimé.
- La désactivation d’un magasinier conserve son compte et ses mouvements.
- Les droits d’accès sont vérifiés côté serveur.

## Interface et sécurité prévues

- Interface responsive adaptée aux ordinateurs, tablettes et téléphones.
- Navigation cohérente entre les pages.
- Affichage clair des quantités et des alertes.
- Distinction visuelle entre les entrées et les sorties.
- Validation des données côté client et côté serveur.
- Vérification du stock au moment d’enregistrer une sortie.
- Enregistrement cohérent du mouvement et de la quantité disponible.
- Prévention des stocks négatifs lors d’opérations simultanées.
- Stockage des mots de passe par hachage.
- Requêtes préparées avec PDO.
- Contrôle des rôles et des droits d’accès.
- Protection des formulaires contre les requêtes non autorisées (CSRF).
- Échappement des contenus affichés pour prévenir les injections de scripts (XSS).
- Vérification du type et de la taille des photos envoyées.

## Exemple de parcours utilisateur

1. L’administrateur se connecte à StockPilot.
2. Il crée la catégorie « Cartons ».
3. Il ajoute le produit « Carton petit format », avec une référence, une photo, l’unité « unité » et un seuil d’alerte de 20.
4. Il enregistre les coordonnées du fournisseur.
5. Le magasinier se connecte avec son compte.
6. Il réceptionne 100 cartons et enregistre une entrée de 100.
7. La quantité disponible passe à 100.
8. Il remet 30 cartons aux employés et enregistre une sortie de 30.
9. La quantité disponible passe à 70.
10. L’administrateur consulte le stock et retrouve les deux opérations dans l’historique.
11. Lorsque le stock atteint 20 cartons ou moins, le produit apparaît en stock faible.
12. Une nouvelle livraison est enregistrée par le magasinier pour réapprovisionner la réserve.

## Méthodologie de travail

Le projet est développé en suivant les phases ci-dessous. Chaque phase produit un ou plusieurs livrables, rangés dans le dossier correspondant.

| Phase | Livrable | Dossier | Statut |
|---|---|---|---|
| 1. Analyse des besoins | Tableau des besoins priorisés selon la méthode MoSCoW | `Analyse/` | À faire |
| 2. Conception des données | Dictionnaire de données, MCD et MLD en notation Merise | `Conception/` | À faire |
| 3. Maquettage | Maquettes des pages principales en HTML/CSS/Bootstrap, avec JavaScript si nécessaire | `Conception/maquettes/` | À faire |
| 4. Création de la base de données | Scripts SQL de création et d’insertion des données de test | `app/base_de_donnees/` | À faire |
| 5. Développement | Code PHP MVC, accès aux données avec PDO et interfaces | `app/` | À faire |
| 6. Tests | Scénarios de test manuels et vérification des règles de gestion | `Tests/` | À faire |
| 7. Déploiement | Procédure de mise en ligne et plan de retour arrière | `Deploiement/` | À faire |
| 8. Documentation et soutenance | Support de présentation finale | `Documentation/` | À faire |

Chaque phase s’appuie sur la précédente :

- Le MLD sert de base aux scripts SQL.
- Le dictionnaire de données encadre les champs et leur validation.
- Les maquettes définissent l’organisation des interfaces.
- Les règles de gestion servent de référence pour les tests.

Les tests porteront notamment sur :

- Les droits des deux profils.
- L’enregistrement des entrées et des sorties.
- Le calcul des quantités disponibles.
- Le refus des sorties supérieures au stock.
- Les sorties simultanées.
- Les alertes de stock.
- La conservation de l’historique.
- L’archivage des produits.
- La désactivation des comptes.

## Structure du projet

```text
StockPilot/
├── Analyse/
│   └── tableau_besoins_moscow.md
│
├── Maquettes/
│   ├── public/
│   ├── magasinier/
│   └── admin/
│
├── Conception/
│   ├── dictionnaire_donnees.md
│   ├── MCD.md
│   ├── MLD.md
│   └── maquettes/
│       ├── public/
│       ├── commun/
│       ├── magasinier/
│       ├── admin/
│       └── assets/
│           ├── css/
│           ├── js/
│           └── images/
│
├── app/
│   ├── base_de_donnees/
│   │   ├── script_creation.sql
│   │   └── script_insertion.sql
│   ├── config/
│   │   └── connexion.php
│   ├── controleurs/
│   ├── modeles/
│   ├── layouts/
│   ├── assets/
│   │   ├── css/
│   │   ├── js/
│   │   └── images/
│   ├── vues/
│   │   ├── public/
│   │   ├── commun/
│   │   ├── magasinier/
│   │   └── admin/
│   └── index.php
│
├── Tests/
│   └── scenarios_de_test.md
│
├── Deploiement/
│   ├── procedure_deploiement.md
│   └── plan_rollback.md
│
├── Documentation/
│   └── presentation_soutenance.pptx
│
└── README.md
```

Les dossiers sont organisés de la manière suivante :

- `Analyse/` : définition et priorisation des besoins.
- `Maquettes/` : visuels de référence des interfaces.
- `Conception/` : description des données et modèles Merise.
- `Conception/maquettes/` : intégration des maquettes en HTML/CSS/Bootstrap.
- `app/` : code de l’application et scripts de base de données.
- `app/vues/commun/` : vues partagées entre les profils, avec des accès adaptés au rôle.
- `Tests/` : scénarios de vérification des fonctionnalités.
- `Deploiement/` : procédures de mise en ligne et de retour arrière.
- `Documentation/` : support de présentation du projet.

## État du projet

Les fonctionnalités présentées dans ce document constituent le périmètre prévu de l’application.