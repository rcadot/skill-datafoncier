# Fichiers fonciers (FF)

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/ff/ (millésime via `?v=<n>`)
Guide : https://doc-datafoncier.cerema.fr/doc/guide/ff

## 1. Présentation

- Source : application MAJIC de la DGFiP (taxe foncière principalement), retraitée et enrichie par le Cerema pour la DGALN.
- Date de référence : situation au 1er janvier de l'année du millésime (FF 2025 = 1er janvier 2025).
- Couverture : France entière, DROM compris, hors espaces non cadastrés. Géolocalisation à la parcelle.
- Accès : réservé aux ayants droit (État, collectivités, agences d'urbanisme, EPF, SAFER, recherche...) via le PortailDF, sous acte d'engagement DGALN/DGFiP (confidentialité, usage limité aux politiques publiques). Version anonymisée par défaut : nom et adresse des personnes physiques masqués ; version non anonymisée sur demande spécifique.
- Formats : CSV, GeoPackage, SQL (PostgreSQL/PostGIS), API REST pour certaines tables.

### Millésimes (paramètre `?v=`)

| Millésime | v | Millésime | v |
|---|---|---|---|
| 2026 | 16 | 2017 | 7 |
| 2025 | 15 | 2016 | 6 |
| 2024 | 14 | 2015 | 5 |
| 2023 | 13 | 2014 | 4 |
| 2022 | 12 | 2013 | 3 |
| 2021 | 11 | 2012 | 2 |
| 2020 | 10 | 2011 | 1 |
| 2019 | 9 | 2009 | 0 |
| 2018 | 8 | | |

Pas de millésime 2010.

## 2. Tables

URL d'une table : `https://doc-datafoncier.cerema.fr/doc/ff/<table>` ; fiche d'une variable : `https://doc-datafoncier.cerema.fr/doc/ff/<table>/<variable>` (définition, codage, position, millésime d'apparition). Fiches thématiques du guide : `https://doc-datafoncier.cerema.fr/doc/guide/ff/<slug>`.

### Principales
| Table | Contenu | Grain |
|---|---|---|
| `pnb10_parcelle` | Parcelles (137 variables, agrégats des locaux, SUF et droits) | parcelle (`idpar`) |
| `pb0010_local` | Locaux (131 variables) | local (`idlocal`) |
| `proprietaire_droit` | Droits des propriétaires sur leurs biens | droit (`idprodroit`) |

### Secondaires
`lots_locaux` (correspondance lots/locaux), `pb21_pev` (parties d'évaluation), `pb30_pevexoneration`, `pb31_pevexoneration`, `pb36_pevtaxation`, `pb40_pevprincipale` (parties principales d'habitation), `pb50_pevprofessionnelle`, `pb52_pevlissage`, `pb60_pevdependances`, `pdl10_pdl` (propriétés divisées en lots), `pdl20_parcellecomposante`, `pdl30_lots` (lots de copropriété), `pnb21_suf` (subdivisions fiscales), `pnb30_sufexoneration`, `pnb36_suftaxation`.

### Agrégées
| Table | Contenu |
|---|---|
| `TUP` | Table unifiée du parcellaire : parcelles simples, unités foncières (UF), PDL multiparcellaires. Recommandée pour l'urbanisme et la consommation d'espace. |
| `batiment` | Bâtiments fiscaux (`idbat`) |
| `commune`, `section`, `departement`, `region` | Agrégats territoriaux |
| `carroyage100`, `carroyage`, `carreaux_vides` | Carroyage 100 m (SRID 3035) |
| `pdlmp` | Propriétés divisées en lots multiparcellaires |

Toutes les tables ont une clé technique `idpk` (entier). Les clés métier sont listées en section 4.

## 3. Variables clés

### Identifiants et localisation
| Variable | Sens |
|---|---|
| `idpar` | Identifiant parcelle, 14 caractères : code INSEE + code commune absorbée (`ccopre`) + section (`ccosec`) + numéro de plan (`dnupla`) |
| `idlocal` | Identifiant du local (département + numéro invariant `invar`) |
| `idbat` | Identifiant du bâtiment fiscal |
| `idtup` | Identifiant de l'entité TUP (`idpar`, `idpdlmp` ou `iduf`) ; `typetup` = SIMPLE, PDLMP ou UF |
| `idprocpte` | Identifiant du compte communal (compte propriétaire) |
| `idprodroit` | Identifiant d'un droit sur un compte |
| `idpersonne` | Identifiant de personne départementalisé MAJIC3 (table `proprietaire_droit`) |
| `idcom`, `idcomtxt` | Code INSEE et nom de commune |
| `ccodep` | Code département (chaîne, depuis 2009) ; longueur et codage non précisés par sa fiche |
| `iddep` | Code département sur 3 caractères (depuis 2026), présent dans l'ensemble des tables, format SQL uniquement (absent des CSV, GPKG et API). Créé pour distinguer les DOM (971, 972, 973, 974, 976) ; les autres départements sont complétés à gauche (001, 02A, 02B, 059). Fiche : `/doc/ff/pnb10_parcelle/iddep?v=16` |
| `idsec` | Section cadastrale |
| `geompar`, `geomloc` | Contour et localisant de la parcelle ; `geomtup` dans TUP |
| `rnb_id`, `rnb_id_l` | Identifiants du Référentiel national des bâtiments (depuis 2024) |

### Bâti (table `pb0010_local`, agrégats dans `pnb10_parcelle`)
| Variable | Sens et modalités | Fiche guide |
|---|---|---|
| `dteloc` | Forme du local : 1 maison, 2 appartement, 3 dépendances, 4 local commercial ou industriel, 5/6/7 DOM sans descriptif, 8 groupe 4 évaluation tarifaire. Renseignée à 100 % | `dteloc-typologie-du-local` |
| `logh`, `nlogh` | Logement d'habitation : `logh = 't'` si `dteloc` in (1, 2), `dnupev = '001'` et `ccoaff = 'H'`, vide sinon (depuis 2014). Variable à privilégier pour compter les logements. `nloghmais`, `nloghappt` au niveau parcelle | `les-proprietes-baties-local-pev-batiment` |
| `typeloc` | Typologie Cerema. Habitation : 6 caractères (type m/a/z, taille p/m/g/z, ancienneté 1 <1949, 2 1949-1974, 3 1975-1990, 4 1991-2005, 5 2006+, mode d'occupation p/s/v/w/m/z, statut o/p/s/a/z, copropriété m/c/z), ex. `mp1pom`. Dépendances `d?`, activités `e?` (ea, eb, es, ep, ee, ex, eh, ei, em, el, ez) | `typeloc-une-typologie-du-local-complete-proposee-par-le-cerema` |
| `ccthp` | Occupation TH : B meublé, D démoli, G gratuit, L locataire, N dépendance non imposable, P propriétaire, R artisan exonéré, T taxe pro, V vacant, X bail rural. `ccthp_brut` = valeur DGFiP non redressée | `ccthp-occupation-du-local-dhabitation` |
| `loghvac`, `loghvac2a`, `loghvac5a`, `loghvacdeb` | Vacance d'habitation au 1er janvier (`ccthp = 'V'`, `ccoaff = 'H'`, `dnupev = '001'`, `dteloc` 1 ou 2) | idem |
| `rppo_rs` | Résidence principale/secondaire (expérimental) : RPPO, RS, NO (non occupé par le propriétaire), NC (pas un logement), PM (propriétaire moral), MR (mutation récente), INCONNU. Remplace `proba_rprs` depuis 2023 | `rppo_rs-indicateur-de-residence-principale-secondaire` |
| `jannat` / `jannath` | Année de construction brute / harmonisée Cerema. Utiliser `jannath`. 0 = non renseignée. `jannatmin`/`jannatmax` parcellaires : -1 si aucun local, 0 si locaux sans année. Un retard éventuel de `jannatmin` porte sur l'enregistrement de la date dans la base, pas sur la construction | `jannath-annee-de-construction` |
| `slocal` | Surface totale des parties d'évaluation (m²) ; `stoth` surface des pièces d'habitation ; `stotd` dépendances | `slocal-surface-du-local-bati` |
| `npiece_ff`, `npiece_i`, `npiece_p2`, `npiece_soc` | Nombre de pièces selon plusieurs conventions (structure FF, INSEE, promoteurs, sans annexe) | `dnbpdc-nombre-de-pieces` |
| `loghlls` | Logement social repéré par exonération de TFPB : OUI, OUI PROBABLE, NON, NC. Ne couvre que les logements de moins de 25 ans | `loghlls-logement-dhabitation-de-type-logement-social` |
| `typeact` | Type d'activité du local (39 catégories issues de `ccocac`) : MAG1-7, BUR1-3, DEP1-5, ATE1-3, HOT1-5, SPE1-7, ENS1-2, CLI1-4, IND1-2, EXC1. Préférer à `cconlc` | `typeact-type-dactivite-du-local` |
| `cconac` | Code NAF de l'occupant d'un local professionnel | `cconac-code-naf-de-loccupant-dun-local-professionnel` |
| `ccoeva` | Code d'évaluation (repère les locaux industriels, évaluation spécifique) | |
| `dniv`, `dnbniv`, `nbetagemax` | Étage du local, nombre de niveaux et d'étages | `dniv-dbniv-dbetagemax-...` |
| `ctpdl` | Type de propriété divisée en lots (copropriété) | `ctpdl-type-de-propriete-divisee-en-lots-copropriete` |

### Non bâti (table `pnb10_parcelle`, détail dans `pnb21_suf`)
| Variable | Sens |
|---|---|
| `dcntpa` | Contenance fiscale de la parcelle, m², entier, renseignée à 100 %. Préférer à la surface géométrique `sgeom` |
| `cgrnum` | Groupe de nature de culture de la SUF : 1 terres, 2 prés, 3 vergers, 4 vignes, 5 bois, 6 landes, 7 carrières, 8 eaux, 9 jardins, 10 terrains à bâtir, 11 terrains d'agrément, 12 chemin de fer, 13 sol |
| `dcnt01` à `dcnt13` | Surface des SUF par groupe `cgrnum` (m²) |
| `dcntarti` | Surface artificialisée = dcnt07 + dcnt09 + dcnt10 + dcnt11 + dcnt12 + dcnt13 |
| `dcntnaf` | Surface NAF = dcnt01 à dcnt06 + dcnt08 |
| `cgrnumd` | Groupe de culture dominant (seule information cartographiable, les SUF n'étant pas géolocalisées) |

### Propriétaires (table `proprietaire_droit`, combinaisons dans parcelles et locaux)
| Variable | Sens |
|---|---|
| `catpro2`, `catpro3` | Typologie Cerema des propriétaires (121 catégories, 3 niveaux). Niveau 1 (lettre, non présent dans les données) : P public, F professionnels du foncier et de l'immobilier, A foncier NAF, R réseaux, G gestion foncière (SCI, copropriétés), E enseignement et recherche, S santé et social, Z industrie et commerce, L tourisme, culte, culture, sport, M autres personnes morales, X personne physique. Exemples : P1b État français, P5a commune, F1a organisme HLM, F2a/F2b EPF, A4a SAFER, G1a SCI, G2a copropriété, X1a personne physique |
| `typedroit` | Propriétaire ou gestionnaire (regroupement de `ccodro`) |
| `ccodro` | Code du droit réel |
| `ccodem` | Démembrement ou indivision |
| `dnatpr`, `ccogrm` | Nature et groupe de personne morale (codes DGFiP) |
| `ddenom`, `dsiren` | Dénomination ; SIREN des personnes morales privées |
| `locprop` | Localisation du propriétaire par rapport au bien (même commune, département, région, France, outre-mer, étranger), seule information de localisation dans la version anonymisée |
| `ncp`, `ndroit`, `ndroitindi` | Nombre de comptes, de droits, de droits en indivision |

### Mutations et évolutions
| Variable | Sens |
|---|---|
| `jdatat` | Date de l'acte brute (jjmmaaaa) |
| `jdatatv` | Date de dernière mutation harmonisée Cerema (onéreuse ou non : héritage, don, veuvage, séparation compris) |
| `jdatatan` | Année de mutation |
| `dnatcg`, `jdatcgl` | Nature et date du changement d'évaluation fiscale |

## 4. Jointures

| Lien | Clé |
|---|---|
| parcelle -> locaux | `idpar` |
| parcelle/local -> droits | `idprocpte` (puis un ou plusieurs `idprodroit`) |
| local -> bâtiment | `idbat` |
| parcelle -> TUP | `idtup` (ou `idpar_l` de la TUP) |
| local -> PEV | `idlocal` (puis `idpev`) |
| parcelle -> SUF | `idpar` (puis `idsuf`) |
| FF -> DV3F | `idlocal` = `idloc` DV3F ; `idpar` ; `idmutation` côté DV3F |
| FF -> Lovac | `idlocal` (variables FF préfixées `ff_` dans Lovac) |
| FF -> RNB | `rnb_id` |

`catpro2`/`catpro3` dans `pnb10_parcelle` et `pb0010_local` sont des combinaisons de codes séparés par un espace : filtrer avec `LIKE '%F1a%'`, jamais `=`.

## 5. Pièges méthodologiques

Source principale : `principales-limites-des-fichiers-fonciers` et les fiches variables.

### Nature fiscale
- Les définitions fiscales (local, bâtiment, logement, propriétaire) diffèrent des définitions d'urbanisme ou de l'INSEE ; en cas de doute, consulter le BOFIP.
- Ce qui n'est pas imposable est absent ou incomplet : bâtiments publics (mairies, écoles, églises), certains hôpitaux, bâtiments agricoles. Exceptions : logements de fonction, patrimoine de La Poste.
- Données déclaratives et pratiques locales hétérogènes (certaines DRFiP codent l'étage -1 en « 81 »).

### Couverture
- Environ 4 % du territoire métropolitain n'est pas cadastré (voirie publique, eaux du domaine public), plus de 60 % en Guyane. La somme des `dcntpa` d'une commune n'est pas sa surface.
- Des routes nationales ou autoroutes restent parfois cadastrées : les exclure des traitements.
- Le non-cadastré augmente chaque année (une parcelle de route peut sortir du cadastre).

### Fraîcheur et latence
- Base mise à jour en continu puis figée au 1er janvier : locaux anciens jamais mis à jour et locaux récents cohabitent.
- Déclaration d'achèvement sous 90 jours et exonération de 2 ans sur le neuf : sous-estimation des locaux de l'année précédant le millésime de 22 % en moyenne (13 à 34 % selon les régions, 45 % en Corse, jusqu'à 87 % dans les DOM), moins de 5 % l'année suivante.
- Latence très forte sur les locaux d'activité : rester très prudent sur les créations d'activités.
- Les données à faible enjeu fiscal sont peu mises à jour (surface des industries, passage « bois » -> « terres »), contrairement au passage « terres » -> « sol ».

### Bâti
- Locaux industriels : surfaces et caractéristiques peu fiables (repérage via `ccoeva`).
- `dnubat` compte chaque entrée comme un bâtiment ; le bâtiment fiscal ne correspond ni au bâtiment physique ni à celui de la BD TOPO.
- Compter les logements avec `logh`/`nlogh`, pas avec `dteloc` seul ni `ccthp`.
- `dteloc` = 4 englobe des dépendances d'activité et des équipements (antennes, péages) : distinguer avec `typeact`.
- Forme et usage convergent dans les derniers millésimes (`dteloc` modifié lors d'un changement d'usage).
- `jannath` : environ 9 % des locaux sans année, pics artificiels en 1970 et 2002-2003, regrouper par périodes ; locaux détruits absents des anciens millésimes ; date modifiable après réhabilitation lourde.
- `dnatlc` obsolète (plus mise à jour depuis 2019, supprimée en 2022) ; `hlmsem` déconseillée.

### Occupation et vacance
- `ccthp` provient de la taxe d'habitation : environ un an de décalage, taux de renseignement de 70 %. Dégradée depuis 2023, non alimentée en 2025 (suppression de la TH sur les résidences principales). Redressement transitoire 2025 réservé aux ayants droit Lovac.
- Conséquence en 2025 : `ccthp`, positions 4 et 5 de `typeloc`, `rppo_rs` et `loghvac*` sont inutilisables hors ayants droit Lovac.
- Pour la vacance, préférer Lovac (voir `lovac.md`).
- `rppo_rs` est expérimentale et volontairement dégradée ; définition différente de l'INSEE.
- `loghlls` ignore les logements sociaux de plus de 25 ans non exonérés ; RPLS reste la référence ; alternative : `catpro3 LIKE '%F1a%'`.

### Non bâti
- SUF non géolocalisées ; les parcelles bâties de moins de 1 000 m² n'ont souvent pas de SUF distinctes ; surfaces forfaitaires sur certaines parcelles bâties.
- Si la somme des SUF diffère de `dcntpa`, la contenance parcellaire fait référence.
- Golfs classés « sol » depuis 2015 (hausse artificielle de consommation) ; lacs de barrage, camps militaires en « sol » ; carrières non exhaustives en modalité 7.
- Suivi de la renaturation peu fiable.
- À la parcelle, la consommation est sous-estimée par rapport à l'unité foncière (85 % du chiffre UF, corrélation 99 %) : préférer la TUP.
- Parcelles fusionnées, divisées ou transférées entre communes : prudence en comparant des comptes de parcelles entre millésimes.

### Propriétaires
- `idprocpte` unique dans une commune seulement, et modifié sans vente (changement d'adresse, de destinataire) : ne pas l'utiliser pour repérer des mutations (utiliser `jdatatv` ou DV3F).
- Six droits maximum par compte ; au-delà, non comptés.
- `ddenom` non normalisé (« EPF HDF » / « EPF Hauts-de-France ») : grouper sur le nom manque des biens.
- Indivision par défaut entre particuliers (couples) : pour les études, ne retenir souvent que les indivisions successorales ou à trois propriétaires ou plus.
- Interroger les codes plutôt que les libellés `*txt`, susceptibles d'évoluer.
- Frontière public/privé floue (EPA, SEM) : aucun champ unique ; voir le RFP (`rfp.md`).

### Ruptures de série (changelog)
| Millésime | Rupture |
|---|---|
| 2026 | Ajout de `iddep` (département sur 3 caractères) dans toutes les tables SQL. La note des versions ne comporte pas encore d'entrée 2026 (les ajouts de champs y sont suivis par le dictionnaire, non par le changelog) |
| 2025 | Fin de la mise à jour de `ccthp` ; tables nationales (plus départementales), plus d'héritage de tables dans le SQL |
| 2023 | `rppo_rs` remplace `proba_rprs` |
| 2022 | Une seule PEV par local : nombre de locaux de 51 à 73,8 millions ; suppression de `nlochabit`, `nloclog`, `nlocappt`, `dnatlc`, `nloghlm` |
| 2019 | Géolocalisation : passage du PCI vecteur DGFiP à la BD Parcellaire IGN |
| 2018 | `catpro2`/`catpro3` remplacent `codnom`/`typprop` ; refonte des surfaces d'activité (`sprotot`, `sprobati` supprimées) |
| 2017 | Révision des valeurs locatives des locaux professionnels (`toprev`) |
| 2014 | Occupation renseignée à la PEV |

## 6. Format SQL et requêtes types

- Schéma `ff`, tables suffixées par le millésime : `ff.fftp_pnb10_parcelle_2025`, `ff.fftp_pb0010_local_2025`, `ff.ffta_carroyage_etrs89_laea_100m_2025`. Avant 2025, tables départementales : vérifier le contenu de l'archive.
- Import : `CREATE EXTENSION postgis;`, puis `ff_init.sql`, puis les `ff_dxx.sql` via `psql`. Depuis 2025, retyper les géométries : `ALTER TABLE ... ALTER COLUMN geompar TYPE geometry(MultiPolygon, 2154) USING ST_SetSRID(ST_Multi(geompar), 2154)`. SRID 2154 en métropole uniquement (adapter pour les DROM), 3035 pour le carroyage.
- Archives `.7z.001`, `.002`... : décompresser à partir de `.001`. Données dans `1_DONNEES_LIVRAISON`, notice dans `4_METADONNEES_LIVRAISON`.

```sql
-- Logements par commune et type, millésime 2025
SELECT idcom, count(*) FILTER (WHERE dteloc = '1') AS maisons,
       count(*) FILTER (WHERE dteloc = '2') AS appartements
FROM ff.fftp_pb0010_local_2025
WHERE logh = 't'          -- 't' si logement, vide sinon
GROUP BY idcom;

-- Parcelles détenues par un EPF
SELECT idpar, dcntpa, catpro3
FROM ff.fftp_pnb10_parcelle_2025
WHERE catpro3 LIKE '%F2%';
```

```python
import polars as pl


def logements_par_commune(chemin_csv: str) -> pl.DataFrame:
    """Compte les logements d'habitation par commune à partir de la table des locaux."""
    return (
        pl.scan_csv(chemin_csv, schema_overrides={"idcom": pl.Utf8, "dteloc": pl.Utf8})
        .filter(pl.col("logh") == "t")  # 't' si logement, vide sinon
        .group_by("idcom")
        .agg(pl.len().alias("nb_logements"))
        .collect()
    )
```

Les codes INSEE, `idpar`, `dteloc`, `ccodep`, `iddep` sont des chaînes : toujours les lire en texte pour conserver les zéros initiaux et les codes corses (2A, 2B).

Depuis 2026, filtrer ou joindre par département avec `iddep` en SQL (`WHERE iddep = '059'`, `WHERE iddep = '974'`) : un code sur 3 caractères ne se confond pas entre DOM et métropole. Pour une jointure avec une source dont le code département est sur 2 caractères en métropole (COG, ENAF `iddep`), ne pas présumer le même format : vérifier, puis aligner (par exemple retirer le zéro initial des codes métropolitains). Avant 2026, ou en CSV et GPKG, `iddep` n'existe pas : dériver le département du code INSEE (`idcom`).
