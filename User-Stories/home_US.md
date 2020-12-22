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

<ul>
    <li><a href="general_US">Général (G)</a></li>
    <li><a href="vehicules_US">Véhciules (VE)</a></li>
    <li><a href="clients_US">Client (CL)</a></li>
    <li><a href="stock_US">Stock (ST)</a></li>
    <li><a href="main-oeuvres_US">Main d'oeuvres (MO)</a></li>
    <li><a href="fiches-travail_US">Fiches de travail (FT)</a></li>
    <li><a href="factures_US">Factures (FA)</a></li>
    <li><a href="fournisseur_US">Fournisseurs (FO)</a></li>
    <li><a href="commandes_US">Commandes (CO)</a></li>
    <li><a href="devis_US">Devis (DE)</a></li>
    <li><a href="note-credit_US">Notes de crédits (NC)</a></li>
</ul>

## User Stories Triées par priorité
> Les US marquée ont été implémentée. 
1. [ ] G01 - Connexion utilisateur
2. [ ] FA01 - Onglet Factures
3. [ ] FA02 - Consulter les factures 
4. [ ] FA04 - Télécharger la facture en pdf
5. [ ] CL01 - Onglet Clients
6. [ ] CL02 - Consulter liste clients
7. [ ] CL03 - Ajout nouveau client
8.  [ ] VE01 - Onglet Véhicules
9.  [ ] VE02 - Consulter tous les véhicules
10. [ ] VE03 - Ajouter nouveau véhicule
11. [ ] ST01 - Onglet Stock
12. [ ] ST02 - Consulter le stock
13. [ ] ST03 - Ajouter nouvel article dans le stock
14. [ ] //TODO -> fiches de travailles 