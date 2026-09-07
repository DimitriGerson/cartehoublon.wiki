<html><head></head><body><h1>Tests Python avec pytest</h1><h2>1. Pourquoi utiliser pytest ?</h2><p><code inline="">pytest</code> est le framework utilisé pour tester l'application Python/FastAPI.</p><p>L'objectif est de vérifier automatiquement que le code se comporte comme prévu.</p><pre><code class="language-text">pytest
  ↓
"Est-ce que mon code fonctionne comme prévu ?"
</code></pre><p>Les tests sont placés dans :</p><pre><code class="language-text">tests/
</code></pre><p>Exemple :</p><pre><code class="language-text">CarteHoublon/
├── app/
│   ├── validations.py
│   ├── main.py
│   ├── routes/
│   └── db/
├── tests/
│   ├── test_validations.py
│   ├── test_main.py
│   ├── test_connection.py
│   └── ...
└── ...
</code></pre><p>Convention pytest :</p><pre><code class="language-text">test_*.py
</code></pre><p>Par exemple :</p><pre><code class="language-text">app/validations.py
        ↓
tests/test_validations.py
</code></pre><hr><h1>2. Installer pytest</h1><pre><code class="language-bash">pip install pytest
</code></pre><p>Puis l'ajouter dans :</p><pre><code class="language-text">requirements.txt
</code></pre><p>Exemple :</p><pre><code class="language-text">pytest
</code></pre><p>Dans notre environnement, la commande fiable utilisée est :</p><pre><code class="language-bash">python3 -m pytest
</code></pre><p>Cette forme permet d'utiliser explicitement le Python associé à l'installation de pytest.</p><hr><h1>3. Lancer les tests</h1><p>Tous les tests :</p><pre><code class="language-bash">python3 -m pytest
</code></pre><p>Avec davantage de détails :</p><pre><code class="language-bash">python3 -m pytest -v
</code></pre><p>Le <code inline="">-v</code> signifie <code inline="">verbose</code>.</p><p>Exemple :</p><pre><code class="language-text">tests/test_validations.py::test_verify_docs_valid_credentials PASSED
</code></pre><hr><h1>4. Structure générale d'un test</h1><p>Un test suit généralement :</p><pre><code class="language-text">Préparer
   ↓
Exécuter
   ↓
Vérifier
</code></pre><p>Exemple :</p><pre><code class="language-python">def test_addition():
    resultat = 2 + 3

    assert resultat == 5
</code></pre><p>L'instruction :</p><pre><code class="language-python">assert resultat == 5
</code></pre><p>vérifie le résultat attendu.</p><hr><h1>5. Tester directement une fonction</h1><p>Une fonction utilisée par FastAPI peut être testée directement sans passer par HTTP.</p><p>Exemple :</p><pre><code class="language-python">result = validations.verify_docs(credentials)
</code></pre><p>Cela permet de faire un <strong>test unitaire</strong> de la fonction.</p><hr><h1>6. Tester les exceptions avec <code inline="">pytest.raises</code></h1><p>Lorsqu'une fonction doit lever une exception :</p><pre><code class="language-python">with pytest.raises(HTTPException) as exc_info:
    validations.verify_docs(credentials)

assert exc_info.value.status_code == 401
</code></pre><p>Cela permet de vérifier :</p><ol><li><p>qu'une exception est bien levée ;</p></li><li><p>qu'il s'agit du bon type ;</p></li><li><p>qu'elle contient le bon code HTTP.</p></li></ol><hr><h1>7. Les fixtures pytest</h1><p>Une fixture sert à préparer un environnement ou des données communes à plusieurs tests.</p><p>Déclaration :</p><pre><code class="language-python">@pytest.fixture
def ma_fixture():
    ...
</code></pre><p>Utilisation :</p><pre><code class="language-python">def test_mon_test(ma_fixture):
    ...
</code></pre><p>Pytest détecte automatiquement la fixture.</p><p>Conceptuellement :</p><pre><code class="language-text">Fixture
   ↓
préparation
   ↓
Test
   ↓
assertions
   ↓
nettoyage éventuel
</code></pre><hr><h1>8. <code inline="">monkeypatch</code></h1><p><code inline="">monkeypatch</code> permet de modifier temporairement une valeur pendant un test.</p><p>Dans <code inline="">validations.py</code> :</p><pre><code class="language-python">DOCS_USER = os.environ.get("DOCS_USER")
DOCS_PASSWORD = os.environ.get("DOCS_PASSWORD")
</code></pre><p>Pour modifier temporairement ces valeurs :</p><pre><code class="language-python">monkeypatch.setattr(validations, "DOCS_USER", "admin")
monkeypatch.setattr(validations, "DOCS_PASSWORD", "secret")
</code></pre><p>Les modifications sont automatiquement annulées après le test.</p><p>Cela évite de modifier durablement l'état du module.</p><hr><h1>9. Exemple de fixture avec <code inline="">monkeypatch</code></h1><p>Pour éviter de répéter :</p><pre><code class="language-python">monkeypatch.setattr(validations, "DOCS_USER", "admin")
monkeypatch.setattr(validations, "DOCS_PASSWORD", "secret")
</code></pre><p>on peut créer une fixture :</p><pre><code class="language-python">@pytest.fixture
def docs_credentials(monkeypatch):
    monkeypatch.setattr(validations, "DOCS_USER", "admin")
    monkeypatch.setattr(validations, "DOCS_PASSWORD", "secret")

    return HTTPBasicCredentials(
        username="admin",
        password="secret",
    )
</code></pre><p>Puis :</p><pre><code class="language-python">def test_verify_docs_valid_credentials(docs_credentials):
    result = validations.verify_docs(docs_credentials)

    assert result == "admin"
</code></pre><p>La préparation commune est ainsi factorisée.</p><hr><h1>10. Les tests de <code inline="">validations.py</code></h1><p>Les principaux comportements identifiés sont :</p>
Situation | Résultat attendu
-- | --
Bons identifiants | Nom utilisateur retourné
Mauvais utilisateur | 401
Mauvais mot de passe | 401
Documentation non configurée | 503

<p>Nous avons ainsi obtenu :</p><pre><code class="language-text">app/validations.py → 100 % de couverture
</code></pre><hr><h1>11. Tester une application FastAPI avec <code inline="">TestClient</code></h1><p>Pour tester les routes HTTP, on peut utiliser :</p><pre><code class="language-python">from fastapi.testclient import TestClient
</code></pre><p>Puis :</p><pre><code class="language-python">client = TestClient(app)
</code></pre><p>Cela permet de simuler des requêtes HTTP sans démarrer un serveur Uvicorn.</p><p>Exemple :</p><pre><code class="language-python">response = client.get("/docs")

assert response.status_code == 401
</code></pre><p>Le chemin testé est alors :</p><pre><code class="language-text">Requête HTTP
    ↓
FastAPI
    ↓
Route
    ↓
Dépendances
    ↓
Fonction
    ↓
Réponse HTTP
</code></pre><p>C'est un <strong>test d'intégration/API</strong>, contrairement au test unitaire qui appelle directement une fonction.</p><hr><h1>12. Tester l'authentification HTTP Basic</h1><p>Le <code inline="">TestClient</code> permet aussi d'envoyer des identifiants :</p><pre><code class="language-python">response = client.get(
    "/docs",
    auth=("admin", "secret"),
)
</code></pre><p>Cela permet de vérifier l'ensemble du fonctionnement FastAPI :</p><pre><code class="language-text">HTTP Basic
   ↓
Depends(verify_docs)
   ↓
vérification des identifiants
   ↓
réponse HTTP
</code></pre><hr><h1>13. Mesurer la couverture avec <code inline="">pytest-cov</code></h1><p>Pour connaître la couverture :</p><pre><code class="language-bash">python3 -m pytest --cov=app
</code></pre><p>Tests + couverture détaillée :</p><pre><code class="language-bash">python3 -m pytest -v --cov=app --cov-report=term-missing
</code></pre><p>Cette commande est maintenant notre commande principale pour avoir <strong>les deux informations en une seule fois</strong>.</p><p>Elle fournit :</p><pre><code class="language-text">Résultat des tests
       +
Couverture du code
</code></pre><hr><h1>14. Comprendre la couverture</h1><p>Exemple :</p><pre><code class="language-text">Name                      Stmts   Miss  Cover
------------------------------------------------
app/validations.py           17      0   100%
app/routes/houblons.py       26      8    69%
------------------------------------------------
TOTAL                       109     23    79%
</code></pre><p>Signification :</p><pre><code class="language-text">Stmts
→ lignes prises en compte

Miss
→ lignes non exécutées

Cover
→ pourcentage de couverture
</code></pre><p>La couverture indique donc quelle partie du code est exécutée par les tests.</p><hr><h1>15. Voir les lignes non couvertes</h1><p>Commande :</p><pre><code class="language-bash">python3 -m pytest --cov=app --cov-report=term-missing
</code></pre><p>Exemple :</p><pre><code class="language-text">app/routes/houblons.py   26   8   69%   18,23,28,33,38-40
</code></pre><p>Les nombres correspondent aux lignes de code qui n'ont pas été exécutées pendant les tests.</p><hr><h1>16. Générer un rapport HTML</h1><p>Commande :</p><pre><code class="language-bash">python3 -m pytest --cov=app --cov-report=html
</code></pre><p>Cela crée :</p><pre><code class="language-text">htmlcov/
</code></pre><p>avec notamment :</p><pre><code class="language-text">htmlcov/index.html
</code></pre><p>Le rapport HTML permet de parcourir les fichiers et d'identifier visuellement les lignes couvertes ou non.</p><hr><h1>17. La couverture actuelle du projet</h1><p>Après les premiers tests, nous avons obtenu :</p><pre><code class="language-text">TOTAL : 79 %
</code></pre><p>Avec notamment :</p><pre><code class="language-text">validations.py      100 %
main.py              91 %
relations.py         75 %
houblons.py          69 %
db_config.py         75 %
connection.py        22 %
</code></pre><p>Le faible score de <code inline="">connection.py</code> est normal à ce stade puisque les tests de base de données n'ont pas encore été développés.</p><p>Il ne faut pas chercher automatiquement 100 % partout.</p><p>La couverture est un <strong>indicateur</strong>, pas une preuve de qualité absolue.</p><hr><h1>18. Tester <code inline="">connection.py</code></h1><p>Le code étudié :</p><pre><code class="language-python">from app.db_config import get_db


def execute_query(query, params=None):
    conn = get_db()

    try:
        cur = conn.cursor()
        cur.execute(query, params or ())

        rows = cur.fetchall()

        return [dict(row) for row in rows]

    finally:
        conn.close()
</code></pre><p>Cette fonction dialogue avec la base de données.</p><p>Pour un test unitaire, on évite de se connecter réellement à PostgreSQL.</p><p>On crée des objets fictifs :</p><pre><code class="language-text">execute_query()
      ↓
get_db()
      ↓
fausse connexion
      ↓
faux curseur
      ↓
résultat contrôlé
</code></pre><hr><h1>19. Remplacer <code inline="">get_db()</code> avec <code inline="">monkeypatch</code></h1><p>Exemple :</p><pre><code class="language-python">monkeypatch.setattr(connection, "get_db", lambda: fake_conn)
</code></pre><p>Cela signifie :</p><blockquote><p>pendant ce test, lorsque <code inline="">connection.get_db()</code> est appelé, retourner <code inline="">fake_conn</code>.</p></blockquote><p>La vraie base de données n'est donc pas utilisée.</p><hr><h1>20. Faux objets pour tester la DB</h1><p>La fonction <code inline="">execute_query()</code> utilise :</p><pre><code class="language-python">conn.cursor()
cur.execute(...)
cur.fetchall()
conn.close()
</code></pre><p>Le faux objet doit donc fournir ces méthodes.</p><p>Exemple :</p><pre><code class="language-python">class FakeCursor:
    def execute(self, query, params):
        assert query == "SELECT * FROM houblons"
        assert params == ()

    def fetchall(self):
        return [
            {"id": 1, "nom": "Cascade"},
            {"id": 2, "nom": "Centennial"},
        ]
</code></pre><p>Puis la fausse connexion :</p><pre><code class="language-python">class FakeConnection:
    def __init__(self):
        self.closed = False

    def cursor(self):
        return FakeCursor()

    def close(self):
        self.closed = True
</code></pre><hr><h1>21. Tester le résultat de <code inline="">execute_query()</code></h1><p>Exemple :</p><pre><code class="language-python">def test_execute_query(monkeypatch):
    fake_conn = FakeConnection()

    monkeypatch.setattr(
        connection,
        "get_db",
        lambda: fake_conn,
    )

    result = connection.execute_query(
        "SELECT * FROM houblons"
    )

    assert result == [
        {"id": 1, "nom": "Cascade"},
        {"id": 2, "nom": "Centennial"},
    ]

    assert fake_conn.closed is True
</code></pre><p>Ce test vérifie plusieurs choses :</p><pre><code class="language-text">connexion obtenue
       ↓
requête exécutée
       ↓
résultats récupérés
       ↓
résultats convertis en dict
       ↓
connexion fermée
</code></pre><hr><h1>22. Tester le <code inline="">finally</code></h1><p>Dans <code inline="">connection.py</code> :</p><pre><code class="language-python">finally:
    conn.close()
</code></pre><p>Le <code inline="">finally</code> garantit que la connexion est fermée même lorsqu'une erreur survient.</p><p>C'est donc un comportement important à tester.</p><p>On peut créer un faux curseur qui provoque une erreur :</p><pre><code class="language-python">class FakeCursor:
    def execute(self, query, params):
        raise RuntimeError("Erreur SQL")
</code></pre><p>Puis vérifier que :</p><pre><code class="language-python">fake_conn.closed is True
</code></pre><p>même après l'exception.</p><p>Cela permet de tester une propriété importante de la gestion des ressources.</p><hr><h1>23. Pourquoi ne pas utiliser la vraie base de données dans ces tests ?</h1><p>Les tests unitaires doivent être :</p><pre><code class="language-text">rapides
répétables
isolés
prévisibles
</code></pre><p>Utiliser la vraie base de données peut introduire :</p><pre><code class="language-text">données présentes ou absentes
problèmes réseau
configuration locale
modifications de données
dépendances externes
</code></pre><p>Pour les tests de <code inline="">connection.py</code>, on utilise donc des objets fictifs.</p><p>Les tests d'intégration avec une vraie base de données pourront être ajoutés séparément.</p><hr><h1>24. Tests unitaires et tests d'intégration</h1><p>Dans CarteHoublon :</p><pre><code class="language-text">Tests unitaires
    ↓
test_validations.py
test_connection.py
</code></pre><p>Ils testent directement les fonctions avec des dépendances contrôlées.</p><p>Et :</p><pre><code class="language-text">Tests d'intégration/API
    ↓
test_main.py
test_houblons.py
test_relations.py
</code></pre><p>Ils vérifient le fonctionnement global de FastAPI et de ses routes.</p><hr><h1>25. Ruff et pytest</h1><p>Les deux outils n'ont pas le même objectif.</p><pre><code class="language-text">pytest
    ↓
"Est-ce que le comportement fonctionne ?"
</code></pre><pre><code class="language-text">Ruff
    ↓
"Est-ce que le code respecte les règles de qualité définies ?"
</code></pre><p>Par exemple :</p><pre><code class="language-text">I001
→ imports mal organisés

B008
→ appel de Depends() dans un argument par défaut
</code></pre><p>Dans le cas de FastAPI, <code inline="">Depends()</code> est une utilisation volontaire et normale du framework ; Ruff peut donc être configuré ou contourné ponctuellement.</p><hr><h1>26. Commande de vérification complète actuellement utilisée</h1><p>Pour obtenir les résultats des tests et la couverture dans une seule commande :</p><pre><code class="language-bash">python3 -m pytest -v --cov=app --cov-report=term-missing
</code></pre><p>Pour le lint :</p><pre><code class="language-bash">ruff check .
</code></pre><p>Pour corriger automatiquement les problèmes Ruff corrigibles :</p><pre><code class="language-bash">ruff check --fix .
</code></pre><hr><h1>27. Workflow de développement</h1><p>Le workflow construit progressivement est :</p><pre><code class="language-text">Modification du code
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
Tests automatiques
       ↓
Pull Request
       ↓
Review
       ↓
Merge
</code></pre><p>L'objectif final est que les contrôles importants soient automatisés avant l'intégration dans <code inline="">main</code>.</p><hr><h1>28. Bonnes pratiques retenues</h1><h3>Tester les comportements</h3><p>Ne pas chercher uniquement à exécuter des lignes : les tests doivent vérifier des résultats ou des comportements.</p><h3>Isoler les dépendances externes</h3><p>Pour les tests unitaires :</p><pre><code class="language-text">base de données
fichiers
services externes
variables d'environnement
</code></pre><p>peuvent être remplacés par des fixtures, <code inline="">monkeypatch</code> ou des objets fictifs.</p><h3>Ne pas chercher 100 % à tout prix</h3><p>Une bonne couverture est utile, mais la qualité des assertions et des scénarios est plus importante qu'un pourcentage artificiellement élevé.</p><h3>Ne pas modifier la vraie base de données pendant les tests</h3><p>Les tests de base de données doivent utiliser une base isolée ou des dépendances remplacées.</p></body></html>