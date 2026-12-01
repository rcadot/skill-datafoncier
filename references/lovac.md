# Lovac (logements vacants)

Dictionnaire : https://doc-datafoncier.cerema.fr/doc/lovac/
Guide : https://doc-datafoncier.cerema.fr/doc/guide/lovac

## 1. Présentation

- Objet : repérer les logements vacants pour l'action publique (plan national de lutte contre les logements vacants, portail Zéro Logement Vacant).
- Sources : fichier **1767bisCOM** de la DGFiP (locaux résidentiels considérés vacants), Fichiers fonciers (MAJIC, PCI), DV3F (transactions depuis 2010), BAN (redressement des adresses).
- Date de référence : vacance au 1er janvier du millésime.
- Millésimes : 2020 à 2026.
- Lien ZLV : depuis 2024, le portail ZLV utilise le millésime Lovac téléchargeable sur le site du Cerema.
- Formats : SQL, CSV, GeoPackage ; `lovac_fil` reconstituable sous PostgreSQL (fiche `utilisation-et-aide-technique`).

## 2. Tables

| Table | Contenu |
|---|---|
| `lovac_fil` (`lovac_fil_AAAA`) | Logements privés vacants depuis plus de 2 ans (vacance structurelle) ; extrait de `lovac_exh` |
| `lovac_exh` (`lovac_exh_AAAA`) | Locaux vacants exhaustifs du 1767bisCOM enrichis des FF |
| `extff` (`extff_AAAA`) | Ensemble des logements issus des FF, pour comparer au parc vacant |
| `exff_stat_g` (`exff_AAAA_stat_g`) | Statistiques communales parc total / parc vacant (SQL seulement) |

## 3. Variables

- Variables FF préfixées `ff_`, variables DV3F préfixées `dvf_`.
- Groupes de `lovac_fil` : identifiants et localisation (local, bâtiment, parcelle, section, adresse, commune, EPCI, score BAN) ; géométries (plusieurs projections, emprise RNB) ; caractéristiques (surface, pièces, année de construction, éléments sanitaires, catégorie cadastrale) ; valeurs locatives, statut et historique TLV/THLV ; historique de vacance (première année de vacance, codes d'occupation successifs) ; dernière mutation DV3F (date, valeur, type, VEFA) ; gestionnaire et propriétaires (jusqu'à six, avec typologie des personnes morales).
- Liste exhaustive : fiche de table sur le dictionnaire (chargée dynamiquement, la consulter directement).

Jointure avec les FF : par l'identifiant du local (nom exact du champ à vérifier sur la fiche de table, les variables FF étant préfixées `ff_`).

## 4. Pièges méthodologiques

### Ruptures liées à la fin de la taxe d'habitation
- Suppression de la TH sur les résidences principales achevée en 2023 ; les statuts d'occupation proviennent désormais des déclarations GMBI (« Gérer mes biens immobiliers »), qui alimentent le 1767bisCOM depuis 2024.
- Campagne 2023 : couverture d'environ 80 %, les locaux non déclarés classés vacants par défaut, d'où une vacance surévaluée, surtout en zone urbaine.
- Millésime 2024 : rupture de série (bascule GMBI), couverture 87 % ; surévaluation réduite mais vacance conjoncturelle possiblement sous-estimée.
- Millésime 2025 : vacance retenue seulement si déclarée par le propriétaire.
- Millésime 2026 : GMBI seule source, couverture supérieure à 90 %.
- Les évolutions observées depuis 2024 peuvent refléter la complétude déclarative ou des corrections DGFiP plutôt qu'une évolution réelle du parc ; les écarts varient fortement selon les territoires.
- Ne plus utiliser `ccthp` des FF (obsolète) ; seul le redressement 2025 de `ccthp` s'appuie sur Lovac et reste réservé aux ayants droit Lovac.

### Vacance fiscale et vacance INSEE
- INSEE : recensement sur un cycle de cinq ans, avec estimations ; exclut des logements jugés inhabitables.
- Fiscal : déclaration annuelle au 1er janvier ; inclut des logements très dégradés.
- La vacance fiscale surestime la vacance totale d'environ 10 à 20 % (avant GMBI) : ne pas comparer les niveaux, privilégier les tendances.
- La source fiscale reste la plus adaptée aux usages opérationnels (durée de vacance, localisation à la parcelle).

### Autres
- `lovac_fil` ne couvre que le parc privé et la vacance de plus de 2 ans : pour l'ensemble des locaux vacants, utiliser `lovac_exh`.
- Avant toute comparaison temporelle, lire la note des versions : `/doc/guide/lovac/notes-des-versions-de-lovac`.
