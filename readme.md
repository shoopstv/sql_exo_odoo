
```markdown
# 📊 Exercices SQL pour Odoo

Bienvenue dans ce dépôt d'exercices dédiés à la maîtrise des requêtes SQL spécifiques à l'écosystème **Odoo**. Que tu cherches à optimiser tes modules, à créer des rapports complexes via l'ORM ou directement en base de données, ou simplement à comprendre comment Odoo structure ses données, ce repo est là pour ça.

## 🎯 Pourquoi ce dépôt ?

L'ORM d'Odoo est extrêmement puissant, mais il a ses limites. Dès que l'on manipule de gros volumes de données ou que l'on doit générer des analyses complexes (BI, dashboards), passer par des requêtes SQL natives (via `self.env.cr.execute()`) devient indispensable.

### Les objectifs de ces exercices :
- **Comprendre le modèle de données Odoo :** Apprendre comment Odoo traduit ses modèles (`res.partner`, `sale.order`, `account.move`, etc.) en tables PostgreSQL.
- **Maîtriser les jointures complexes :** Savoir lier les tables principales avec les tables de relations (Many2many, One2many) et gérer l'héritage de table (`_inherits`).
- **Optimiser les performances :** Éviter le piège classique des requêtes lentes en comprenant l'impact des index et de la structure d'Odoo.
- **Manipuler les spécificités d'Odoo en SQL :** Gérer les champs traduits (`ir.translation` ou champs `jsonb` selon les versions), les états de flux (`state`), et les contextes multi-sociétés (`company_id`).

---

## 🛠️ Structure du Projet

Le dépôt est organisé de manière progressive :

```text
sql_exo_odoo/
├── README.md               # Ce fichier
├── 01_bases/               # Requêtes simples sur les modèles de base (Partners, Users)
├── 02_ventes_achats/       # Jointures sur Sale Orders, Purchase Orders et leurs lignes
├── 03_comptabilite/        # Exercices avancés sur la facturation et les écritures comptables
├── 04_optimisation/        # Analyse de requêtes, explain plan et indexation
└── corrections/            # Solutions détaillées et explications pour chaque exercice


# Setup alembic

## Installer Alembic

```sh
pip install alembic
```

## Configurer Alembic

1. Initialiser Alembic (dossier alembic + fichier alembic.ini)

```sh
alembic init alembic
```

2. Modification de alembic.ini pour ajouter l'url de connection

*Dans le fichier alembic.ini modifier*

```
sqlalchemy.url = driver://user:pass@host:port/dbname
```

3. Importer les metadata (alembic/env.py)

```python
import sys
from os.path import abspath, dirname, join
sys.path.insert(0, abspath(join(dirname(__file__), '..', 'src')))
from models import Base

target_metadata = Base.metadata
```

## Migrations

- Ajouter une revision vide

```sh
alembic revision -m "description de la révision"
```

- Ajouter une revision en se basant sur les modifications des models

```sh
alembic revision --autogenerate -m "description de la révision"
```

- Mettre à jour la db

```sh
alembic upgrade head
# ou
alembic upgrade <version>
# ou
alembic downgrade <version>
```

