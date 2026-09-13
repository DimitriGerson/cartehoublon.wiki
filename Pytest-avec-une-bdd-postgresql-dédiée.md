# Tests automatisés avec pytest et PostgreSQL

## 1. Objectif

L'objectif est de mettre en place plusieurs niveaux de tests pour l'API FastAPI CarteHoublon :

* tests unitaires ;
* tests des validations ;
* tests des endpoints FastAPI ;
* tests des cas d'erreur ;
* tests d'intégration avec un PostgreSQL réel ;
* tests des cas limites métier.

L'architecture retenue sépare la base de développement de la base de test.

```text
PostgreSQL principal
└── mon-postgres
    └── port 5432

PostgreSQL de test
└── postgres-test
    └── port 5433
    └── base houblon_test
```

---

# 2. Structure des tests

Le projet contient notamment :

```text
CarteHoublon/
├── app/
│   ├── db/
│   │   ├── connection.py
│   │   └── queries.py
│   ├── db_config.py
│   ├── main.py
│   ├── routes/
│   │   ├── houblons.py
│   │   └── relations.py
│   └── validations.py
│
├── tests/
│   ├── test_connection.py
│   ├── test_main.py
│   ├── test_validations.py
│   └── db/
│       ├── docker-compose.test.yml
│       ├── schema.sql
│       ├── seed.sql
│       └── generate_seed.py
│
└── pytest.ini
```

---

# 3. Configuration de pytest

Le fichier `pytest.ini` contient :

```ini
[pytest]
testpaths = tests
pythonpath = .
```

### Pourquoi `pythonpath = .` ?

Le projet contient le package :

```text
app/
```

Les tests utilisent par exemple :

```python
from app import validations
```

`pythonpath = .` indique à pytest d'ajouter la racine du projet au chemin de recherche Python.

Sans cette ligne, on peut obtenir :

```text
ModuleNotFoundError: No module named 'app'
```

### Vérifier que Python trouve `app`

Depuis la racine du projet :

```bash
python3 -c "import app; print(app.__file__)"
```

Résultat attendu :

```text
/home/dimgers/CarteHoublon/app/__init__.py
```

---

# 4. PostgreSQL de test avec Docker

Un deuxième PostgreSQL est utilisé uniquement pour les tests d'intégration.

Le fichier :

```text
tests/db/docker-compose.test.yml
```

configure :

```yaml
services:
  postgres-test:
    image: postgres:17
    container_name: postgres-test

    environment:
      POSTGRES_DB: houblon_test
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test

    ports:
      - "5433:5432"

    volumes:
      - ./schema.sql:/docker-entrypoint-initdb.d/01-schema.sql
      - ./seed.sql:/docker-entrypoint-initdb.d/02-seed.sql
```

### Pourquoi le port 5433 ?

Le PostgreSQL principal utilise déjà :

```text
5432
```

Le PostgreSQL de test utilise donc :

```text
5433
```

La correspondance Docker est :

```text
machine hôte : 5433
        ↓
conteneur   : 5432
```

À l'intérieur du conteneur, PostgreSQL écoute toujours sur `5432`.

---

# 5. Démarrer la base PostgreSQL de test

Depuis la racine du projet :

```bash
sudo docker compose -f tests/db/docker-compose.test.yml up -d
```

Vérifier les conteneurs :

```bash
sudo docker ps
```

ou :

```bash
sudo docker ps -a
```

On doit avoir notamment :

```text
postgres-test
```

avec :

```text
0.0.0.0:5433->5432/tcp
```

---

# 6. Arrêter la base de test

Pour arrêter le conteneur :

```bash
sudo docker compose -f tests/db/docker-compose.test.yml down
```

Pour supprimer également le volume de données et repartir de zéro :

```bash
sudo docker compose -f tests/db/docker-compose.test.yml down -v
```

Cette deuxième commande est particulièrement utile lorsqu'on modifie `schema.sql` ou `seed.sql`, car les scripts d'initialisation PostgreSQL sont exécutés uniquement lors de l'initialisation d'une nouvelle base.

---

# 7. Consulter les logs PostgreSQL

Pour connaître la raison d'un éventuel échec :

```bash
sudo docker logs postgres-test
```

Cette commande a permis de détecter une erreur importante lors de la mise en place :

```text
could not read from input file: Is a directory
```

La cause était que `schema.sql` avait été créé comme répertoire au lieu d'être un fichier.

Vérifier la nature des fichiers avec :

```bash
ls -ld schema.sql seed.sql
```

Un fichier doit commencer par :

```text
-rw
```

et non :

```text
drwx
```

---

# 8. Schéma de la base de test

Le fichier :

```text
tests/db/schema.sql
```

contient la création des tables nécessaires aux tests :

```text
houblon
position
suivi
traitement
recolte
particularite
relations
```

Docker monte ce fichier dans :

```text
/docker-entrypoint-initdb.d/01-schema.sql
```

PostgreSQL l'exécute automatiquement lors de l'initialisation de la base.

---

# 9. Seed de données

Le fichier :

```text
tests/db/seed.sql
```

contient les données utilisées par les tests.

Il est exécuté après le schéma :

```text
01-schema.sql
02-seed.sql
```

L'ordre est donc :

```text
création de la base
        ↓
schema.sql
        ↓
seed.sql
        ↓
PostgreSQL prêt
```

---

# 10. Script `generate_seed.py`

Le fichier :

```text
tests/db/generate_seed.py
```

sert à générer automatiquement un fichier `seed.sql` à partir d'une base PostgreSQL existante.

Il utilise notamment des variables d'environnement.

Attention à ne pas mélanger :

```python
DB_NAME
```

et :

```text
POSTGRES_DB
```

Ce sont deux choses différentes.

Par exemple :

```python
DB_NAME = os.getenv("POSTGRES_DB", "houblon_test")
```

signifie :

```text
variable Python : DB_NAME
        ↓
variable d'environnement : POSTGRES_DB
```

La connexion utilise ensuite les variables Python :

```python
conn = psycopg2.connect(
    host=DB_HOST,
    port=DB_PORT,
    dbname=DB_NAME,
    user=DB_USER,
    password=DB_PASSWORD,
    cursor_factory=RealDictCursor,
)
```

---

# 11. Vérifier directement la base PostgreSQL

Entrer dans la base de test :

```bash
sudo docker exec -it postgres-test psql -U test -d houblon_test
```

Lister les tables :

```sql
\dt
```

Tester la table `houblon` :

```sql
SELECT * FROM houblon;
```

Tester les relations :

```sql
SELECT * FROM relations;
```

Compter les données :

```sql
SELECT COUNT(*) FROM houblon;
SELECT COUNT(*) FROM relations;
```

Quitter PostgreSQL :

```sql
\q
```

---

# 12. Connexion de l'application à la base de test

La fonction `get_db()` utilise les variables d'environnement :

```python
def get_db():
    conn = psycopg.connect(
        host=os.environ["POSTGRES_HOST"],
        port=int(os.environ.get("POSTGRES_PORT", "5432")),
        dbname=os.environ["POSTGRES_DB"],
        user=os.environ["POSTGRES_USER"],
        password=os.environ["POSTGRES_PASSWORD"],
        row_factory=dict_row
    )
    return conn
```

Le port est configurable afin de pouvoir utiliser :

```text
application normale → 5432
tests               → 5433
```

---

# 13. Configuration de PostgreSQL pour les tests

Le fichier :

```text
tests/conftest.py
```

configure les variables nécessaires pour les tests :

```python
import os

import pytest


@pytest.fixture(scope="session", autouse=True)
def configure_test_database():
    variables = {
        "POSTGRES_HOST": "localhost",
        "POSTGRES_PORT": "5433",
        "POSTGRES_DB": "houblon_test",
        "POSTGRES_USER": "test",
        "POSTGRES_PASSWORD": "test",
    }

    old_values = {}

    for key, value in variables.items():
        old_values[key] = os.environ.get(key)
        os.environ[key] = value

    yield

    for key, old_value in old_values.items():
        if old_value is None:
            os.environ.pop(key, None)
        else:
            os.environ[key] = old_value
```

Ainsi, pytest utilise :

```text
POSTGRES_HOST=localhost
POSTGRES_PORT=5433
POSTGRES_DB=houblon_test
POSTGRES_USER=test
POSTGRES_PASSWORD=test
```

---

# 14. Test unitaire vs test d'intégration

## Test unitaire

Le test existant utilise une fausse connexion :

```text
test_execute_query
        ↓
FakeConnection
        ↓
FakeCursor
```

Il ne contacte pas PostgreSQL.

Son objectif est de tester le comportement de `execute_query()` indépendamment de la base.

## Test d'intégration

Le test :

```python
def test_real_postgresql_connection():
    rows = execute_query("SELECT 1 AS value")

    assert rows == [{"value": 1}]
```

contacte réellement PostgreSQL.

Le chemin est :

```text
pytest
   ↓
app.db.connection
   ↓
app.db_config
   ↓
localhost:5433
   ↓
postgres-test
   ↓
PostgreSQL
```

Ce test permet de vérifier que toute la connexion réelle fonctionne.

---

# 15. Lancer tous les tests

Depuis la racine du projet :

```bash
pytest -v
```

Le résultat obtenu lors de la mise en place était :

```text
10 passed
```

Cela signifie que les tests déjà écrits étaient tous fonctionnels.

---

# 16. Tests actuellement réalisés

Les tests déjà présents couvrent notamment :

### Connexion

```text
test_execute_query
test_real_postgresql_connection
```

### Documentation protégée

```text
/docs
/redoc
/openapi.json
```

avec notamment :

```text
absence de credentials
credentials valides
```

### Validation HTTP Basic

Tests des cas :

```text
credentials valides
mauvais utilisateur
mauvais mot de passe
credentials non configurés
```

---

# 17. Tests restant à réaliser

La suite logique est de tester les endpoints métier contre la vraie base PostgreSQL de test.

## Endpoints `houblons`

```text
GET /houblons
GET /carte
GET /males
GET /femelles
GET /houblon/{id}
GET /houblon/nom/{nom}
GET /recherche/{texte}
```

## Endpoints `relations`

```text
GET /femelles-isolees
GET /femelles-proches
GET /femelles-unique-male
GET /femelles-male-intermediaire
```

Il faudra également couvrir :

```text
cas d'erreur
cas sans résultat
identifiant inexistant
recherche sans résultat
cas limites sur les distances
```

---

# 18. Commandes essentielles

### Docker

Démarrer :

```bash
sudo docker compose -f tests/db/docker-compose.test.yml up -d
```

Arrêter :

```bash
sudo docker compose -f tests/db/docker-compose.test.yml down
```

Réinitialiser complètement :

```bash
sudo docker compose -f tests/db/docker-compose.test.yml down -v
```

Voir les conteneurs :

```bash
sudo docker ps
```

Voir tous les conteneurs :

```bash
sudo docker ps -a
```

Voir les logs :

```bash
sudo docker logs postgres-test
```

### PostgreSQL

Entrer dans la base :

```bash
sudo docker exec -it postgres-test psql -U test -d houblon_test
```

Lister les tables :

```sql
\dt
```

Quitter :

```sql
\q
```

### Python / pytest

Vérifier l'import de `app` :

```bash
python3 -c "import app; print(app.__file__)"
```

Lancer les tests :

```bash
pytest -v
```

---

# 19. Architecture finale

L'environnement de développement et l'environnement de test sont séparés :

```text
                    ┌─────────────────────┐
                    │    CarteHoublon     │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │       pytest        │
                    └──────────┬──────────┘
                               │
                       tests d'intégration
                               │
                    ┌──────────▼──────────┐
                    │   localhost:5433    │
                    └──────────┬──────────┘
                               │
                    ┌──────────▼──────────┐
                    │    postgres-test    │
                    │    PostgreSQL 17    │
                    │    houblon_test     │
                    └─────────────────────┘


                    Environnement normal

                    ┌─────────────────────┐
                    │    mon-postgres     │
                    │    PostgreSQL 17    │
                    │      port 5432      │
                    └─────────────────────┘
```

Cette séparation permet d'exécuter les tests sur une base dédiée sans modifier les données de la base PostgreSQL habituelle.
