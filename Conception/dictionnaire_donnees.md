# Dictionnaire de données — StockPilot

Ce dictionnaire liste l'ensemble des données manipulées par l'application, à partir des besoins décrits dans le README et dans l'analyse MoSCoW. Il sert de base au MCD, au MLD et aux scripts SQL.

## UTILISATEUR

Compte de connexion, administrateur ou magasinier.

| Champ | Type | Taille / format | Contraintes | Description |
|---|---|---|---|---|
| id | Entier | — | Clé primaire, auto-incrément | Identifiant unique de l'utilisateur |
| nom | Chaîne de caractères | 50 | Obligatoire | Nom de famille |
| prenom | Chaîne de caractères | 50 | Obligatoire | Prénom |
| email | Chaîne de caractères | 100 | Obligatoire, unique | Adresse e-mail, utilisée pour la connexion |
| mot_de_passe_hash | Chaîne de caractères | 255 | Obligatoire | Mot de passe haché (jamais stocké en clair) |
| role | Énumération | ADMINISTRATEUR, MAGASINIER | Obligatoire | Rôle du compte, détermine les droits d'accès |
| est_actif | Booléen | — | Obligatoire, valeur par défaut vrai | Indique si le compte peut se connecter |
| date_creation | Date et heure | — | Obligatoire, valeur par défaut à la création | Date de création du compte |

## CATEGORIE

Catégorie utilisée pour classer les produits du catalogue.

| Champ | Type | Taille / format | Contraintes | Description |
|---|---|---|---|---|
| id | Entier | — | Clé primaire, auto-incrément | Identifiant unique de la catégorie |
| nom | Chaîne de caractères | 50 | Obligatoire, unique | Nom de la catégorie |
| description | Texte | — | Facultatif | Description de la catégorie |

## FOURNISSEUR

Fournisseur de fournitures d'emballage. Ne dispose pas de compte de connexion.

| Champ | Type | Taille / format | Contraintes | Description |
|---|---|---|---|---|
| id | Entier | — | Clé primaire, auto-incrément | Identifiant unique du fournisseur |
| nom | Chaîne de caractères | 100 | Obligatoire | Nom de l'entreprise |
| nom_contact | Chaîne de caractères | 100 | Facultatif | Nom de la personne à contacter |
| telephone | Chaîne de caractères | 20 | Obligatoire | Numéro de téléphone |
| email | Chaîne de caractères | 100 | Obligatoire | Adresse e-mail |
| adresse | Chaîne de caractères | 255 | Facultatif | Adresse postale |

## PRODUIT

Fiche d'une fourniture d'emballage suivie en stock.

| Champ | Type | Taille / format | Contraintes | Description |
|---|---|---|---|---|
| id | Entier | — | Clé primaire, auto-incrément | Identifiant unique du produit |
| reference | Chaîne de caractères | 30 | Obligatoire, unique | Référence du produit |
| nom | Chaîne de caractères | 100 | Obligatoire | Nom du produit |
| description | Texte | — | Obligatoire | Description du produit |
| photo | Chaîne de caractères | 255 | Facultatif | Chemin ou nom du fichier de la photo |
| unite_comptage | Énumération | UNITE, PAQUET, ROULEAU, BOITE | Obligatoire | Ce que représente une quantité de ce produit |
| seuil_alerte | Entier | — | Obligatoire, positif ou nul | Quantité à partir de laquelle le produit est signalé en stock faible |
| etat | Énumération | ACTIF, ARCHIVE | Obligatoire, valeur par défaut ACTIF | État du produit |
| quantite_disponible | Entier | — | Calculée, jamais saisie directement, valeur par défaut 0 | Quantité actuellement disponible en réserve |
| date_creation | Date et heure | — | Obligatoire, valeur par défaut à la création | Date de création de la fiche produit |
| categorie_id | Entier | — | Obligatoire, clé étrangère vers CATEGORIE | Catégorie à laquelle appartient le produit |

La quantité disponible n'est jamais modifiée directement par l'utilisateur : elle est recalculée automatiquement par l'application à chaque mouvement enregistré (entrée : + quantité ; sortie : − quantité), dans la même opération que l'enregistrement du mouvement, afin de rester exacte même en cas de sorties simultanées.

## MOUVEMENT_STOCK

Entrée ou sortie de fournitures enregistrée par un magasinier.

| Champ | Type | Taille / format | Contraintes | Description |
|---|---|---|---|---|
| id | Entier | — | Clé primaire, auto-incrément | Identifiant unique du mouvement |
| type | Énumération | ENTREE, SORTIE | Obligatoire | Sens du mouvement |
| quantite | Entier | — | Obligatoire, strictement positive | Quantité déplacée |
| motif | Chaîne de caractères | 150 | Obligatoire | Motif du mouvement |
| remarque | Texte | — | Facultatif | Remarque complémentaire |
| date_mouvement | Date et heure | — | Obligatoire, valeur par défaut à la création | Date et heure d'enregistrement du mouvement |
| produit_id | Entier | — | Obligatoire, clé étrangère vers PRODUIT | Produit concerné par le mouvement |
| utilisateur_id | Entier | — | Obligatoire, clé étrangère vers UTILISATEUR | Magasinier auteur du mouvement |
| fournisseur_id | Entier | — | Facultatif, clé étrangère vers FOURNISSEUR, rempli uniquement pour une ENTREE | Fournisseur ayant livré les fournitures |

## Règles de gestion complémentaires

Ces règles ne peuvent pas toutes être exprimées directement dans le schéma relationnel ; elles seront contrôlées par l'application.

- L'adresse e-mail d'un utilisateur est unique parmi tous les comptes, quel que soit le rôle.
- Seul un compte de rôle ADMINISTRATEUR peut gérer les produits, les catégories, les fournisseurs et les comptes magasiniers.
- Seul un compte de rôle MAGASINIER actif peut enregistrer un mouvement de stock ; l'auteur et la date sont enregistrés automatiquement.
- Un mouvement ne peut concerner qu'un produit à l'état ACTIF.
- La quantité d'un mouvement est un entier strictement positif, et son motif est obligatoire.
- Un fournisseur ne peut être renseigné que sur un mouvement de type ENTREE ; aucun fournisseur n'est associé à une SORTIE.
- Une SORTIE est refusée si sa quantité dépasse la quantité disponible du produit ; la vérification du stock et l'enregistrement du mouvement forment une seule opération, afin d'empêcher un stock négatif même en cas de sorties simultanées.
- Un mouvement enregistré ne peut plus être modifié ni supprimé ; une erreur se corrige par un nouveau mouvement de sens inverse, accompagné d'un motif explicite.
- Un nouveau produit est créé avec une quantité disponible de 0 ; le stock initial s'enregistre comme une ENTREE.
- La situation de stock d'un produit se déduit de sa quantité disponible et de son seuil d'alerte : rupture si la quantité est égale à 0, stock faible si elle est supérieure à 0 et inférieure ou égale au seuil, stock suffisant sinon. Elle ne concerne que les produits ACTIF.
- Un produit ne peut être archivé que si sa quantité disponible est à 0 ; un produit archivé ne peut plus recevoir de mouvement, mais son historique reste conservé. L'administrateur peut le réactiver.
- L'unité de comptage d'un produit ne peut plus être modifiée dès qu'il possède au moins un mouvement.
- Un produit ou un fournisseur associé à au moins un mouvement ne peut pas être supprimé.
- Une catégorie associée à au moins un produit, actif ou archivé, ne peut pas être supprimée.
- La désactivation d'un compte magasinier bloque son accès sans supprimer le compte ni les mouvements qu'il a enregistrés.
