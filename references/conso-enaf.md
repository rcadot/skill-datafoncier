# Consommation d'espaces naturels, agricoles et forestiers (ENAF)

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/conso-enaf/ (millésime 2011-2025, `?v=0`)
Guide : https://doc-datafoncier.cerema.fr/doc/guide/conso-enaf

## 1. Présentation

- Définition : conversion d'un espace NAF en espace urbanisé ; c'est un **flux** (le sol urbanisé est le stock).
- Source : Fichiers fonciers, par comparaison de deux millésimes consécutifs (situations au 1er janvier) ; le flux « 2024-2025 » compare les FF 2024 et 2025. Algorithme Krainbow ; unité de calcul : l'îlot (ensemble stable de parcelles reconstitué dans le temps). Variable FF mobilisée : `dcntarti`.
- Destinations : habitat, activité, mixte, routier, ferroviaire, inconnu (routes et voies ferrées identifiées par croisement avec la BD TOPO ; l'inconnu est redistribué au prorata des usages voisins).
- Usage réglementaire : référence officielle pour la trajectoire ZAN (loi Climat et résilience) et les rapports triennaux ; utiliser le dernier millésime (2011-2025).
- Chaque production annuelle recalcule toute la série depuis 2011.

## 2. Tables

| Table | Accès | Contenu |
|---|---|---|
| `table_commune` | open data (CSV France entière, GPKG métropole et DOM) | Flux annuels et cumuls par commune |
| `table_carroyage` | open data | Données carroyées 1 km² |
| `table_parcelles` | ayants droit FF | Îlots de consommation : surfaces par destination en m², quatre indicateurs de qualité, indice de confirmation (50 à 99) |

## 3. Variables de `table_commune`

| Groupe | Variables |
|---|---|
| Identification | `idcom`, `idcomtxt`, `idreg`, `iddep`, `epci25` (SIREN de l'EPCI, COG 2025), `scot`, libellés `*txt` |
| Zonages | `aav2020`, `cateaav2020`, `taav2017`, `littoral`, `montagne_urba`, `abc` |
| Flux annuels | `nafAAartBB` (total, ex. `naf11art12` = 2011-2012), puis par destination `artAAhabBB`, `artAAactBB`, `artAAmixBB`, `artAArouBB`, `artAAferBB`, `artAAincBB` |
| Cumuls | `naf11art25` (2011-2025), `naf11art21` (2011-2021, période de référence ZAN), cumul 2021-2025, sous-périodes 2016 et 2022 |
| Contexte | `pop`, `men`, `emp` + année (11, 16, 22) ; variations suffixées `1116`, `1622`, `1122` |
| Efficacité | `mepart`, `menhab`, `artpop` + période |
| Surface | `surfcom2025` (m²), `artcom125` (part de la surface communale consommée, %) |

Unités : flux en **hectares** dans `table_commune`, surfaces en **m²** dans `table_parcelles` et dans l'outil MCP. Vérifier systématiquement l'unité avant d'agréger ou de comparer.

`menhab1622` = `men1622` / `art16hab22` × 10 000 : ménages supplémentaires (variation 2016-2022) rapportés à la consommation habitat (2016-2022). Ne pas prendre la consommation totale ni la population.

## 4. Pièges méthodologiques

- Ne pas confondre consommation d'espaces (flux NAF -> urbanisé), artificialisation (définie par l'article 192 de la loi n° 2021-1104 et le décret n° 2022-763) et imperméabilisation (plus restrictive).
- La dernière année (2024-2025) est structurellement sous-estimée : attendre 2 à 3 millésimes avant de la considérer comme stabilisée.
- Ne pas comparer le millésime 2011-2025 au millésime 2011-2024 sur les années communes : retraitements rétroactifs (redatation par année de construction, recouvrement RPG, neutralisation du photovoltaïque au sol, environ 300 ha sur 2011-2022, seuil de 50 m² par îlot, contrôle manuel abaissé à 5 ha).
- Ne pas mélanger deux millésimes de consommation : chacun recalcule la série depuis 2011.
- Ruptures de nommage 2025 : flux 2009-2010 et 2010-2011 supprimés, `nafart0924` devenu `naf11art25`, `epci24` devenu `epci25`, `pop15` devenu `pop11`, `surfcom2024` devenu `surfcom2025`. Mettre à jour les jointures.
- Exclusions : golfs (retraités après la réforme fiscale de 2015), terrains militaires, remembrements, micro-consommations de moins de 50 m². Les carrières sont comptées comme consommées. Sources externes pour carrières : BD CARMA. Pour mines : BD CAMINO.
- Bâtiments agricoles absents des FF (non soumis à la taxe foncière).
- Décalage possible entre consommation réelle et enregistrement fiscal (un lotissement peut être compté au terrassement ou après construction, jusqu'à cinq ans d'écart).
- La renaturation n'est pas mesurée.
- Indice de confirmation (50 à 99) : qualifie une consommation détectée, il ne la décide pas. Un indice fort signale une consommation probable, un indice faible ne prouve pas son absence. Ne pas écrire « indice de confiance » ni le présenter comme une preuve de fiabilité.
- Méthode ENAF : elle mesure la consommation brute partout où elle est détectable, sans distinguer dents creuses et extension. Ne pas lui prêter cette distinction.
- Correction : aucune correction au niveau national. L'utilisateur peut appliquer et documenter une correction locale.
- Ne pas comparer les évolutions des Fichiers fonciers (flux) et de l'OCS GE (stock), ni valider l'un par l'autre : l'OCS GE en dérive en partie. Contrôle externe : Teruti.
- Table des consommations : le séparateur de `l_idparn1` n'est pas documenté. Reste à vérifier si `annee_conso` désigne le début ou la fin du flux.
- Indicateurs d'efficacité calculés seulement si la population, les ménages ou les emplois augmentent et si la consommation est positive ; fragiles pour les petites communes.
- `artcom125` doit se lire avec `naf11art25` (un faible pourcentage peut masquer une forte consommation absolue).
- Fiabilité notée de 5 (très fiable) à 3 (à utiliser avec précaution).

## 5. Accès rapide par le connecteur MCP Datafoncier (s'il est installé)

Si l'environnement dispose du connecteur MCP Datafoncier du Cerema, ses outils donnent la consommation d'espaces sans télécharger la table communale. Outils utiles (état au 1er décembre 2026 ; les noms complets dépendent du client, par exemple préfixés par le nom du connecteur) :

| Outil | Usage | Unités |
|---|---|---|
| `informations_communes(nom, code_departement)` | Code INSEE, surface, population (non datée), EPCI, département, région d'une commune ; `code_departement` départage les homonymes | surface en **ha** |
| `rechercher_epci(nom)` | Code SIREN d'un EPCI à partir de son nom | |
| `communes_epci(code_epci)`, `communes_departement(code_departement)` | Liste des communes d'un territoire | surface en ha |
| `indicateur_consommation_espaces(code, echelle, annee_debut, annee_fin)` | Consommation ENAF ; `echelle` = `communes` (INSEE, 5 caractères), `epci` (SIREN, 9 chiffres), `departements` (2 ou 3 caractères) ou `regions` (2 chiffres) | totaux en **ha**, détail annuel en **m²** |
| `graphique_consommation_espaces`, `carte_consommation_espaces` | Évolution, comparaison ou carte, sans appel préalable à l'indicateur | |

Procédure :
1. Identifier l'échelle (commune, EPCI, département, région).
2. Ne jamais deviner un code : `informations_communes` pour une commune (et le SIREN de son EPCI), `rechercher_epci` pour une intercommunalité. En cas d'homonymes, préciser le département ou demander.
3. Pour un EPCI ou une région, appeler directement l'indicateur à cette échelle plutôt que d'additionner soi-même les communes.
4. Année N = flux du 1er janvier N au 1er janvier N+1. La période de référence de la loi Climat et résilience (2011-2021) correspond donc à `annee_debut = 2011`, `annee_fin = 2020`. Sans période, l'outil renvoie toute la série.
5. Reprendre les `avertissements` utiles et signaler la sous-estimation de la dernière année.

Réponse de `indicateur_consommation_espaces` : `total_periode_ha`, `moyenne_annuelle_ha`, `repartition` (par destination : `habitat`, `activite`, `mixte`, `infrastructures`, `inconnu`, en ha et en %), `annees` (une ligne par année : `total_m2`, `habitat_m2`, `activite_m2`, `mixte_m2`, `infrastructures_m2`, `inconnu_m2`), `derniere_annee_disponible`, `nb_communes_agregees`, `communes_sans_donnees`, `avertissements`. Les destinations détaillent `total_m2` : ne pas les y ajouter. `infrastructures` regroupe a priori routier et ferroviaire.

Millésime servi : l'outil annonce des données depuis 2009 et renvoyait `derniere_annee_disponible = 2023` (flux 2023-2024) au 1er décembre 2026. Il sert donc vraisemblablement un millésime antérieur au 2011-2025, qui a supprimé les flux 2009-2011 et ajouté le flux 2024-2025. Pour un bilan réglementaire, recouper avec `table_commune` du dernier millésime et indiquer la source utilisée.
