# Pièges transverses aux données Datafoncier

## Millésime et date de référence
- Les produits issus des Fichiers fonciers (FF, RFP, Lovac, CoproFF, Fusac, Indicateurs Logement) décrivent une situation au 1er janvier du millésime. Un millésime N reflète donc l'année N-1 achevée, avec une latence de déclaration supplémentaire sur le bâti récent.
- DV3F est diffusé par versions (par exemple `2026-1`), mises à jour au moins une fois par an, et non par millésimes au 1er janvier. Ses derniers trimestres sont incomplets.
- La consommation ENAF est un flux entre deux millésimes FF. La dernière année est sous-estimée.
- Toujours indiquer le millésime ou la version utilisée et consulter la note des versions avant une comparaison temporelle.

## Nature fiscale des données
- Toutes les données sont d'origine fiscale (DGFiP) : elles décrivent ce qui est imposé ou déclaré, non l'usage réel. Ce qui est exonéré ou non imposable (équipements publics, bâtiments agricoles, non-cadastré) est absent ou incomplet.
- Les définitions (logement, bâtiment, propriétaire, vacance, résidence secondaire) diffèrent de celles de l'INSEE : ne pas comparer les niveaux, au mieux les tendances.

## Ruptures liées à la suppression de la taxe d'habitation
- Depuis 2023, l'occupation des logements n'est plus alimentée par la TH mais par les déclarations GMBI. En 2025, `ccthp` n'est plus mis à jour dans les FF. Les variables dérivées (`loghvac*`, `rppo_rs`, positions d'occupation de `typeloc`) deviennent inutilisables hors redressement réservé aux ayants droit Lovac. Millésime 2025 : `ccthp` et la vacance sont signalés comme non fiables depuis la fin de la taxe d'habitation.
- Lovac connaît une rupture de série en 2024.

## Accès, confidentialité, anonymisation
- FF, DV3F, RFP, Lovac, CoproFF (version Cerema), Fusac, Indicateurs Logement détaillés, ENAF infra-communal : réservés aux ayants droit via le PortailDF, sous acte d'engagement (usage limité aux politiques publiques, confidentialité, pas de levée de l'anonymisation par croisement).
- Open data : ENAF communal et carroyé, Cartofriches. Les Indicateurs Logement ne sont pas en open data : un ayant droit obtient les indicateurs détaillés sur son territoire et des indicateurs secrétisés ailleurs. DVF brut est ouvert au public depuis avril 2019, DV3F ne l'est pas.
- Personnes physiques anonymisées (nom remplacé par « X »). Personnes morales restituées en clair.
- Ne jamais publier de données à la parcelle ou au propriétaire personne physique hors du cadre de l'acte d'engagement.
- Documentation sous licence Creative Commons BY-NC-SA.

## Identifiants et types
- Les codes INSEE, `idpar`, `idlocal`, `ccodep`, `iddep`, `dteloc`, `ccthp` sont des chaînes : les lire en texte (zéros initiaux, 2A/2B).
- FF 2026 et suivants : `iddep` code le département sur 3 caractères (`059`, `02A`, `974`). Vérifier le format du code département de chaque source avant une jointure.
- Recaler les géographies sur le COG du millésime (ENAF 2011-2025 : COG 2025, `epci25`).
- `catpro2`/`catpro3` agrégés aux parcelles et locaux contiennent plusieurs codes : filtrer avec `LIKE`.
- Interroger les codes plutôt que les libellés `*txt`, susceptibles de changer.

## Unités
- FF : surfaces en m² (`dcntpa`, `slocal`, `dcnt*`).
- ENAF `table_commune` : flux en hectares, `surfcom2025` en m². Connecteur MCP ENAF : totaux en hectares, détail annuel en m². Outils MCP communes : surface en hectares.
- DV3F : `valeurfonc` en euros TTC courants. Convertir en euros constants pour comparer des années.

## Projections
- Lambert 93 (EPSG:2154) en métropole, projections locales dans les DROM, ETRS89-LAEA (EPSG:3035) pour le carroyage.

## Bonnes pratiques
- Vérifier toute modalité absente des références sur la fiche variable en ligne (`/doc/<produit>/<table>/<variable>`).
- Privilégier les variables harmonisées Cerema (`jannath`, `jdatatv`, `logh`, `typeact`, `catpro3`) aux variables brutes DGFiP.
- Pour les études d'urbanisme, raisonner à l'unité foncière (table `TUP`) plutôt qu'à la parcelle.
- La communauté d'échange Datafoncier se trouve sur Expertises Territoires.
