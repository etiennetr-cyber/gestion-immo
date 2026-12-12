# Gestion Immo — PWA de gestion locative

Application web progressive (PWA) de gestion locative, conçue pour être installée
comme webapp sur une pile Cozy (https://cozy.io), utilisable sur PC, Android et iPhone.

## Fonctionnalités
- Verrouillage par code PIN à 4 chiffres, un code par utilisateur (paramétrable)
- Accueil : échéancier croisé (révisions IRL, charges copro, taxe foncière, impôts)
- Une pastille par logement (statut, balance, alertes)
- Fiche logement : comptes, locataire (tel/mail en 1 clic), gérance/agence
- Dépense express : pastilles magasins + rubrique fiscale (2042/2044/2072)
- Recette : enregistrement du paiement et génération automatique de quittance
- Travaux : planifiés puis réalisés à la facture
- EDL entrant/sortant : photos par pièce, comparaison côte à côte,
  signature tactile du locataire horodatée, document imprimable
- Back office PC : vue d'ensemble, totaux fiscaux par rubrique et par année,
  gestion des utilisateurs, export/import de la base (JSON)

## Confidentialité
Ce dépôt ne contient AUCUNE donnée personnelle : ni locataires, ni adresses,
ni montants réels. Les données de chaque utilisateur restent dans son Cozy
(pile CouchDB), hors de ce code.

## Licence
MIT — voir LICENSE.

## Utilisation sans Cozy
Ouvrir index.html dans un navigateur ; les données restent dans le stockage
local du navigateur (localStorage). Réglages > Import JSON pour charger une base.
