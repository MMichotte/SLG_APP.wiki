# SLG Classic Cars Web-App - User-Stories

## Avant propos 
Type  de permission d'un utilisateur :
- admin (A)
- direction (D)
- mécanicien (M)

Le mot 'utilisateur' fait référence à un utilisateur connecté (peu importe sa permission).

Toute référence à un élément (véhicule, client, facture, ...) doit pouvoir être cliquable et doit rediriger l'utilisateur vers le détail de l'élément dans l'onglet père de celui-ci. Une flèche `retour` doit permettre un retour en arrière à tout moment. 

>*exemple :* Dans le détail de la facture, je peux cliquer sur le nom du client, ceci me redirige vers la fiche détaillée du client dans l'onglet "clients". Si je clique sur la flèche `retour` je suis redirigé vers le détail de la facture en question. 

Afin de clarifier les choses, les US [^1] ont été classifiées par onglets.


## User Stories

### Générale
* En tant qu'utilisateur non-connecté j'aimerais pouvoir me connecter afin d'avoir accès au fonctionnalités de la web-app. 

* En tant qu'utilisateur j'aimerais avoir un onglet `Clients` afin de pouvoir y gérer tout ce qui concerne mes données clients. 

* En tant qu'utilisateur j'aimerais avoir un onglet `Véhicules` afin de pouvoir y gérer tout ce qui concerne les donées propres aux véhicules enregistrés. 
  
* En tant qu'utilisateur j'aimerais avoir un onglet `Fournisseur` afin de pouvoir y gérer tout ce qui concerne mes données fournisseurs. 

* En tant qu'utilisateur j'aimerais avoir un onglet `Stock` afin de pouvoir y gérer tout ce qui concerne mes articles.

* En tant qu'utilisateur j'aimerais avoir un onglet `Main d'oeuvres` afin de pouvoir y gérer tout ce qui concerne les différents types de main-d'oeuvres. 

* En tant qu'utilisateur j'aimerais avoir un onglet `Devis` afin de pouvoir y gérer tout ce qui concerne mes devis pour mes clients. 

* En tant qu'utilisateur j'aimerais avoir un onglet `Fiches de travail` afin de pouvoir y gérer tout ce qui concerne les fiches de travail distribuées ou à distribuer aux mécaniciens. 

* En tant qu'utilisateur j'aimerais avoir un onglet `Commandes` afin de pouvoir y gérer tout ce qui concerne mes commandes. 

* En tant qu'utilisateur j'aimerais avoir un onglet `Note crédit` afin de pouvoir y gérer tout ce qui concerne les notes de crédits envers mes clients.


### Onglet `Clients`
* En tant qu'utulisateur j'aimerais pouvoir consulter une liste des clients enregistrés sous forme d'un tableau afin d'avoir un résumé des informations de chaque client.

* En tant qu'utilisateur j'aimerais pouvoir ajouter un nouveau client et encoder les informations ci-dessous afin de pouvoir créer une fiche-client de celui-ci.
informations à encoder :
  - Civilité (Madame, Monsieur, Société)
  - Société (si civilité = société) (OBLIGATOIRE)
  - n° TVA 
  - Nom (OBLIGATOIRE)
  - Prénom (OBLIGATOIRE)
  - Adresse (Rue, n°, boîte, CP, Ville, Région ,Pays)
  - Email 
  - Tel Fixe
  - Tel Portable 

* En tant qu'utilisateur j'aimerais pouvoir double-cliquer sur un client afin de pouvoir consulter et modifier toutes ses informations.

* En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des factures émises à l'attention de ce client. 
Éléments devant apparaître dans la synthèse: 
  - véhicule 
  - date de facturation
  - n° de la facture 
  - montant TTC 
  - Règlement

* En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des véhicules qui appartiennes au client :
Éléments devant apparaître dans la synthèse: 
  - n° d'immatriculation
  - marque 
  - modèle

* En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des fiches de travail ouverte qui appartiennes au client :
Éléments devant apparaître dans la synthèse: 
  - n° de la fiche
  - date de création
  - véhicule

* En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des devis qui appartiennes au client :
Éléments devant apparaître dans la synthèse: 
  - n° du devis
  - date de création
  - véhicule

* En tant qu'utilisateur j'aimerais pouvoir rechercher un client sur base de critères tel que le nom, le prénom, la société, n° de TVA et l'adresse email afin de pouvoir retrouver plus facilement un client en particulier.
  
* En tant qu'utilisateur j'aimerais pouvoir supprimer un client de manière définitive afin de ne pas encombrer la liste des clients avec des clients dont je n'ai plus besoin de garder une trâce.

### Onglet `Véhicules`
* En tant qu'utilisateur j'aimerais pouvoir consulter une liste des véhicules enregistrés sous forme d'un tableau afin d'avoir un résumé des informations de chaque véhicule. 

* En tant qu'utilisateur j'aimerais pouvoir ajouter un nouveau véhicule et encoder les informations ci-dessous afin pouvoir garder un trâce de celui-ci.
informations à encoder :
  - n° d'immatriculation 
  - nom du propriétaire (OBLIGATOIRE)
  - marque 
  - modèle 
  - version 
  - carburant 
  - type de carrosserie 
  - couleur 
  - n° de châssis
  - emplacement n° de châssis
  - n° de moteur 
  - date de 1ere mise en circulation
  - cylindrée
  - type de boîte de vitesse
  - zone de commentaire 

* En tant qu'utilisateur j'aimerais pouvoir double-cliquer sur un véhicule afin de pouvoir consulter et modifier toutes ses informations.

* En tant qu'utilisateur j'aimerais pouvoir consulter l'historique de toutes les interventions (factures) sur le véhicule afin de disposer de tous les éléments nécessaire à une éventuelle intervention. 
  
* En tant qu'utilisateur j'aimerais pouvoir rechercher un véhicule sur base de critères tel que le propriétaire, la marque, le modèle, le numéro de châssis et le numéro d'immatriculation afin de pouvoir retrouver plus facilement un véhicule en particulier. 
  
* En tant qu'utilisateur j'aimerais pouvoir supprimer un véhicule de manière définitive afin de ne pas encombrer la liste des véhicules avec des véhicules dont je n'ai plus besoin de garder une trâce. 
  
### Onglet `Fournisseurs`
* En tant qu'utilisateur j'aimerais pouvoir consulter une liste des fournisseurs enregistrés sous forme d'un tableau afin d'avoir un résumé des informations de chaque fournisseur. 

* En tant qu'utilisateur j'aimerais pouvoir ajouter un nouveau fournisseurs et encoder les informations ci-dessous afin pouvoir garder un trâce de celui-ci.
informations à encoder :
  - Société
  - Nom
  - Prénom
  - Adresse (complète)
  - Tel Fixe
  - Tel Commercial 
  - n° TVA
  - Site-web

* En tant qu'utilisateur j'aimerais pouvoir double-cliquer sur un fournisseur afin de pouvoir consulter et modifier toutes ses informations.

* En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des commandes liées à ce fournisseur. 
Éléments devant apparaître dans la synthèse: 
  - n° de commande 
  - date de création
  - montant TTC 
  - statut (passée/réceptionnée) 

* En tant qu'utilisateur j'aimerais pouvoir rechercher un fournisseur sur base de critères tel que le nom de la société et le n° de TVA afin de pouvoir retrouver plus facilement un véhicule en particulier.
  
* En tant qu'utilisateur j'aimerais pouvoir supprimer un fournisseur de manière définitive afin de ne pas encombrer la liste des fournisseur avec des fournisseur dont je n'ai plus besoin de garder une trâce.

### Onglet `Stock`
* En tant qu'utilisateur j'aimerais pouvoir consulter une liste des articles dans mon stock sous forme d'un tableau afin d'avoir un résumé des informations de chaque article. 

* En tant qu'utilisateur j'aimerais pouvoir ajouter un nouvel article et encoder les informations ci-dessous afin pouvoir garder un trâce de celui-ci.
informations à encoder :
  - référence article
  - désignation 
  - prix d'achat (HT)
  - prix vente (HT)
  - prix vente (TTC)
  - marge 
  - Quantité stock 
  - Quantité réservée
  - Quantité dispo 
  - Note 
A noter que l'utilisateur peut soit encoder le prix d'achat HT ainsi que le prix de vente HT afin que la marge soit calculée, soit encoder le prix d'achat HT ainsi que la marge afin que le prix de vente HT soit calculé.

* En tant qu'utilisateur j'aimerais pouvoir double-cliquer sur un article afin de pouvoir consulter et modifier toutes ses informations.
ATTENTION : modifier manuellement la quantité d'un article implique d'ajouter une facture fictive uniquement dans le tableau d'entrées/sorties. 

* En tant qu'utilisateur j'aimerais pouvoir consulter toutes les fiches de travail contenant cet article.
Éléments devant apparaître dans la synthèse: 
  - ???#TODO

* En tant qu'utilisateur j'aimerais pouvoir consulter un récapitulatif des entrées/sorties de stock de cet article.
Pour chaque ligne, les éléments suivant doivent apparaître: 
  - Quantité (+ ou - en fonction de si c'est une entrée ou une sortie)
  - n° de la facture (client ou fournisseur) associée 
  - Prix d'achat/vente 
  - Date de l'ajout
  
* En tant qu'utilisateur j'aimerais pouvoir rechercher un article sur base de critères tel que le nom de le référence de l'article ou sa désignation afin de pouvoir retrouver plus facilement un véhicule en particulier.

* En tant qu'utilisateur j'aimerais pouvoir calculer la valeur de mon stock à tout moment afin de ???#TODO

* En tant qu'utilisateur j'aimerais pouvoir supprimer un article de manière définitive afin de ne pas encombrer la liste des articles avec des articles dont je n'ai plus besoin de garder une trâce ou qui n'existent plus.

  
### Onglet `Main d'oeuvres`
### Onglet `Devis`
### Onglet `Fiches de travail`
### Onglet `Commandes`
### Onglet `Notes de crédit`



[^1]: User Stories