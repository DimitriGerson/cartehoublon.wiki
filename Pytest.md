<html><head></head><body><h1>Tests Python avec pytest</h1><h2>1. Pourquoi utiliser pytest ?</h2><p><code inline="">pytest</code> est le framework que nous utilisons pour tester notre application Python/FastAPI.</p><p>L'objectif est de vérifier automatiquement que le code se comporte comme prévu.</p><p>On peut retenir :</p><pre><code class="language-text">pytest
  ↓
"Est-ce que mon code fonctionne comme prévu ?"
</code></pre><p>Pour CarteHoublon, les tests sont placés dans :</p><pre><code class="language-text">tests/
</code></pre><p>Exemple d'organisation :</p><pre><code class="language-text">CarteHoublon/
├── app/
│   ├── validations.py
│   ├── routes/
│   └── db/
├── tests/
│   ├── test_validations.py
│   ├── test_houblons.py
│   └── test_relations.py
└── ...
</code></pre><p>La convention utilisée par pytest est notamment :</p><pre><code class="language-text">test_*.py
</code></pre><p>Par exemple :</p><pre><code class="language-text">app/validations.py
        ↓
tests/test_validations.py
</code></pre><hr><h1>2. Installer pytest</h1><p>Installation :</p><pre><code class="language-bash">pip install pytest
</code></pre><p>Puis ajouter pytest dans <code inline="">requirements.txt</code> :</p><pre><code class="language-text">pytest
</code></pre><p>Dans notre environnement actuel, <code inline="">pytest</code> est installé et fonctionne avec :</p><pre><code class="language-bash">python3 -m pytest
</code></pre><p>Cette forme est particulièrement fiable car elle utilise explicitement le Python appelé par <code inline="">python3</code>.</p><hr><h1>3. Lancer les tests</h1><p>Pour lancer tous les tests :</p><pre><code class="language-bash">python3 -m pytest
</code></pre><p>Pour avoir plus de détails :</p><pre><code class="language-bash">python3 -m pytest -v
</code></pre><p>Le <code inline="">-v</code> signifie <code inline="">verbose</code>.</p>
<p>Pour avoir et les tests et la couverture :</p>
<pre><code class="language-bash">python3 -m pytest -v --cov=app --cov-report=term-missing</code></pre>
<p>Exemple :</p><pre><code class="language-text">tests/test_validations.py::test_verify_docs_valid_credentials PASSED
</code></pre><p>Un test vert :</p><pre><code class="language-text">PASSED
</code></pre><p>Un test qui échoue :</p><pre><code class="language-text">FAILED
</code></pre><hr><h1>4. Exemple de test simple</h1><p>Un test pytest est généralement constitué de :</p><pre><code class="language-text">Préparer
   ↓
Exécuter
   ↓
Vérifier
</code></pre><p>Exemple :</p><pre><code class="language-python">def test_addition():
    resultat = 2 + 3

    assert resultat == 5
</code></pre><p>Ici :</p><pre><code class="language-python">resultat = 2 + 3
</code></pre><p>exécute le code,</p><p>puis :</p><pre><code class="language-python">assert resultat == 5
</code></pre><p>vérifie le résultat attendu.</p><hr><h1>5. Tester une fonction FastAPI directement</h1><p>Toutes les fonctions utilisées par FastAPI ne doivent pas obligatoirement être testées via HTTP.</p><p>Par exemple, notre fonction :</p><pre><code class="language-python">def verify_docs(
    credentials: HTTPBasicCredentials = Depends(security)
):
</code></pre><p>peut être appelée directement dans un test :</p><pre><code class="language-python">result = validations.verify_docs(credentials)
</code></pre><p>Cela permet de réaliser un <strong>test unitaire</strong> de la fonction sans démarrer l'application FastAPI.</p><hr><h1>6. Tester une exception avec <code inline="">pytest.raises</code></h1><p>Certaines fonctions doivent lever une exception dans certaines situations.</p><p>Exemple :</p><pre><code class="language-python">with pytest.raises(HTTPException) as exc_info:
    validations.verify_docs(credentials)

assert exc_info.value.status_code == 401
</code></pre><p>Cela signifie :</p><blockquote><p>J'attends que cette fonction lève une <code inline="">HTTPException</code>.</p></blockquote><p>Puis on vérifie précisément quelle erreur a été produite :</p><pre><code class="language-python">assert exc_info.value.status_code == 401
</code></pre><p>Pour CarteHoublon, nous avons testé notamment :</p><pre><code class="language-text">Mauvais identifiant
      ↓
HTTPException
      ↓
401
</code></pre><p>et :</p><pre><code class="language-text">Documentation non configurée
      ↓
HTTPException
      ↓
503
</code></pre><hr><h1>7. Les fixtures pytest</h1><p>Une fixture permet de préparer des données ou un environnement commun à plusieurs tests.</p><p>Elle est déclarée avec :</p><pre><code class="language-python">@pytest.fixture
def ma_fixture():
    ...
</code></pre><p>Puis utilisée dans un test en ajoutant son nom comme paramètre :</p><pre><code class="language-python">def test_mon_test(ma_fixture):
    ...
</code></pre><p>Pytest détecte automatiquement la fixture.</p><p>Conceptuellement :</p><pre><code class="language-text">Fixture
   ↓
prépare l'environnement
   ↓
Test
   ↓
vérifie le comportement
</code></pre><hr><h1>8. <code inline="">monkeypatch</code></h1><p><code inline="">monkeypatch</code> permet de modifier temporairement une valeur pendant un test.</p><p>Dans notre cas, <code inline="">validations.py</code> contient :</p><pre><code class="language-python">DOCS_USER = os.environ.get("DOCS_USER")
DOCS_PASSWORD = os.environ.get("DOCS_PASSWORD")
</code></pre><p>Pour tester différents cas, nous pouvons temporairement remplacer ces valeurs :</p><pre><code class="language-python">monkeypatch.setattr(validations, "DOCS_USER", "admin")
monkeypatch.setattr(validations, "DOCS_PASSWORD", "secret")
</code></pre><p>Le point important est que les modifications sont <strong>temporaires</strong>.</p><p>Après le test, pytest restaure automatiquement l'état initial.</p><p>On évite donc de faire manuellement :</p><pre><code class="language-python">validations.DOCS_USER = ...
</code></pre><p>puis de remettre l'ancienne valeur.</p><hr><h1>9. Exemple de fixture avec <code inline="">monkeypatch</code></h1><p>Nous avons factorisé la configuration commune :</p><pre><code class="language-python">@pytest.fixture
def docs_credentials(monkeypatch):
    monkeypatch.setattr(validations, "DOCS_USER", "admin")
    monkeypatch.setattr(validations, "DOCS_PASSWORD", "secret")

    return HTTPBasicCredentials(
        username="admin",
        password="secret",
    )
</code></pre><p>Ensuite plusieurs tests peuvent utiliser cette fixture :</p><pre><code class="language-python">def test_verify_docs_valid_credentials(docs_credentials):
    result = validations.verify_docs(docs_credentials)

    assert result == "admin"
</code></pre><p>ou :</p><pre><code class="language-python">def test_verify_docs_invalid_password(docs_credentials):
    credentials = HTTPBasicCredentials(
        username="admin",
        password="mauvais_mot_de_passe",
    )

    with pytest.raises(HTTPException) as exc_info:
        validations.verify_docs(credentials)

    assert exc_info.value.status_code == 401
</code></pre><p>La fixture évite de répéter :</p><pre><code class="language-python">monkeypatch.setattr(...)
monkeypatch.setattr(...)
</code></pre><p>dans chaque test.</p><hr><h1>10. Les cas à tester</h1><p>Pour une fonction, il ne faut pas seulement tester le cas où tout fonctionne.</p><p>Pour <code inline="">verify_docs</code>, nous avons identifié quatre comportements :</p>
Situation | Résultat attendu
-- | --
Bons identifiants | Nom utilisateur retourné
Mauvais utilisateur | 401
Mauvais mot de passe | 401
Documentation non configurée | 503

<p>Cela donne une bonne première couverture fonctionnelle.</p><hr><h1>11. Mesurer la couverture du code</h1><p>Nous avons également installé <code inline="">pytest-cov</code>.</p><p>La couverture permet de savoir quelle partie du code est exécutée par les tests.</p><p>Commande :</p><pre><code class="language-bash">python3 -m pytest --cov=app
</code></pre><p>Exemple :</p><pre><code class="language-text">Name                    Stmts   Miss  Cover
-------------------------------------------
app/validations.py         20      2    90%
</code></pre><p>Les colonnes principales :</p><pre><code class="language-text">Stmts
→ nombre de lignes prises en compte

Miss
→ lignes qui n'ont pas été exécutées

Cover
→ pourcentage de couverture
</code></pre><hr><h1>12. Voir les lignes non couvertes</h1><p>Commande :</p><pre><code class="language-bash">python3 -m pytest --cov=app --cov-report=term-missing
</code></pre><p>Exemple :</p><pre><code class="language-text">Name                    Stmts   Miss  Cover   Missing
----------------------------------------------------
app/validations.py         20      2    90%   35-36
</code></pre><p><code inline="">35-36</code> indique les lignes qui n'ont pas été exécutées par les tests.</p><hr><h1>13. Générer un rapport HTML</h1><p>Commande :</p><pre><code class="language-bash">python3 -m pytest --cov=app --cov-report=html
</code></pre><p>Cela crée :</p><pre><code class="language-text">htmlcov/
</code></pre><p>avec notamment :</p><pre><code class="language-text">htmlcov/index.html
</code></pre><p>Le rapport HTML permet d'explorer les fichiers et de voir quelles lignes sont couvertes par les tests.</p><hr><h1>14. Attention à la signification de la couverture</h1><p>Une couverture élevée ne signifie pas que les tests sont forcément bons.</p><p>Par exemple, un test peut exécuter une ligne sans réellement vérifier le comportement attendu.</p><p>La couverture répond surtout à :</p><blockquote><p>"Est-ce que cette partie du code a été exécutée par mes tests ?"</p></blockquote><p>Elle ne répond pas complètement à :</p><blockquote><p>"Est-ce que mes tests vérifient correctement tous les comportements ?"</p></blockquote><p>Il faut donc combiner :</p><pre><code class="language-text">Tests
  +
Assertions pertinentes
  +
Couverture
</code></pre><hr><h1>15. Tests unitaires vs tests API</h1><p>Pour notre projet, nous pouvons progressivement tester plusieurs niveaux.</p><h3>Tests unitaires</h3><p>Ils testent directement une fonction :</p><pre><code class="language-python">validations.verify_docs(...)
</code></pre><p>Ils sont généralement rapides et simples.</p><h3>Tests API</h3><p>Ils utilisent FastAPI <code inline="">TestClient</code> pour envoyer une vraie requête HTTP à l'application :</p><pre><code class="language-text">GET /...
POST /...
</code></pre><p>Ils vérifient notamment :</p><pre><code class="language-text">HTTP request
    ↓
FastAPI
    ↓
Router
    ↓
Fonction
    ↓
Réponse HTTP
</code></pre><h3>Tests base de données</h3><p>Ils vérifient le comportement avec la base de données.</p><p>Pour ces tests, il faut éviter de modifier la vraie base de production/développement.</p><p>On utilisera plutôt une base de test ou une dépendance remplacée pour les tests.</p><hr><h1>16. La règle importante pour la base de données</h1><p>Les tests ne doivent pas détruire ou modifier accidentellement :</p><pre><code class="language-text">Houblon.db
</code></pre><p>Les tests doivent utiliser une base isolée.</p><p>Le principe sera notamment de pouvoir remplacer une dépendance FastAPI par une version de test :</p><pre><code class="language-python">app.dependency_overrides[get_db] = get_test_db
</code></pre><p>Cette partie sera mise en place lorsque nous commencerons les tests des routes et de la base de données.</p><hr><h1>17. Ruff et pytest ne font pas la même chose</h1><p>Dans notre projet, plusieurs outils ont des rôles différents.</p><pre><code class="language-text">pytest
    ↓
Teste le comportement

pytest-cov
    ↓
Mesure la couverture des tests

Ruff
    ↓
Analyse statique du code
    ↓
Lint + organisation des imports + formatage selon configuration

SonarQube
    ↓
Analyse globale de la qualité du projet
</code></pre><p>Un code peut donc :</p><pre><code class="language-text">pytest ✅
Ruff ❌
</code></pre><p>Cela signifie :</p><blockquote><p>le programme fonctionne selon les tests, mais le code présente des problèmes détectés par Ruff.</p></blockquote><hr><h1>18. Commandes utiles</h1><h3>Lancer les tests</h3><pre><code class="language-bash">python3 -m pytest
</code></pre><h3>Lancer les tests avec détails</h3><pre><code class="language-bash">python3 -m pytest -v
</code></pre><h3>Couverture</h3><pre><code class="language-bash">python3 -m pytest --cov=app
</code></pre><h3>Couverture avec lignes manquantes</h3><pre><code class="language-bash">python3 -m pytest --cov=app --cov-report=term-missing
</code></pre><h3>Rapport HTML</h3><pre><code class="language-bash">python3 -m pytest --cov=app --cov-report=html
</code></pre><h3>Ruff</h3><p>Vérifier le code :</p><pre><code class="language-bash">ruff check .
</code></pre><p>Corriger automatiquement les problèmes corrigibles :</p><pre><code class="language-bash">ruff check --fix .
</code></pre><hr><h1>19. Organisation actuelle du projet</h1><p>Une organisation adaptée à notre projet :</p><pre><code class="language-text">CarteHoublon/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── validations.py
│   ├── db/
│   │   ├── __init__.py
│   │   ├── connection.py
│   │   └── queries.py
│   └── routes/
│       ├── __init__.py
│       ├── houblons.py
│       └── relations.py
│
├── database/
│   ├── schema.sql
│   └── sauvegarde.sql
│
├── tests/
│   └── test_validations.py
│
├── legacy/
│
├── pyproject.toml
├── requirements.txt
└── ...
</code></pre><p>Le dossier <code inline="">legacy/</code> est conservé mais peut être exclu de l'analyse Ruff.</p><hr><h1>20. Workflow de développement</h1><p>Le workflow que nous construisons progressivement est :</p><pre><code class="language-text">Développement
     ↓
Écriture / modification du code
     ↓
Ruff
     ↓
pytest
     ↓
pytest-cov
     ↓
git add
     ↓
git commit
     ↓
git push
     ↓
GitHub Actions
     ↓
Tests + qualité
     ↓
Pull Request
     ↓
Review
     ↓
Merge
</code></pre><p>L'objectif final est d'avoir un projet où les vérifications importantes sont automatiques avant l'intégration dans <code inline="">main</code>.</p></body></html>