# datafoncier : skill de référence sur les données foncières du Cerema

Skill au format [Agent Skills](https://agentskills.io) pour les assistants de programmation (Claude Code, Codex, Cursor, etc.). Il donne à l'agent une synthèse de la documentation publique [doc-datafoncier.cerema.fr](https://doc-datafoncier.cerema.fr/) : tables, variables clés, jointures, ruptures de série et pièges méthodologiques des produits suivants.

| Produit | Référence |
|---|---|
| Fichiers fonciers (MAJIC) | `references/fichiers-fonciers.md` |
| DV3F | `references/dv3f.md` |
| Lovac | `references/lovac.md` |
| Consommation d'espaces NAF (ENAF) | `references/conso-enaf.md` |
| RFP, CoproFF, Fusac, Indicateurs Logement, Cartofriches | `references/autres-produits.md` |
| Questions communes à plusieurs produits | `references/pieges-transverses.md` |

> **Projet non officiel.** Ce skill n'est ni produit ni validé par le Cerema. Seule la documentation en ligne fait foi.

## Installation

```bash
npx skills add rcadot/skill-datafoncier
```

Pour Claude Code seul, on peut aussi copier le dossier dans `~/.claude/skills/datafoncier/`.

## Ce que fait le skill

- Il oriente l'agent vers la bonne table et la bonne variable, et l'oblige à préciser le millésime et à citer la page de documentation mobilisée.
- Il lui demande de vérifier en ligne toute table, variable ou modalité absente des références plutôt que de l'inventer.
- Il rappelle les ruptures de série (suppression de la taxe d'habitation, une PEV par local en 2022, typologie des propriétaires en 2018, `iddep` en 2026) et les limites d'origine fiscale.
- Il fournit des exemples de requêtes en SQL (PostgreSQL/PostGIS) et en Python (Polars).

Le skill ne contient aucune donnée. La plupart des produits sont réservés aux ayants droit (PortailDF, acte d'engagement), et le skill rappelle ce cadre : il ne doit pas servir à lever l'anonymisation des personnes physiques.

## État de la documentation

Synthèse établie entre octobre et décembre 2026 : Fichiers fonciers jusqu'au millésime 2026, DV3F version 2026-1, Lovac 2020 à 2026, ENAF millésime 2011-2025. Les pages de dictionnaire chargées dynamiquement (Lovac, CoproFF, ENAF, Indicateurs Logement) n'ont été exploitées qu'au travers des guides.

La section 5 de `conso-enaf.md` décrit le connecteur MCP Datafoncier. Elle ne sert que si l'agent y a accès.

## Licence

La documentation source est diffusée par le Cerema sous licence Creative Commons BY-NC-SA. Ce skill, qui en dérive, est publié sous la même licence, [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) (texte complet dans `LICENSE`) : citer la source, pas d'usage commercial, partage dans les mêmes conditions.

Source : Cerema, documentation Datafoncier, https://doc-datafoncier.cerema.fr/.

## Contribuer

Signaler une erreur ou une évolution de la documentation par une issue, en citant l'URL de la page concernée.
