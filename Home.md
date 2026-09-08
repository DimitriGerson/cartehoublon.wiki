# Migration SQLite → PostgreSQL — Wiki CarteHoublon

## 1. Git — gérer une branche de travail

### 1.1 Voir les branches locales

```bash
git branch
```

L'étoile `*` indique la branche courante.

Exemple :

```text
  main
  amelioration-fond-carte
* migration-postgresql
```

Ici, on travaille sur :

```text
migration-postgresql
```

### 1.2 Pourquoi créer une branche ?

Une branche permet de travailler sur une évolution sans modifier directement `main`.

Dans notre cas :

```text
main
 │
 └── version stable

migration-postgresql
 │
 └── travail de migration
```

Une fois la migration terminée et testée, on pourra fusionner la branche dans `main`.

---

### 1.3 Vérifier l'état du projet

```bash
git status
```

Permet de voir :

* les fichiers modifiés ;
* les fichiers non suivis ;
* les fichiers préparés pour le prochain commit ;
* la branche courante.

---

### 1.4 Ajouter des fichiers

```bash
git add fichier.py
```

Plusieurs fichiers :

```bash
git add api_houblon.py database.py validations.py
```

Ou un répertoire :

```bash
git add legacy/
```

`git add` seul ne fait rien :

```text
Nothing specified, nothing added.
```

Il faut lui indiquer les fichiers à ajouter.

---

### 1.5 Vérifier ce qui sera commité

```bash
git diff --cached
```

Cette commande affiche les modifications actuellement préparées par `git add`.

On peut quitter l'affichage avec :

```text
q
```

---

### 1.6 Faire un commit

```bash
git commit -m "Migrate database connection to PostgreSQL"
```

Un commit constitue un point de sauvegarde dans l'historique Git.

---

### 1.7 Envoyer une branche sur GitHub

Pour le premier push :

```bash
git push -u origin migration-postgresql
```

Le `-u` associe la branche locale à la branche distante.

Ensuite :

```bash
git push
```

suffit.

---

### 1.8 Ce qu'il ne faut jamais envoyer

Les secrets ne doivent pas être envoyés sur GitHub.

Exemple :

```text
.env
```

doit être placé dans `.gitignore`.

---

# 2. `.gitignore` — fichiers à ne pas versionner

Dans notre projet :

```gitignore
.env
__pycache__/
*.pyc
*.save
```

### `.env`

Contient des informations privées :

```env
POSTGRES_USER=...
POSTGRES_PASSWORD=...
POSTGRES_DB=...
DOCS_USER=...
DOCS_PASSWORD=...
```

Il ne doit pas être envoyé sur GitHub.

### `__pycache__/`

Python y stocke des fichiers compilés automatiquement.

Ils ne doivent généralement pas être versionnés.

### `*.save`

Permet d'ignorer les fichiers de sauvegarde créés par certains éditeurs, par exemple :

```text
api_houblon.py.save
```

---

# 3. Python — organisation du projet

Au départ, `api_houblon.py` contenait plusieurs responsabilités :

* FastAPI ;
* accès à SQLite ;
* authentification Swagger ;
* documentation ;
* routes ;
* fichiers statiques.

Nous avons commencé à séparer ces responsabilités.

---

## 3.1 Le principe de séparation des responsabilités

Au lieu de tout mettre dans :

```text
api_houblon.py
```

on peut progressivement arriver à :

```text
CarteHoublon/
│
├── api_houblon.py
├── database.py
├── validations.py
├── docs.py
│
├── routes/
│   ├── __init__.py
│   └── houblon.py
│
├── static/
├── legacy/
├── compose.yml
├── schema.sql
├── .env
└── .gitignore
```

L'idée est que chaque fichier ait une responsabilité claire.

---

# 4. Python — `database.py`

### Avant la migration

La connexion était directement basée sur SQLite :

```python
import sqlite3
from pathlib import Path

BASE_DIR = Path(__file__).resolve().parent
DB = BASE_DIR / "Houblon.db"

def get_db():
    conn = sqlite3.connect(DB)
    conn.row_factory = sqlite3.Row
    return conn
```

Le problème était que les routes de l'API connaissaient directement le fonctionnement de SQLite.

---

## 4.1 Factoriser la connexion

Nous avons créé :

```text
database.py
```

avec une fonction :

```python
get_db()
```

Les routes font désormais :

```python
conn = get_db()
```

Elles n'ont plus besoin de savoir comment la connexion est créée.

Cela permet de changer le moteur de BDD sans réécrire toutes les routes.

---

# 5. PostgreSQL — connexion avec Psycopg

Nous avons installé Psycopg 3 :

```bash
pip install "psycopg[binary]"
```

Version utilisée :

```text
psycopg 3.2.13
```

Psycopg est le driver Python permettant de communiquer avec PostgreSQL.

---

## 5.1 Nouvelle connexion PostgreSQL

Le principe utilisé dans `database.py` :

```python
import os

import psycopg
from psycopg.rows import dict_row
from dotenv import load_dotenv

load_dotenv()


def get_db():
    conn = psycopg.connect(
        host="localhost",
        port=5432,
        dbname=os.environ["POSTGRES_DB"],
        user=os.environ["POSTGRES_USER"],
        password=os.environ["POSTGRES_PASSWORD"],
        row_factory=dict_row,
    )
    return conn
```

L'API continue donc d'utiliser :

```python
conn = get_db()
```

mais la connexion derrière est maintenant PostgreSQL.

---

# 6. SQLite → PostgreSQL : différence de paramètres SQL

C'est une des principales adaptations rencontrées.

### SQLite

SQLite utilisait :

```sql
WHERE id=?
```

avec :

```python
cur.execute(
    "... WHERE id=?",
    (id,)
)
```

### PostgreSQL avec Psycopg

Il faut utiliser :

```sql
WHERE id=%s
```

avec :

```python
cur.execute(
    "... WHERE id=%s",
    (id,)
)
```

---

## 6.1 Exemple

Ancienne version SQLite :

```python
cur.execute("""
    SELECT *
    FROM houblon
    WHERE id=?
""", (id,))
```

Version PostgreSQL :

```python
cur.execute("""
    SELECT *
    FROM houblon
    WHERE id=%s
""", (id,))
```

---

# 7. PostgreSQL — recherche avec `LIKE`

Ancienne requête SQLite :

```python
cur.execute("""
    SELECT *
    FROM houblon
    WHERE nom LIKE ?
""", (f"%{texte}%",))
```

PostgreSQL :

```python
cur.execute("""
    SELECT *
    FROM houblon
    WHERE nom LIKE %s
""", (f"%{texte}%",))
```

Le paramètre reste séparé de la requête SQL.

Il ne faut pas construire manuellement la requête avec une interpolation Python.

---

# 8. PostgreSQL — résultats sous forme de dictionnaires

Avec SQLite :

```python
conn.row_factory = sqlite3.Row
```

permettait ensuite :

```python
dict(row)
```

Avec Psycopg :

```python
from psycopg.rows import dict_row
```

puis :

```python
row_factory=dict_row
```

Les résultats peuvent alors être utilisés comme des dictionnaires.

Cela facilite la compatibilité avec FastAPI.

---

# 9. Exemple d'une route FastAPI

Une route comme :

```python
@app.get("/houblons")
def liste_houblons():

    conn = get_db()
    cur = conn.cursor()

    cur.execute("""
        SELECT *
        FROM houblon;
    """)

    rows = [dict(r) for r in cur.fetchall()]

    conn.close()

    return rows
```

n'a pratiquement pas besoin de connaître PostgreSQL.

C'est `database.py` qui gère la connexion.

---

# 10. FastAPI — validation

FastAPI utilise notamment les types Python et Pydantic pour valider les requêtes.

Exemple :

```python
@app.get("/houblon/{id}")
def houblon(id: int):
```

Le paramètre `id` doit être un entier.

Si le client envoie une valeur incompatible, FastAPI peut retourner une erreur `422`.

---

## 10.1 `HTTPValidationError`

Dans Swagger, on peut voir :

```text
422 Validation Error
```

et les schémas :

```text
ValidationError
HTTPValidationError
```

Ce n'est pas une erreur de notre application.

Cela décrit les réponses possibles lorsque les données reçues par l'API ne respectent pas les contraintes attendues.

---

# 11. FastAPI — Swagger protégé

L'application désactive les routes automatiques :

```python
app = FastAPI(
    docs_url=None,
    redoc_url=None,
    openapi_url=None
)
```

Puis nous créons nos propres routes :

```text
/docs
/redoc
/openapi.json
```

Elles sont protégées par HTTP Basic.

---

# 12. HTTP Basic

```python
security = HTTPBasic()
```

`HTTPBasic()` récupère les identifiants envoyés par le navigateur.

Il ne connaît pas les identifiants corrects.

Les identifiants saisis dans la popup deviennent :

```python
credentials.username
credentials.password
```

---

## 12.1 Vérification des identifiants

La fonction :

```python
verify_docs()
```

compare les identifiants reçus avec :

```python
DOCS_USER
DOCS_PASSWORD
```

par exemple :

```python
correct_username = secrets.compare_digest(
    credentials.username,
    DOCS_USER
)

correct_password = secrets.compare_digest(
    credentials.password,
    DOCS_PASSWORD
)
```

Si les identifiants sont incorrects :

```python
raise HTTPException(
    status_code=status.HTTP_401_UNAUTHORIZED,
    ...
)
```

---

# 13. FastAPI — dépendances avec `Depends`

Une route peut utiliser :

```python
_: str = Depends(verify_docs)
```

Cela signifie que FastAPI doit exécuter :

```python
verify_docs()
```

avant de donner accès à la route.

Le `_` indique que la valeur retournée n'est pas utilisée par la route.

Cela reste sécurisé : la fonction `verify_docs()` est toujours exécutée.

---

# 14. Séparer les validations

Nous avons déplacé l'authentification dans :

```text
validations.py
```

Le fichier contient notamment :

```python
security = HTTPBasic()
```

et :

```python
def verify_docs(...):
    ...
```

Dans `api_houblon.py`, on importe simplement :

```python
from validations import verify_docs
```

Cela permet de séparer :

```text
api_houblon.py
    ↓
définition des routes

validations.py
    ↓
authentification / validations
```

---

# 15. Variables d'environnement

Le projet utilise un fichier :

```text
.env
```

Exemple :

```env
POSTGRES_USER=monuser
POSTGRES_PASSWORD=monpassword
POSTGRES_DB=monsite

DOCS_USER=...
DOCS_PASSWORD=...
```

Python peut les charger avec :

```python
from dotenv import load_dotenv

load_dotenv()
```

Puis :

```python
os.environ["POSTGRES_DB"]
```

ou :

```python
os.environ.get("DOCS_USER")
```

---

## 15.1 Pourquoi ne pas mettre les mots de passe dans Python ?

Mauvais :

```python
password="monpassword"
```

Meilleur :

```python
password=os.environ["POSTGRES_PASSWORD"]
```

Les secrets restent dans l'environnement.

En local :

```text
.env
```

Sur Render :

```text
Environment Variables
```

---

# 16. Docker — conteneur PostgreSQL

Nous avons utilisé Docker pour exécuter PostgreSQL localement.

Notre `compose.yml` contient :

```yaml
services:
  db:
    image: postgres:17
    container_name: mon-postgres
    environment:
        POSTGRES_USER: monuser
        POSTGRES_PASSWORD: monpassword
        POSTGRES_DB: monsite
    ports:
     - "5432:5432"
    volumes:
     - postgres_data:/var/lib/postgresql/data

volumes:
    postgres_data:
```

---

# 17. Docker Compose

Démarrer le conteneur :

```bash
sudo docker compose up -d
```

Vérifier les conteneurs :

```bash
sudo docker ps
```

Le conteneur attendu :

```text
mon-postgres
```

Arrêter les conteneurs :

```bash
sudo docker compose down
```

---

# 18. Pourquoi utiliser un volume Docker ?

Dans :

```yaml
volumes:
  - postgres_data:/var/lib/postgresql/data
```

PostgreSQL stocke ses données dans un volume Docker.

Ainsi, supprimer/recréer le conteneur ne signifie pas nécessairement perdre les données.

Le volume :

```text
postgres_data
```

est indépendant du conteneur.

---

# 19. Accéder à PostgreSQL dans le conteneur

Commande :

```bash
sudo docker exec -it mon-postgres psql -U monuser -d monsite
```

On arrive alors dans :

```text
monsite=#
```

---

# 20. Commandes PostgreSQL utiles

Afficher les tables :

```sql
\dt
```

Dans notre projet :

```text
houblon
particularite
position
recolte
relations
suivi
traitement
```

Quitter PostgreSQL :

```sql
\q
```

---

# 21. Docker — problème de permission

La commande :

```bash
docker ps
```

peut provoquer :

```text
permission denied while trying to connect to the Docker API
```

Cela signifie que l'utilisateur courant n'a pas les permissions nécessaires pour accéder au socket Docker.

Dans notre environnement, nous avons utilisé :

```bash
sudo docker ps
```

---

# 22. `schema.sql`

Le fichier :

```text
schema.sql
```

décrit la structure de la base PostgreSQL.

Il permet notamment de recréer :

* les tables ;
* les colonnes ;
* les contraintes ;
* les relations ;
* éventuellement les séquences et autres objets selon son contenu.

Il est intéressant de le versionner dans Git.

Contrairement au `.env`, il ne contient normalement pas de secrets.

---

# 23. Sauvegarder une base PostgreSQL

Une base PostgreSQL peut être exportée avec `pg_dump`.

Pour notre conteneur :

```bash
sudo docker exec mon-postgres pg_dump \
  -U monuser \
  -d monsite \
  > sauvegarde.sql
```

Cela produit une sauvegarde contenant notamment la structure et les données.

---

# 24. `schema.sql` vs `pg_dump`

Il faut distinguer :

```text
schema.sql
```

et :

```text
sauvegarde.sql
```

### `schema.sql`

Principalement destiné à décrire/recréer la structure.

### `pg_dump`

Sauvegarde de la base existante.

Il peut contenir :

```text
structure
+
données
+
séquences
+
contraintes
+
autres objets PostgreSQL
```

Pour déplacer notre base locale déjà remplie vers Render, un dump PostgreSQL est donc particulièrement adapté.

---

# 25. Migration SQLite → PostgreSQL

Notre architecture a évolué de :

```text
FastAPI
   ↓
SQLite
   ↓
Houblon.db
```

vers :

```text
FastAPI
   ↓
database.py
   ↓
Psycopg
   ↓
PostgreSQL
   ↓
Docker
```

Le fait d'avoir créé `get_db()` a rendu cette migration beaucoup plus simple.

Les routes continuent principalement à utiliser :

```python
conn = get_db()
```

---

# 26. Ancien code SQLite

Le projet contient des éléments historiques dans :

```text
legacy/
```

Par exemple :

```text
legacy/
├── houblon_bddsqlite_INSERT.py
└── database_sqlite_legacy.py
```

L'intérêt est de conserver l'historique du fonctionnement SQLite sans mélanger l'ancien code avec le code actuellement utilisé.

---

# 27. Render — principe de déploiement

Render ne va pas simplement récupérer notre conteneur PostgreSQL local.

Le principe sera :

```text
PostgreSQL Docker local
        │
        │ pg_dump
        ▼
   sauvegarde.sql
        │
        │ import
        ▼
PostgreSQL Render
```

Et séparément :

```text
GitHub
   │
   ▼
Render
   │
   ▼
API FastAPI
```

---

# 28. PostgreSQL local vs Render

En local :

```text
host=localhost
port=5432
```

car PostgreSQL est accessible depuis notre ordinateur via Docker.

Sur Render, `localhost` ne désignera pas la base PostgreSQL Render.

L'application devra utiliser les informations de connexion fournies par Render.

---

# 29. Variables d'environnement sur Render

Les secrets ne doivent pas être commités dans Git.

En local :

```text
.env
```

Sur Render :

```text
Environment Variables
```

Le principe est donc :

```text
LOCAL
.env
 │
 └── PostgreSQL local


RENDER
Environment Variables
 │
 └── PostgreSQL Render
```

Le code Python reste quasiment identique.

---

# 30. Organisation finale visée

```text
CarteHoublon/
│
├── api_houblon.py
│
├── database.py
├── validations.py
├── docs.py
│
├── routes/
│   ├── __init__.py
│   └── houblon.py
│
├── static/
│
├── legacy/
│   ├── database_sqlite_legacy.py
│   └── houblon_bddsqlite_INSERT.py
│
├── compose.yml
├── schema.sql
├── .gitignore
│
└── .env              # local uniquement
```

---

# 31. Méthode de travail retenue

Pour une migration importante, procéder par petites étapes :

```text
1. Créer une branche Git
        ↓
2. Factoriser la connexion BDD
        ↓
3. Tester l'application
        ↓
4. Remplacer SQLite par PostgreSQL
        ↓
5. Adapter les requêtes SQL
        ↓
6. Tester les routes
        ↓
7. Commit
        ↓
8. Push GitHub
        ↓
9. Exporter PostgreSQL
        ↓
10. Créer PostgreSQL sur Render
        ↓
11. Importer la base
        ↓
12. Configurer les variables Render
        ↓
13. Déployer l'API
        ↓
14. Tester en production
        ↓
15. Fusionner dans main
```

---

# 32. Commandes essentielles à retenir

### Git

```bash
git branch
git status
git add fichier
git diff --cached
git commit -m "message"
git commit -a -m "message" --pour ajouter les fichiers deja suivi
git push
git switch -c test/reorganisation
git add -A ajoute tous les changements
git pull
git fetch --prune ou git fetch -p
git branch -d mabranche pour supprimer une branch local qui n existe plus en distant
git branch -vv pour voir les branche en local et voir si elles sont liées à une branche distante.
git push origin mabranche (pour pousser pour la première fois une branche local vers le depot github)
git checkout main -- tests/ pour recuperer le dossier test sur sa branche depuis la main
git fetch origin pour se connecter au dépot
git branch -a pour voir les branch en local et sur le depot
git switch --track nomdelabranch distante avec le origin
```

### Python

```bash
python3 -m py_compile api_houblon.py database.py
```

### FastAPI

```bash
uvicorn api_houblon:app --reload
```

Swagger local :

```text
http://127.0.0.1:8000/docs
```

### Docker

```bash
sudo docker ps
sudo docker compose up -d
sudo docker compose down
```

### PostgreSQL dans Docker

```bash
sudo docker exec -it mon-postgres psql -U monuser -d monsite
```

### PostgreSQL — sauvegarde

```bash
sudo docker exec mon-postgres pg_dump \
  -U monuser \
  -d monsite \
  > sauvegarde.sql
```

---

# 33. Les principaux enseignements

### Git

Une branche permet d'isoler une évolution.

### Python

Séparer les responsabilités rend le projet plus facile à maintenir.

### FastAPI

`Depends()` permet de gérer proprement les dépendances comme l'authentification.

### PostgreSQL

Le SQL n'est pas toujours identique entre SQLite et PostgreSQL.

Notamment :

```text
SQLite      ?
PostgreSQL  %s
```

### Docker

Un conteneur permet d'exécuter PostgreSQL localement dans un environnement reproductible.

### `.env`

Les secrets doivent rester dans l'environnement et ne pas être versionnés.

### Architecture

Centraliser la connexion dans :

```text
database.py
```

permet de changer de moteur de base de données avec beaucoup moins de modifications dans les routes.

### Migration

La migration doit être faite progressivement et testée à chaque étape.
