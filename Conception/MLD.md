# Modèle Logique de Données (MLD) — StockPilot

Traduction relationnelle du [MCD](MCD.md), en notation Merise : `TABLE(clé_primaire, attribut, ..., #clé_étrangère)`.

## Règles de passage appliquées

- Chaque entité devient une table ; son identifiant devient la clé primaire.
- L'association APPARTENIR (0,n – 1,1) entre CATEGORIE et PRODUIT se traduit par une clé étrangère `categorie_id`, non nulle, dans la table PRODUIT, côté cardinalité maximale 1.
- Les associations ENREGISTRER (0,n – 1,1) et CONCERNER (0,n – 1,1), toutes deux centrées sur MOUVEMENT_STOCK, se traduisent chacune par une clé étrangère dans la table MOUVEMENT_STOCK.
- L'association FOURNIR (0,n – 0,1) se traduit par une clé étrangère `fournisseur_id`, nullable, dans la table MOUVEMENT_STOCK, côté cardinalité maximale 1.

## Tables

```text
UTILISATEUR (id, nom, prenom, email, mot_de_passe_hash, role, est_actif, date_creation)

CATEGORIE (id, nom, description)

FOURNISSEUR (id, nom, nom_contact, telephone, email, adresse)

PRODUIT (id, reference, nom, description, photo, unite_comptage, seuil_alerte,
         etat, quantite_disponible, date_creation, #categorie_id)

MOUVEMENT_STOCK (id, type, quantite, motif, remarque, date_mouvement,
                  #produit_id, #utilisateur_id, #fournisseur_id)
```

## Détail des clés

| Table | Clé primaire | Clés étrangères |
|---|---|---|
| UTILISATEUR | id | — |
| CATEGORIE | id | — |
| FOURNISSEUR | id | — |
| PRODUIT | id | categorie_id → CATEGORIE(id) |
| MOUVEMENT_STOCK | id | produit_id → PRODUIT(id) ; utilisateur_id → UTILISATEUR(id) ; fournisseur_id → FOURNISSEUR(id) |

## Contraintes complémentaires à prévoir en base

- `UTILISATEUR.email` : contrainte `UNIQUE`.
- `UTILISATEUR.role` : contrainte `CHECK` ou énumération (`ADMINISTRATEUR`, `MAGASINIER`).
- `UTILISATEUR.est_actif` : valeur par défaut vrai.
- `CATEGORIE.nom` : contrainte `UNIQUE`.
- `FOURNISSEUR` : aucune contrainte d'unicité particulière au-delà des clés.
- `PRODUIT.reference` : contrainte `UNIQUE`.
- `PRODUIT.unite_comptage` : contrainte `CHECK` ou énumération (`UNITE`, `PAQUET`, `ROULEAU`, `BOITE`).
- `PRODUIT.etat` : contrainte `CHECK` ou énumération (`ACTIF`, `ARCHIVE`), valeur par défaut `ACTIF`.
- `PRODUIT.seuil_alerte` : contrainte `CHECK >= 0`.
- `PRODUIT.quantite_disponible` : valeur par défaut 0, mise à jour uniquement par l'application lors de l'enregistrement d'un mouvement, jamais saisie dans le formulaire du produit.
- `PRODUIT.categorie_id` : contrainte `NOT NULL`, clé étrangère vers `CATEGORIE`.
- `MOUVEMENT_STOCK.type` : contrainte `CHECK` ou énumération (`ENTREE`, `SORTIE`).
- `MOUVEMENT_STOCK.quantite` : contrainte `CHECK > 0`.
- `MOUVEMENT_STOCK.motif` : contrainte `NOT NULL`.
- `MOUVEMENT_STOCK.produit_id` et `MOUVEMENT_STOCK.utilisateur_id` : contrainte `NOT NULL`.
- `MOUVEMENT_STOCK.fournisseur_id` : nullable ; rempli uniquement lorsque `type = ENTREE`.
- Suppression de `PRODUIT` ou `FOURNISSEUR` interdite si des lignes liées existent dans `MOUVEMENT_STOCK` (`ON DELETE RESTRICT`), conformément à la règle « supprimable seulement sans mouvement associé ».
- Suppression de `CATEGORIE` interdite si des lignes liées existent dans `PRODUIT` (`ON DELETE RESTRICT`), conformément à la règle « catégorie supprimable seulement sans produit associé ».
- Aucune ligne de `MOUVEMENT_STOCK` ne doit être modifiable ni supprimable depuis l'application, conformément à la règle de traçabilité des mouvements.
- L'insertion dans `MOUVEMENT_STOCK` et la mise à jour de `PRODUIT.quantite_disponible` sont réalisées dans une même transaction, afin que la vérification du stock disponible et l'enregistrement du mouvement restent cohérents, y compris lors de sorties simultanées.

Les règles qui ne peuvent pas être exprimées par le schéma relationnel seul (unicité de l'unité de comptage après le premier mouvement, calcul des situations de stock faible ou de rupture, désactivation d'un compte, etc.) restent listées dans le [dictionnaire de données](dictionnaire_donnees.md) et seront vérifiées par l'application.
