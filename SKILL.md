---
name: datafoncier
description: Référence sur les données foncières du Cerema documentées sur doc-datafoncier.cerema.fr (Fichiers fonciers MAJIC, DV3F/DVF, Lovac, RFP, CoproFF, Fusac, Indicateurs Logement, Cartofriches, consommation d'espaces ENAF). À utiliser pour choisir une table ou une variable, écrire une requête SQL ou Polars, interpréter un indicateur ou repérer un piège méthodologique sur les parcelles, locaux, logements, propriétaires, mutations, prix immobiliers, vacance, copropriétés, foncier public, zones d'activités, friches, artificialisation ou ZAN (idpar, idlocal, idprocpte, idmutation, catpro3, dteloc, logh, ccthp, jannath, dcntpa, valeurfonc, codtypbien, naf11art21).
---

# Données foncières Datafoncier (Cerema)

Documentation source : https://doc-datafoncier.cerema.fr/ (dictionnaires `/doc/<id>/`, guides `/doc/guide/<id>`, licence CC BY-NC-SA).

## Aiguillage

Lire la référence correspondant à la question avant de répondre. Pour une question qui croise plusieurs produits, lire aussi `references/pieges-transverses.md`.

| Besoin | Produit | Référence | id doc |
|---|---|---|---|
| Parcelles, locaux, logements, bâtiments, propriétaires, occupation du sol fiscale, TUP | Fichiers fonciers | `references/fichiers-fonciers.md` | `ff` |
| Transactions, prix, marchés, acheteurs et vendeurs, terrains à bâtir | DV3F | `references/dv3f.md` | `dv3f` |
| Logements vacants, ZLV | Lovac | `references/lovac.md` | `lovac` |
| Consommation d'espaces NAF, ZAN, outils MCP Datafoncier | Consommation ENAF | `references/conso-enaf.md` | `conso-enaf` |
| Foncier public | RFP | `references/autres-produits.md` | `rfp` |
| Copropriétés, RNIC | CoproFF | `references/autres-produits.md` | `coproff` |
| Zones et terrains d'activités | Fusac | `references/autres-produits.md` | `fusac` |
| Indicateurs communaux sur le logement | Indicateurs Logement | `references/autres-produits.md` | `indiclogt` |
| Friches | Cartofriches | `references/autres-produits.md` | `friches` |

## Règles

1. **Ne rien inventer.** Une table, une variable ou une modalité absente des références doit être vérifiée en ligne avant d'être citée, avec WebFetch sur la fiche concernée :
   - table : `https://doc-datafoncier.cerema.fr/doc/<id>/<table>`.
   - variable : `https://doc-datafoncier.cerema.fr/doc/<id>/<table>/<variable>`.
   - millésime : suffixe `?v=<n>` (FF : `v=0` pour 2009, puis `v=1` pour 2011 jusqu'à `v=16` pour 2026).
   Certaines pages de dictionnaire se chargent dynamiquement. Dans ce cas, il convient de se reporter au guide ou à son export PDF (`/doc/export/guide/<id>?use_cache=1`).
2. **Toujours préciser le millésime** (ou la version DV3F) et vérifier les ruptures de série avant toute comparaison temporelle. Les ruptures majeures sont la suppression de la taxe d'habitation (occupation et vacance, de 2023 à 2025), le passage à une PEV par local en 2022 et la nouvelle typologie des propriétaires en 2018.
3. **Citer la source** : table, variable et URL de la page de documentation mobilisée.
4. **Rappeler les limites pertinentes** : origine fiscale, non-cadastré, latence du bâti récent, anonymisation, sous-estimation des périodes récentes.
5. **Respecter le cadre d'accès** : la plupart des produits sont réservés aux ayants droit (PortailDF, acte d'engagement). Ne pas produire de restitution qui lèverait l'anonymisation des personnes physiques.
6. **Unités** : m² dans les FF et dans le détail annuel du connecteur MCP ENAF, hectares dans la table communale ENAF, dans les totaux du connecteur MCP ENAF et dans les outils MCP communes, euros courants dans DV3F.
7. **Code** : lire les identifiants (codes INSEE, `idpar`, `idlocal`, codes de modalités) comme chaînes de caractères. En Python, utiliser Polars avec des annotations de type et des docstrings en français. En SQL, la cible est PostgreSQL/PostGIS (format de livraison du Cerema).

## Réflexes par question fréquente

- Compter des logements : FF `pb0010_local.logh = 't'` ou `pnb10_parcelle.nlogh`, et non `dteloc` seul ni `ccthp`.
- Typer des propriétaires : `catpro3` (filtre `LIKE` sur les tables parcelles et locaux), foncier public : RFP.
- Repérer une mutation : DV3F pour les ventes onéreuses, FF `jdatatv` pour tout changement de propriétaire, jamais `idprocpte`.
- Calculer un prix : DV3F, médiane, segment homogène de plus de 11 biens, `filtre = '0'`, euros constants.
- Mesurer la vacance : Lovac (`lovac_fil` pour la vacance de plus de 2 ans dans le parc privé) en tendance plutôt qu'en niveau, et non comparable à l'INSEE.
- Mesurer la consommation d'espaces : ENAF dernier millésime (`naf11art21` pour la période de référence ZAN), ou, si le connecteur MCP Datafoncier est disponible, `indicateur_consommation_espaces` après `informations_communes` ou `rechercher_epci`.
- Travailler à l'unité foncière : table `TUP` des FF.

## Reprise

L'état de la collecte documentaire et les pages non encore exploitées figurent dans `memory.md`.
