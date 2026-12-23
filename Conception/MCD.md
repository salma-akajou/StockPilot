# Modèle Conceptuel de Données (MCD) — StockPilot

Notation Merise. Basé sur le [dictionnaire de données](dictionnaire_donnees.md) et sur les besoins décrits dans le README et l'analyse MoSCoW.

## Entités

### UTILISATEUR

| Propriété | Type |
|---|---|
| id (identifiant) | Entier |
| nom | Chaîne de caractères |
| prenom | Chaîne de caractères |
| email | Chaîne de caractères |
| mot_de_passe_hash | Chaîne de caractères |
| role | Énumération |
| est_actif | Booléen |
| date_creation | Date et heure |

### CATEGORIE

| Propriété | Type |
|---|---|
| id (identifiant) | Entier |
| nom | Chaîne de caractères |
| description | Texte |

### FOURNISSEUR

| Propriété | Type |
|---|---|
| id (identifiant) | Entier |
| nom | Chaîne de caractères |
| nom_contact | Chaîne de caractères |
| telephone | Chaîne de caractères |
| email | Chaîne de caractères |
| adresse | Chaîne de caractères |

### PRODUIT

| Propriété | Type |
|---|---|
| id (identifiant) | Entier |
| reference | Chaîne de caractères |
| nom | Chaîne de caractères |
| description | Texte |
| photo | Chaîne de caractères |
| unite_comptage | Énumération |
| seuil_alerte | Entier |
| etat | Énumération |
| quantite_disponible | Entier |
| date_creation | Date et heure |

### MOUVEMENT_STOCK

| Propriété | Type |
|---|---|
| id (identifiant) | Entier |
| type | Énumération |
| quantite | Entier |
| motif | Chaîne de caractères |
| remarque | Texte |
| date_mouvement | Date et heure |

## Associations et cardinalités

### APPARTENIR — entre CATEGORIE et PRODUIT

Une catégorie peut regrouper plusieurs produits, ou aucun ; un produit appartient à exactement une catégorie.

| Entité | Cardinalité | Lecture |
|---|---|---|
| CATEGORIE | 0,n | Une catégorie regroupe de 0 à n produits |
| PRODUIT | 1,1 | Un produit appartient à exactement 1 catégorie |

### ENREGISTRER — entre UTILISATEUR et MOUVEMENT_STOCK

Un utilisateur peut enregistrer plusieurs mouvements, ou aucun ; un mouvement est enregistré par exactement un utilisateur.

| Entité | Cardinalité | Lecture |
|---|---|---|
| UTILISATEUR | 0,n | Un utilisateur enregistre de 0 à n mouvements |
| MOUVEMENT_STOCK | 1,1 | Un mouvement est enregistré par exactement 1 utilisateur |

### CONCERNER — entre PRODUIT et MOUVEMENT_STOCK

Un produit peut être concerné par plusieurs mouvements, ou aucun ; un mouvement concerne exactement un produit.

| Entité | Cardinalité | Lecture |
|---|---|---|
| PRODUIT | 0,n | Un produit est concerné par 0 à n mouvements |
| MOUVEMENT_STOCK | 1,1 | Un mouvement concerne exactement 1 produit |

### FOURNIR — entre FOURNISSEUR et MOUVEMENT_STOCK

Un fournisseur peut fournir plusieurs mouvements d'entrée, ou aucun ; un mouvement est fourni par au plus un fournisseur, uniquement lorsqu'il s'agit d'une entrée.

| Entité | Cardinalité | Lecture |
|---|---|---|
| FOURNISSEUR | 0,n | Un fournisseur fournit de 0 à n mouvements |
| MOUVEMENT_STOCK | 0,1 | Un mouvement est fourni par 0 ou 1 fournisseur |

## Règles de gestion non représentées par les cardinalités

- Seul un utilisateur de rôle ADMINISTRATEUR peut gérer les produits, les catégories, les fournisseurs et les comptes.
- Seul un utilisateur de rôle MAGASINIER actif peut participer à l'association ENREGISTRER.
- Un produit associé à l'association CONCERNER (au moins un mouvement) ne peut pas être supprimé, et son unité de comptage ne peut plus être modifiée.
- Un fournisseur associé à l'association FOURNIR (au moins un mouvement) ne peut pas être supprimé.
- L'association FOURNIR ne peut exister que pour un mouvement de type ENTREE.
- Les contraintes de valeurs (unicité de l'e-mail, de la référence produit et du nom de catégorie, positivité des quantités, calcul et cohérence de la quantité disponible, etc.) sont détaillées dans le [dictionnaire de données](dictionnaire_donnees.md).
