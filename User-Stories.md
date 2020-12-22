# User-Stories

## Avant propos 
Type de permission d'un utilisateur :
- comptable (C) 🕵️ :
  - peut uniquement consulter l'ensemble des données
  - peut générer des pdf de factures, ...
- mécanicien (M) 👷‍♂️ :
  - a tout les droits du comptable
  - peut créer/modifier une fiche de travail
  - peut créer/modifier une commande
- direction (D) 👨‍💼 : 
  - peut tout faire.
- admin (A) 👨‍💻 :
  - peut tout faire et a accès aux logs et métriques 


Le mot 'utilisateur' fait référence à un utilisateur connecté (peu importe sa permission).

Afin de clarifier les choses, les User Stories (US) ont été classifiées par famille.
Chaque US est identifiable par un code tel que `AA00` avec `AA`le code de la famille et `00` un numéro. Une liste des US triées par ordre d'importance est disponible à la fin de ce document.

## User Stories

### Générale (G)
* **(G01)** En tant que personne non-connectée j'aimerais pouvoir me connecter afin d'avoir accès au fonctionnalités de la web-app. 

* **(G02)** En tant qu'utilisateur Admin j'aimerais pouvoir créer/ajouter un compte utilisateur de n'importe quel type (A,D,M,C) afin de accorder l'accès à l'application et de donner des droits à certaines personnes.

* **(G03)** En tant qu'utilisateur Admin j'aimerais pouvoir supprimer un compte utilisateur de n'importe quel type (A,D,M,C) afin d'interdire l'accès à l'application et d'enlever des droits à certaines personnes.

* **(G04)** En tant qu'utilisateur Direction j'aimerais pouvoir créer/ajouter un compte utilisateur de type mécanicien et comptable afin de accorder l'accès à l'application et de donner des droits à certaines personnes.

* **(G05)** En tant qu'utilisateur Direction j'aimerais pouvoir supprimer un compte utilisateur de type mécanicien et comptable afin d'interdire l'accès à l'application et d'enlever des droits à certaines personnes.

---

### `Véhicules` (VE)
* **(VE01)** En tant qu'utilisateur j'aimerais avoir un onglet `Véhicules` afin de pouvoir y gérer tout ce qui concerne les donées propres aux véhicules enregistrés. 
  
* **(VE02)** En tant qu'utilisateur j'aimerais pouvoir consulter une liste des véhicules enregistrés sous forme d'un tableau afin d'avoir un résumé des informations de chaque véhicule. 

* **(VE03)** En tant qu'utilisateur j'aimerais pouvoir ajouter un nouveau véhicule et encoder les informations ci-dessous afin pouvoir garder un trâce de celui-ci.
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

* **(VE04)** En tant qu'utilisateur j'aimerais pouvoir double-cliquer sur un véhicule afin de pouvoir consulter et modifier toutes ses informations.

* **(VE05)** En tant qu'utilisateur j'aimerais pouvoir consulter l'historique de toutes les interventions (factures) sur le véhicule afin de disposer de tous les éléments nécessaire à une éventuelle intervention. 
  
* **(VE06)** En tant qu'utilisateur j'aimerais pouvoir rechercher un véhicule sur base de critères tel que le propriétaire, la marque, le modèle, le numéro de châssis et le numéro d'immatriculation afin de pouvoir retrouver plus facilement un véhicule en particulier. 
  
* **(VE07)** En tant qu'utilisateur j'aimerais pouvoir supprimer un véhicule de manière définitive afin de ne pas encombrer la liste des véhicules avec des véhicules dont je n'ai plus besoin de garder une trâce.

---

### `Clients` (CL)
* **(CL01)** En tant qu'utilisateur j'aimerais avoir un onglet `Clients` afin de pouvoir y gérer tout ce qui concerne mes données clients. 
  
* **(CL02)** En tant qu'utilisateur j'aimerais pouvoir consulter une liste des clients enregistrés sous forme d'un tableau afin d'avoir un résumé des informations de chaque client.

* **(CL03)** En tant qu'utilisateur j'aimerais pouvoir ajouter un nouveau client et encoder les informations ci-dessous afin de pouvoir créer une fiche-client de celui-ci.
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

* **(CL04)** En tant qu'utilisateur j'aimerais pouvoir double-cliquer sur un client afin de pouvoir consulter et modifier toutes ses informations.

* **(CL05)** En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des factures émises à l'attention de ce client. 
Éléments devant apparaître dans la synthèse: 
  - véhicule 
  - date de facturation
  - n° de la facture 
  - montant TTC 
  - Règlement

* **(CL06)** En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des véhicules qui appartiennes au client :
Éléments devant apparaître dans la synthèse: 
  - n° d'immatriculation
  - marque 
  - modèle

* **(CL07)** En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des fiches de travail ouverte qui appartiennes au client :
Éléments devant apparaître dans la synthèse: 
  - n° de la fiche
  - date de création
  - véhicule

* **(CL08)** En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des devis qui appartiennes au client :
Éléments devant apparaître dans la synthèse: 
  - n° du devis
  - date de création
  - véhicule

* **(CL09)** En tant qu'utilisateur j'aimerais pouvoir rechercher un client sur base de critères tel que le nom, le prénom, la société, n° de TVA et l'adresse email afin de pouvoir retrouver plus facilement un client en particulier.
  
* **(CL10)** En tant qu'utilisateur j'aimerais pouvoir supprimer un client de manière définitive afin de ne pas encombrer la liste des clients avec des clients dont je n'ai plus besoin de garder une trâce.

---

### `Stock` (ST)
* **(ST01)** En tant qu'utilisateur j'aimerais avoir un onglet `Stock` afin de pouvoir y gérer tout ce qui concerne mes articles.

* **(ST02)** En tant qu'utilisateur j'aimerais pouvoir consulter une liste des articles dans mon stock sous forme d'un tableau afin d'avoir un résumé des informations de chaque article. 

* **(ST03)** En tant qu'utilisateur j'aimerais pouvoir ajouter un nouvel article et encoder les informations ci-dessous afin pouvoir garder un trâce de celui-ci.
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

* **(ST04)** En tant qu'utilisateur j'aimerais pouvoir double-cliquer sur un article afin de pouvoir consulter et modifier toutes ses informations.
ATTENTION : modifier manuellement la quantité d'un article implique d'ajouter une facture fictive uniquement dans le tableau d'entrées/sorties. 

* **(ST05)** En tant qu'utilisateur j'aimerais pouvoir consulter toutes les fiches de travail contenant cet article.
Éléments devant apparaître dans la synthèse: 
  - ???#TODO

* **(ST06)** En tant qu'utilisateur j'aimerais pouvoir consulter un récapitulatif des entrées/sorties de stock de cet article.
Pour chaque ligne, les éléments suivant doivent apparaître: 
  - Quantité (+ ou - en fonction de si c'est une entrée ou une sortie)
  - n° de la facture (client ou fournisseur) associée 
  - Prix d'achat/vente 
  - Date de l'ajout
  
* **(ST07)** En tant qu'utilisateur j'aimerais pouvoir rechercher un article sur base de critères tel que le nom de le référence de l'article ou sa désignation afin de pouvoir retrouver plus facilement un véhicule en particulier.

* **(ST08)** En tant qu'utilisateur j'aimerais pouvoir calculer la valeur de mon stock à tout moment afin de de connaître la valeur de celui-ci.

* **(ST09)** En tant qu'utilisateur j'aimerais pouvoir supprimer un article de manière définitive afin de ne pas encombrer la liste des articles avec des articles dont je n'ai plus besoin de garder une trâce ou qui n'existent plus.

---

### `Main d'oeuvres` (MO)
* **(MO01)** En tant qu'utilisateur j'aimerais avoir un onglet `Main d'oeuvres` afin de pouvoir y gérer tout ce qui concerne les différents types de main-d'oeuvres. 

---

### `Fiches de travail` (FT)
* **(FT01)** En tant qu'utilisateur j'aimerais avoir un onglet `Fiches de travail` afin de pouvoir y gérer tout ce qui concerne les fiches de travail distribuées ou à distribuer aux mécaniciens. 
  
---

### `Factures` (FA)
* **(FA01)** En tant qu'utilisateur j'aimerais avoir un onglet `Factures` afin de pouvoir y gérer tout ce qui concerne les factures.

* **(FA02)** En tant qu'utilisateur j'aimerais pouvoir consulter le détail d'une facture et ce même si la voiture concernée n'appartient plus au client associé à la facture afin d'avoir une preuve comptable. 
  
---

### `Fournisseurs` (FO)
* **(FO01)** En tant qu'utilisateur j'aimerais avoir un onglet `Fournisseur` afin de pouvoir y gérer tout ce qui concerne mes données fournisseurs. 
  
* **(FO02)** En tant qu'utilisateur j'aimerais pouvoir consulter une liste des fournisseurs enregistrés sous forme d'un tableau afin d'avoir un résumé des informations de chaque fournisseur. 

* **(FO03)** En tant qu'utilisateur j'aimerais pouvoir ajouter un nouveau fournisseurs et encoder les informations ci-dessous afin pouvoir garder un trâce de celui-ci.
informations à encoder :
  - Société
  - Nom
  - Prénom
  - Adresse (complète)
  - Tel Fixe
  - Tel Commercial 
  - n° TVA
  - Site-web

* **(FO04)** En tant qu'utilisateur j'aimerais pouvoir double-cliquer sur un fournisseur afin de pouvoir consulter et modifier toutes ses informations.

* **(FO05)** En tant qu'utilisateur j'aimerais pouvoir consulter une synthèse des commandes liées à ce fournisseur. 
Éléments devant apparaître dans la synthèse: 
  - n° de commande 
  - date de création
  - montant TTC 
  - statut (passée/réceptionnée) 

* **(FO06)** En tant qu'utilisateur j'aimerais pouvoir rechercher un fournisseur sur base de critères tel que le nom de la société et le n° de TVA afin de pouvoir retrouver plus facilement un véhicule en particulier.
  
* **(FO07)** En tant qu'utilisateur j'aimerais pouvoir supprimer un fournisseur de manière définitive afin de ne pas encombrer la liste des fournisseur avec des fournisseur dont je n'ai plus besoin de garder une trâce.

---

### `Commandes` (CO)
* **(CO01)** En tant qu'utilisateur j'aimerais avoir un onglet `Commandes` afin de pouvoir y gérer tout ce qui concerne mes commandes. 
  
---
  
### `Devis` (DE)
* **(DE01)** En tant qu'utilisateur j'aimerais avoir un onglet `Devis` afin de pouvoir y gérer tout ce qui concerne mes devis pour mes clients. 

---

### `Notes de crédit` (NC)
* **(NC01)** En tant qu'utilisateur j'aimerais avoir un onglet `Note crédit` afin de pouvoir y gérer tout ce qui concerne les notes de crédits envers mes clients.

## User Stories Triées par priorité
1. G01
