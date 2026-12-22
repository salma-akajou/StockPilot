# Analyse des besoins — Méthode MoSCoW

Ce tableau priorise les besoins fonctionnels de StockPilot selon la méthode **MoSCoW** :

- **Must have** : indispensable, sans quoi l'application n'a pas de sens.
- **Should have** : important, mais l'application peut fonctionner en mode dégradé sans lui dans un premier temps.
- **Could have** : confort, apporte de la valeur mais peut être reporté sans bloquer le projet.
- **Won't have** : explicitement hors périmètre de cette version.

## Must have

| N° | Besoin | Justification |
|---|---|---|
| M01 | Connexion unique pour l'administrateur et le magasinier, avec contrôle de rôle | Sans authentification et sans distinction des rôles, aucune des deux parties de l'application n'est protégée ni accessible correctement. |
| M02 | Gestion des produits par l'administrateur (ajout, modification : référence, nom, description, catégorie, unité de comptage, seuil d'alerte) | Cœur du catalogue : sans fiches produits, aucun mouvement de stock n'est possible. |
| M03 | Gestion des catégories (ajout, modification, suppression si aucun produit associé) | Nécessaire pour organiser et retrouver les produits dès la création du catalogue. |
| M04 | Gestion des fournisseurs (ajout, modification, suppression si aucun mouvement associé) | Nécessaire pour associer un fournisseur à une entrée dès la première livraison enregistrée. |
| M05 | Enregistrement d'une entrée de stock par le magasinier (produit, quantité, fournisseur facultatif, motif) | Fonctionnalité centrale ; c'est la seule façon de faire entrer des fournitures dans la réserve, y compris pour le stock initial. |
| M06 | Enregistrement d'une sortie de stock (produit, quantité, motif), avec refus si la quantité dépasse le stock disponible | Fonctionnalité centrale de l'usage quotidien du magasinier. |
| M07 | Calcul automatique et cohérent du stock disponible (total des entrées moins total des sorties), jamais négatif, y compris lors de sorties simultanées | Exigence explicite ; garantit que le stock affiché reste toujours exact et fiable. |
| M08 | Alertes de stock (suffisant, faible, rupture) selon le seuil défini par produit | Besoin explicite ; objectif central de l'application (repérer les produits à réapprovisionner). |
| M09 | Liste des produits avec recherche (nom, référence) et filtres (catégorie, état, situation de stock) | Nécessaire pour retrouver rapidement un produit dès que le catalogue dépasse quelques fiches. |
| M10 | Détail d'un produit (informations, quantité disponible, seuil, situation de stock, derniers mouvements) | Nécessaire pour accéder aux formulaires d'entrée/sortie et de modification depuis un même point. |
| M11 | Historique des mouvements (entrée/sortie, produit, quantité, fournisseur éventuel, motif, auteur, date/heure), non modifiable ni supprimable | Exigence explicite ; garantit la traçabilité complète des opérations de stock. |
| M12 | Archivage d'un produit à stock zéro et réactivation par l'administrateur | Besoin explicite ; permet de retirer un produit obsolète sans perdre son historique. |
| M13 | Suppression d'un produit uniquement s'il ne possède aucun mouvement | Exigence explicite ; protège l'historique des mouvements déjà enregistrés. |
| M14 | Gestion des comptes magasiniers par l'administrateur (création avec mot de passe initial, activation/désactivation) | Aucune inscription publique n'est prévue ; c'est l'unique façon de donner accès à un magasinier. |
| M15 | Modification du profil (nom, prénom, e-mail, mot de passe) avec e-mail unique par compte | Besoin explicite ; garantit des coordonnées à jour et des comptes identifiables sans ambiguïté. |
| M16 | Sécurité de base : requêtes préparées (PDO), hachage des mots de passe, contrôle des rôles et des droits côté serveur, protection CSRF et XSS | Exigences non négociables pour une application de gestion interne avec comptes utilisateurs. |

## Should have

| N° | Besoin | Justification |
|---|---|---|
| S01 | Tableau de bord adapté au rôle (indicateurs, alertes, derniers mouvements, accès directs aux formulaires pour le magasinier) | Facilite le pilotage quotidien, mais la liste des produits et l'historique restent utilisables sans lui dans un premier temps. |
| S02 | Interface responsive (ordinateur, tablette, téléphone) | Important pour un usage en réserve, mais le parcours fonctionne d'abord sur ordinateur. |
| S03 | Distinction visuelle claire entre les entrées et les sorties dans l'historique et les listes | Améliore la lisibilité, mais l'information reste disponible sans ce code couleur. |
| S04 | Vérification du type et de la taille des photos de produits envoyées | Sécurise les dépôts de fichiers, sans être indispensable au suivi du stock lui-même. |

## Could have

| N° | Besoin | Justification |
|---|---|---|
| C01 | Photo d'un produit | Élément de confort visuel ; la fiche produit reste exploitable sans photo. |
| C02 | Remarque facultative sur un mouvement d'entrée ou de sortie | Complète le motif obligatoire, mais n'est pas nécessaire à l'enregistrement du mouvement. |
| C03 | Filtre dédié aux produits archivés dans la liste des produits | Confort de consultation ponctuelle, non nécessaire au suivi quotidien du stock actif. |

## Won't have (hors périmètre de cette version)

| N° | Besoin exclu | Justification |
|---|---|---|
| W01 | Vente de fournitures | L'application suit uniquement un usage interne, sans transaction commerciale. |
| W02 | Paiement ou facturation | Aucune gestion financière n'est prévue dans cette version. |
| W03 | Gestion des commandes fournisseurs | Seules les coordonnées des fournisseurs sont enregistrées, pas leurs commandes. |
| W04 | Gestion des colis et des livraisons de l'entreprise | Hors périmètre ; l'application suit uniquement les fournitures d'emballage, pas l'activité d'expédition elle-même. |
| W05 | Demandes de fournitures en ligne par les employés | Les employés ne possèdent pas de compte dans l'application. |
| W06 | Compte pour les fournisseurs ou les équipes | Seuls l'administrateur et les magasiniers disposent d'un compte. |
| W07 | Gestion de plusieurs entrepôts | Cette version concerne une seule réserve. |
| W08 | Suivi des quantités partielles d'un rouleau ou d'un paquet | Les quantités sont toujours suivies en unités entières. |
| W09 | Gestion des lots ou des dates de péremption | Non prévue pour ce type de fournitures. |
| W10 | Lecture de codes-barres | Non prévue dans cette version. |
| W11 | Notifications automatiques par e-mail ou SMS | Non prévues dans cette version. |
