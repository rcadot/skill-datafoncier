# Autres produits Datafoncier

RFP, CoproFF, Fusac, Indicateurs Logement, Cartofriches. Les dictionnaires de ces produits se chargent dynamiquement : pour la liste exhaustive des variables, consulter la fiche de table en ligne ou l'export PDF du guide (`/doc/export/guide/<id>?use_cache=1`).

---

## RFP : Référentiel foncier présumé public

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/rfp/ ; guide : https://doc-datafoncier.cerema.fr/doc/guide/rfp

- Objet : identifier le foncier « présumé » public (identification, non constat juridique) pour la mobilisation du foncier public (logement, notamment social), la gestion de patrimoine, l'urbanisme, la maîtrise foncière. Développé par le Cerema à partir de 2008, généralisé en 2012, repris par la DGALN en 2020.
- Construction : à partir des Fichiers fonciers et de `catpro3`, enrichi par les millésimes précédents, SIRENE, Banatic et un classement manuel. Deux ensembles : acteurs publics (État, collectivités, groupements, établissements publics, sociétés à capitaux 100 % publics) et autres personnes morales assurant une mission de service public (sécurité sociale, logement social, etc.).
- Millésimes : 2022 (`?v=0`, refonte de la typologie), 2023 (`?v=1`), 2024 (`?v=2`), 2025 (`?v=3`). Aligné sur les FF : RFP AAAA = FF AAAA au 1er janvier.
- Tables (schéma `rfp_AAAA`) : `t_droitprop` (`dNN_AAAA_t_droitprop`, droits de propriété des personnes publiques), `g_tup` (`dNN_AAAA_g_tup`, TUP des personnes publiques) ; vues par type de propriétaire (`v_pmp_etat`, `v_pmp_commune`, `v_pmmsp_grp1`...). GeoPackage par département : couche `tup` et une couche par type d'acteur (11 types), avec style QGIS.
- Formats : SQL, GeoPackage.
- Accès : PortailDF ; services de l'État (DREAL, DDT(M), DIR, DIRM, DEAL) et ayants droit des FF.
- Pièges : en 2022 seulement, `catpro3` consolidé peut diverger des FF 2022 ; ne pas réduire le RFP au foncier constructible de l'État ; le périmètre diffère selon l'orientation retenue (tous propriétaires publics ou État et opérateurs nationaux).

---

## CoproFF : référentiel national des copropriétés

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/coproff/ ; guide : https://doc-datafoncier.cerema.fr/doc/guide/coproff

- Objet : référentiel des copropriétés au 1er janvier, élaboré par le Cerema et l'Anah.
- Construction : rapprochement du RNIC (Registre national d'immatriculation des copropriétés, Anah : syndic, procédures, mandats, données financières, éléments techniques) et des Fichiers fonciers (TUP, propriétés divisées en lots) ; enrichissement FF, DV3F et DPE ADEME. Copropriétés non immatriculées repérées seulement si elles comptent au moins deux logements.
- Millésimes : 2021 à 2025 (prototype 2022 diffusé en 2023). Millésime N = FF au 1er janvier N + export RNIC de septembre N.
- Table : `coproff` ; variable pivot `num_immat` (numéro d'immatriculation, appariement avec le RNIC complet). Contenu : localisation, taille (lots, logements, surfaces), occupants et propriétaires, syndic, procédures, DPE, indicateurs de fragilité, parcelles et bâtiments associés.
- Formats : SQL, CSV, GeoPackage, GeoParquet. Certaines variables (fragilité) en SQL seulement ; d'autres (comptabilité, fonds de travaux, géolocalisation RNIC) dans la version Anah seulement.
- Accès : version Cerema pour les ayants droit des données foncières ; version Anah enrichie pour les ayants droit du RNIC ; indicateurs de fragilité (à partir de 2025 : 95 indicateurs principaux ou 227 variables) pour les ayants droit Lovac et RNIC complet.
- Pièges : immatriculation RNIC hétérogène (moins fréquente chez les syndics bénévoles et en rural) ; données financières décalées d'un exercice (2025 = exercice 2024) ; données sensibles réservées à l'État et aux collectivités sur leur territoire.

---

## Fusac : fonciers à usage d'activités

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/fusac/ ; guide : https://doc-datafoncier.cerema.fr/doc/guide/fusac

- Objet : pré-repérage national des zones d'activités économiques, en appui à l'inventaire imposé par la loi Climat et résilience (2021) et aux diagnostics (SRADDET, SCoT, PLU).
- Millésimes (traitements) : 2023 (`?v=0`, publié en novembre 2024), 2024 (`?v=1`), 2025 (`?v=2`). Le millésime Fusac suit celui des FF.
- Tables : `site-eco` (contours et caractéristiques des sites économiques), `terrain-eco` (terrains : tout ou partie d'une unité foncière FF), `etablissement` (établissements actifs et inactifs rattachés). Standard CNIG sur les sites économiques.
- Méthode : contours de sites (Sud Foncier Eco depuis 2024, Géoportail de l'urbanisme, EmpCom, OpenStreetMap, FF) -> terrains (FF) -> établissements (SIRENE, SIRET géolocalisés) -> qualification (vocation, typologie et intensité de l'activité). BD TOPO pour bâtiments, stationnements et infrastructures.
- Pièges : pré-repérage qui ne remplace pas un inventaire local ; pas d'information sur les pôles, la vacance, les espaces d'activité agricole ni la maîtrise d'ouvrage ; les terrains non bâtis ne sont qu'une première approche des disponibilités foncières.

---

## Indicateurs Logement

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/indiclogt/ ; guide : https://doc-datafoncier.cerema.fr/doc/guide/indiclogt

- Objet : 67 indicateurs communaux sur le parc de logements, répartis en familles : géographie, nombre de logements, flux apparus et disparus, type, mode d'occupation, statut d'occupation, ancienneté, taille, propriétaire, copropriété, vacance (Lovac), prix de marché, consommation d'espace.
- Sources : FF, DV3F, CoproFF, ENAF, Lovac. Millésime 2025 = données fiscales au 1er janvier 2025. Mise à jour annuelle.
- Table : `indicateurs_communaux`.
- Diffusion : ayants droit des données foncières via le PortailDF, sans open data. Archive zip de fichiers Excel : `indiclogt.xlsx` ou `indiclogt_ss_occ.xlsx` (indicateurs détaillés sur le territoire de compétence), `indiclogt_secretise.xlsx` (France entière secrétisée, agrégats départementaux). Indicateurs d'occupation réservés aux ayants droit Lovac.
- Pièges : données fiscales, pas l'usage réel ; écarts avec l'INSEE ; ruptures de série si la collecte change ; ordres de grandeur plutôt que mesures exactes ; seuils du secret non publiés dans le guide.

---

## Cartofriches : inventaire national des friches

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/friches/ ; guide : https://doc-datafoncier.cerema.fr/doc/guide/friches

- Définition : friche = « tout bien ou droit immobilier, bâti ou non bâti, inutilisé » (loi Climat et résilience), précisée par le décret n° 2023-1259 (logements vacants ou indignes concentrés, locaux dégradés, pollution sans responsable solvable, coût de réemploi significatif).
- Alimentation : agrégation de jeux de données locaux au standard CNIG friches (janvier 2023, https://schema.data.gouv.fr/cnigfr/schema-friches) ; contributions des acteurs locaux.
- Champs principaux : statut (friche reconvertie, avec projet, sans projet, potentielle), type de friche, type de projet, dernière activité, propriété publique ou privée, bâti, pollution, zonage d'urbanisme ; indices de mutabilité (fiche `les-indices-de-mutabilite`).
- Table : `Cartofriches`.
- Accès : application Cartofriches (onglet « Explorer les données »), jeu « Sites référencés dans Cartofriches » sur data.gouv.fr, UrbanSIMUL, API Données foncières du Cerema (bêta, GeoJSON, par identifiant, commune, département ou bbox).
- Pièges : inventaire non exhaustif, dépendant des remontées locales ; friches agricoles et terrains non bâtis à vocation agricole ou forestière exclus ; une activité transitoire ne remet pas en cause la qualification de friche.
