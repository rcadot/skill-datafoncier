# DV3F (Demandes de valeurs foncières enrichies par les Fichiers fonciers)

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/dv3f/ (version courante 2026-1, historique de la version 1 à 2026-1)
Guide : https://doc-datafoncier.cerema.fr/doc/guide/dv3f (PDF : `/doc/export/guide/dv3f?use_cache=1`)

## 1. Présentation

- DVF : base DGFiP des transactions immobilières à titre onéreux sur 5 ans glissants (sources FIDJI et MAJIC), ouverte au public depuis avril 2019. Couverture : métropole hors Alsace-Moselle, DROM hors Mayotte.
- DV3F : restructuration de DVF selon le modèle DVF+ et croisement avec les Fichiers fonciers (identifiants compatibles). Apports : caractérisation fine des biens, géolocalisation parcellaire, acheteurs et vendeurs (personnes physiques anonymisées), contexte de la transaction (devenir du bien, typologie).
- Historique : mutations depuis 2010.
- Accès : mêmes conditions que les Fichiers fonciers depuis 2020 (ayants droit, PortailDF). Mise à jour au moins annuelle : utiliser la dernière version.
- Formats : SQL pour toutes les tables ; `mutation` aussi en CSV, GeoPackage et API REST. En SQL, schéma distinct par version (par exemple `dv3f_2026_1`).

## 2. Tables

| Type | Tables |
|---|---|
| Principales | `mutation` (une ligne par mutation), `disposition_parcelle` (état d'une parcelle lors d'une mutation, `iddispopar`), `local` (état d'un local lors de sa mutation, `iddispoloc`), `acheteur_vendeur` (`idachvend`) |
| Secondaires | `adresse`, `adresse_dispoparc`, `adresse_local`, `disposition`, `lot`, `mutation_article_cgi`, `parcelle`, `suf`, `volume` |
| Annexes | `ann_cgi`, `ann_nature_culture`, `ann_type_local`, `ann_typologie`, `ann_typpro` |

`idmutation` est présent dans toutes les tables et sert aux jointures.

## 3. Variables clés de `mutation`

| Groupe | Variables |
|---|---|
| Identifiants | `idmutation` (clé primaire, propre à une version), `idmutinvar` (invariant entre versions, à utiliser pour comparer des millésimes), `idopendata`, `idnatmut`, `codservch`, `refdoc` |
| Dates | `datemut` (date de signature de l'acte), `anneemut`, `moismut` |
| Nature | `libnatmut` (nature de mutation), `vefa` (vente en l'état futur d'achèvement), `nbartcgi`, `l_artcgi` |
| Prix | `valeurfonc` : prix en euros TTC, hors frais de notaire et biens meubles ; frais d'agence inclus seulement si mandat vendeur |
| Localisation | `coddep`, `nbcomm`, `l_codinsee`, `nbsection`, `l_section`, `nbpar`, `l_idpar` (parcelles concernées), `nbparmut`, `l_idparmut` (parcelles mutées) |
| Terrain | `sterr` (somme des SUF mutées, DVF, toujours renseignée, à privilégier), `ffsparc` (contenance cadastrale), `ffsterr` (SUF des FF), `l_dcnt`, `nbsuf` |
| Locaux | `nblocmut`, `l_idlocmut`, `nblocmai`, `nblocapt`, `nblocdep`, `nblocact`, `nbapt1pp`... `nbapt5pp`, `nbmai1pp`... `nbmai5pp` |
| Surfaces bâties | `sbati` (habitable + professionnelle, arrondie au m² inférieur), `sbatmai`, `sbatapt`, `sbatact`, `sapt1pp`..., `smai1pp`..., `ffsbati` (ajoute les dépendances), `ffshab`, `ffsdep`, `ffspro` |
| Ancienneté (FF) | `nblocanc`, `nblocrecen`, `nblocneuf`, `ffancstmin`, `ffancstmax`, `periodecst` |
| Activité, social (FF) | `ffnblocact`, `ffnbactsec`, `ffnbactter`, `fftypact`, `ffnbloch`, `ffnblogsoc` |
| Devenir | `devenir` (changement après vente ; `S` = typologie inchangée, voir section 5), `nbcstloc`, `nbcstmai`, `nbcstapt`, `nbcstact`, `nbcstsoc` (constructions après la vente) et variantes `*4` (sous l'acheteur, 4 ans), `nblocdisp`, `nblocapp`, `nbpardisp`, `nbparapp` |
| Typologie | `codtypbien`, `libtypbien` (typologie GnDVF, jusqu'à 5 niveaux) |
| Acteurs | `l_idv`, `l_nomv`, `codtypprov`, `fiabmaxv`, `rolev` (vendeurs) ; `l_ida`, `l_noma`, `codtypproa`, `fiabmaxa`, `rolea` (acheteurs) |
| Qualité | `filtre` (code d'exclusion ; `0` = mutation sans critère spécifique), `rapatffloc`, `rapatffpar`, `rapatgeom` (rapatriement FF), `batiment`, `nbsite`, `nbsite1km` |
| Terrains à bâtir | `segmtab` : de 1 (peu fiable) à 4 (très fiable), définition large du TAB |
| Géométries | `geompar` (parcelles concernées), `geomparmut` (parcelles mutées), `geomlocmut` (localisants des locaux mutés) |

### Typologie `codtypbien`
- Niveau 1 : bâti / non bâti ; niveau 2 : grandes catégories ; niveau 3 : sous-catégories (activité, occupation du sol) ; niveau 4 : ancienneté des logements ou détail agricole ; niveau 5 : nombre de pièces des appartements.
- Regroupement par préfixe : `121%` = appartements ; exemples : `1113` maison ancienne, `142` bâti d'activité secondaire, `2311` terrain viticole ; `101` et `102` (VEFA, volumes) pas toujours caractérisés.
- Fiable pour le bâti (surtout le logement) ; pour le non bâti, analyse plus fine nécessaire.

### Acheteurs et vendeurs
- Seuls les droits de type « propriétaire » sont retenus.
- `codtypproa`/`codtypprov` : typologie Cerema ; plusieurs classes restituées si les acteurs sont hétérogènes. `X0` = particuliers dans les exemples du guide.
- Personnes physiques anonymisées (nom = X) et regroupées par département sous un même `idachvend` : aucun identifiant individuel.
- Une même structure peut avoir plusieurs `idachvend` : la variable `identite` les relie.
- Informations nulles en cas d'échec du rapatriement FF : les traiter comme absentes.

## 4. Jointures

| Lien | Clé |
|---|---|
| mutation -> tables filles | `idmutation` |
| comparaison inter-versions | `idmutinvar` |
| local DV3F -> local FF | `idloc` (table `local`) = `idlocal` FF ; reconstitué dans 90 à 95 % des cas depuis 2019 |
| parcelle DV3F -> FF | identifiant parcelle (`coddep` + `codcomm` + `prefsect` + `nosect` + `noplan`) = `idpar` |
| mutation -> acteurs | `l_idv`, `l_ida` -> `acheteur_vendeur.idachvend` |

Correspondances détaillées : `/doc/guide/dv3f/correspondance-entre-les-variables-dv3f-et-fichiers-fonciers`.

## 5. Pièges méthodologiques

### Dénombrement
- Une mutation contient 0, 1 ou plusieurs locaux et parcelles : ne jamais supposer un bien par mutation. Compter les mutations sur `idmutation`, les locaux sur `iddispoloc` ou `l_idlocmut`, les parcelles en distinguant mutées et concernées.
- `valeurfonc` vaut pour toute la mutation : agréger au niveau mutation avant de joindre aux parcelles ou aux locaux, sous peine de le compter plusieurs fois.
- Une vente d'appartement rend la parcelle « concernée » sans qu'elle soit « mutée ».
- Mutations complexes absentes (très grandes copropriétés, litiges) : volumes sous-estimés.
- `l_idlocmut` incomplet en cas de délai de remontée, notamment en VEFA.
- 98 % des mutations n'ont qu'une disposition ; raisonner à la mutation, pas à la disposition.
- Lots : ne correspondent pas à des éléments physiques, `nblot` est une estimation, `scarrez` limité aux 5 premiers lots ; travailler sur les locaux. Volumes (2 % des propriétés divisées) : `nbvolmut` estimé.

### Temps
- `datemut` est la date de signature ; prix d'années différentes à exprimer en euros constants.
- Délais d'enregistrement : ne pas analyser l'évolution du semestre précédant la mise à jour DVF utilisée ; les derniers trimestres sont incomplets.
- Pour les analyses d'acteurs ou d'ancienneté, se limiter à la période couverte par les Fichiers fonciers disponibles.

### Prix
- Préférer la médiane à la moyenne ; observer quartiles et déciles.
- `filtre` (fiche `/doc/dv3f/mutation/filtre`) : `0` aucun critère d'exclusion ; `A` adjudication ; `E` échange ; `X` expropriation ; `H` prix nul, 0 ou 1 euro ; `B` appartement avec terrain ; `D` bien revendu le même jour ; `M` biens distants de plus de 1 km ou sur plusieurs communes ; `1` / `5` terrain bâti de plus de 1 ha / 5 ha par local vendu ; `L` bien exceptionnel (logement de plus de 8 pièces, maison de plus de 300 m², appartement de plus de 200 m²) ; `T` transfert entre deux opérateurs de logement social ; `S` mutation à caractère social. Le guide (fiche segments) attribue à `S` le libellé de `T` : se fier à la fiche variable. Contrôler manuellement les prix anormalement élevés.
- `devenir` (fiche `/doc/dv3f/mutation/devenir`) : `S` typologie inchangée ; `M` bien potentiellement transformé ; `A` aménagement ; `C-OL`, `C-OI`, `C-OA`, `C-OM` construction organisée (lotissement, immeuble de rapport, activité, mixte) ; `C-DL`, `C-DA` construction diffuse (logements, autre) ; préfixe `CD-` pour les mêmes cas avec démolition. Le devenir suppose un recul temporel suffisant après la vente.
- Segmenter avant tout calcul de prix (typologie, `devenir`, acteurs, `filtre`, géo-marché, période). Exemple logement : maison ou appartement, `filtre = '0'`, `devenir = 'S'`, particulier à particulier, échelle communale.
- Seuil : plus de 11 biens dans un segment pour parler de segment de marché ; agréger à la commune pour les prix.
- Le choix de la surface (`sbati`, `ffsbati`, Carrez) change le prix au m².
- La typologie ne capte pas tout : un terrain de 5 ha avec maison reste une maison.
- Terrains à bâtir : définition fiscale imparfaite ; utiliser `segmtab` et la fiche `identifier-les-terrains-a-batir-et-analyser-leurs-marches`.

### Couverture
- Pas d'Alsace-Moselle (livre foncier) ni de Mayotte.
- Transactions non onéreuses (dons, successions) absentes : pour les changements de propriétaire de toute nature, utiliser `jdatatv` des FF.

## 6. Requête type

```sql
-- Prix médian au m² des maisons stables vendues entre particuliers, par commune et année
SELECT l_codinsee[1] AS idcom, anneemut,
       count(*) AS nb_mutations,
       percentile_cont(0.5) WITHIN GROUP (ORDER BY valeurfonc / NULLIF(sbati, 0)) AS prix_m2_median
FROM dv3f_2026_1.mutation         -- schéma propre à la version livrée
WHERE codtypbien LIKE '111%'      -- maisons (1113 = maison ancienne) : vérifier dans ann_typologie
  AND filtre = '0' AND devenir = 'S'
  AND nbcomm = 1 AND nblocmai = 1 AND nblocapt = 0 AND nblocact = 0
GROUP BY 1, 2
HAVING count(*) > 11;
```

`filtre` et `devenir` sont documentés ci-dessus ; vérifier les codes exacts de `codtypbien` et `codtypproa`/`codtypprov` dans les tables annexes (`ann_typologie`, `ann_typpro`) ou sur la fiche de la variable (`/doc/dv3f/mutation/<variable>`) avant de figer un filtre.
