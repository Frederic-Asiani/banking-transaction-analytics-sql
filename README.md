![Banking transaction analytics — Freddy Asiani](docs/banner.svg)

# Surveillance des transactions

**Comment repérer les mouvements inhabituels et évaluer la qualité des flux sans conclure automatiquement à une fraude ?**

[Portfolio Studio 2027](https://frederic-asiani.github.io/index.html) · [Laboratoire SQL interactif](https://frederic-asiani.github.io/projets/01-surveillance-transactions/) · [Code SQL](analyses.sql) · [Résultats](resultats_valides.json) · [Profil GitHub](https://github.com/Frederic-Asiani) · [Travaux sélectionnés](https://frederic-asiani.github.io/index.html#selection)

> Étude de démonstration : toutes les données et tous les résultats ci-dessous sont synthétiques, sans affiliation à une institution réelle.

| 2 012 | 68 | 3,38 % |
| :---: | :---: | :---: |
| transactions fictives | transactions rejetées | taux de rejet |

## Résultat et décision

68 opérations sur 2 012 sont rejetées (3,38 %). Les alertes de vélocité et d'écarts à la moyenne déclenchent une revue humaine, jamais une accusation.

## Approche analytique

Agrégations temporelles, GROUP BY, HAVING, CTE, fenêtres analytiques, CASE WHEN.

- [Schéma relationnel](schema.sql) : grain et intégrité des tables.
- [Requêtes SQL](analyses.sql) : 6 analyses métier exécutées.
- [Résultats calculés](resultats_valides.json) : éléments contrôlables et reproductibles.
- [Données CSV](data/) et [base SQLite](banque_demo.sqlite) : réutilisation pédagogique.

## Reproduire

```bash
git clone https://github.com/Frederic-Asiani/banking-transaction-analytics-sql.git
cd banking-transaction-analytics-sql
sqlite3 banque_demo.sqlite < analyses.sql
```

## English summary

Transaction flows, channels, cross-border movements and review signals. This is a reproducible educational case built with synthetic data. Results are not claims about actual client performance. 6 queries, schema, CSV exports and computed results are included.

<details><summary>Documentation technique d'origine / Original technical notes</summary>

# Surveillance des transactions et signaux atypiques

**Cas pratique SQL réalisé, exécuté et validé sur SQLite 3 (données entièrement synthétiques).**

Suivi des flux, canaux, mouvements transfrontaliers et alertes de vélocité. Les signalements sont des pistes de revue humaine, pas des accusations de fraude.

## Fichiers
- `banque_demo.sqlite` : base SQLite préchargée, directement interrogeable.
- `schema.sql` : modèle relationnel avec clés primaires / étrangères / contraintes.
- `analyses.sql` : 6 requêtes d'analyse exécutées.
- `data/` : fichiers CSV reproductibles pour audit et visualisation.
- `resultats_valides.json` : résultats calculés par exécution réelle des requêtes.

## Volumétrie des données
- **clients** : 180 lignes
- **comptes** : 260 lignes
- **transactions** : 2,012 lignes

## Démarrer
```bash
sqlite3 banque_demo.sqlite < analyses.sql
```
Ou ouvrir `banque_demo.sqlite` dans DB Browser for SQLite, DBeaver ou Python sqlite3.

## Précautions méthodologiques
- Les montants monétaires sont exprimés en **USD fictifs** pour éviter les conversions et risques de change.
- Les noms, clients, transactions, institutions et observations sont fictifs.
- Toute alerte, probabilité, performance, ou métrique s'applique exclusivement aux données simulées.
- Aucune donnée bancaire réelle ni partenariat avec une banque n'est revendiqué.
- Moteur SQL testé : **SQLite 3.46**, requêtes adaptables à MySQL 8 (notamment dates et fonctions).


</details>

---
**Freddy Asiani** · Finance & politiques publiques · [LinkedIn](https://www.linkedin.com/in/freddy-asiani/) · [Portfolio](https://frederic-asiani.github.io/index.html)

## Contrôle qualité & périmètre / Quality review

Les règles horaires sont des intervalles calendaires fixes ; le comparateur d'anomalie est rétrospectif (pas une alerte temps réel). Le contrôle a relevé des ouvertures antérieures aux dates d’entrée des clients.

[Contrôles réalisés, limites et améliorations](https://frederic-asiani.github.io/projets/01-surveillance-transactions/#qualite).
