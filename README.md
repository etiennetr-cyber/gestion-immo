# Gestion Immo — PWA de gestion locative

Application web progressive (PWA) de gestion locative, installable comme
webapp sur une pile Cozy (https://cozy.io), utilisable sur PC, Android et iPhone.

## Double mode (v0.4)
- **Mode Cozy** : servie par cozy-stack, l'appli détecte le jeton injecté
  ({{.Token}}) et stocke ses données dans deux doctypes dédiés :
  - `io.github.etiennetr-cyber.immo.base` : un document unique (logements,
    locataires, loyers, dépenses, travaux, utilisateurs/PIN, réglages)
  - `io.github.etiennetr-cyber.immo.edl` : un document par état des lieux
    (photos et signature horodatée incluses)
  Synchronisation automatique : chaque saisie est poussée vers le Cozy.
- **Mode autonome** : ouverte depuis un simple serveur de fichiers, l'appli
  retombe sur localStorage. Réglages > Import/Export JSON.

## Fonctionnalités
- Verrouillage par code PIN à 4 chiffres, un code par utilisateur (paramétrable)
- Échéancier croisé (révisions IRL, charges copro, taxe foncière, impôts)
- Une pastille par logement (statut, balance, alertes)
- Fiche logement : comptes, locataire (tel/mail en 1 clic), gérance/agence
- Dépense express : pastilles magasins + rubrique fiscale (2042/2044/2072)
- Recette : enregistrement du paiement et quittance automatique
- Travaux : planifiés puis réalisés à la facture
- EDL entrant/sortant : photos par pièce, comparaison côte à côte,
  signature tactile du locataire horodatée, document imprimable
- Back office PC : vue d'ensemble, totaux fiscaux par année, gestion PIN

## Confidentialité
Ce dépôt ne contient AUCUNE donnée personnelle. Les données de chaque
utilisateur restent dans SON Cozy (pile CouchDB), hors de ce code.

## Licence
MIT — voir LICENSE.


## Mode hébergé hors Cozy (v0.4.1)

L'application peut se synchroniser avec n'importe quel Cozy sans passer par le store : Réglages → « Se connecter à mon Cozy », flux OAuth2 avec PKCE (client public, sans secret). Enregistrer une fois un client sur son instance (POST /auth/register, token_endpoint_auth_method: none, redirect_uri = URL de l'app), saisir le client_id, et les données synchronisent sur les doctypes de l'app. Sans connexion : mode local (localStorage du navigateur).