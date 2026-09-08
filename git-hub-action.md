<html><head></head><body><h1>🧪 GitHub Actions — Tests automatisés</h1><h2>🎯 Objectif</h2><p>Le fichier <code inline="">.github/workflows/tests.yml</code> permet d'automatiser l'exécution des tests du projet <strong>CarteHoublon</strong> grâce à <strong>GitHub Actions</strong>.</p><p>À chaque <code inline="">push</code> ou création/mise à jour d'une <strong>Pull Request</strong>, GitHub démarre automatiquement un environnement Linux, installe Python et les dépendances du projet, puis exécute les tests avec <code inline="">pytest</code>.</p><p>Le workflow génère également :</p><ul><li><p>un rapport de couverture directement dans les logs ;</p></li><li><p>un rapport HTML détaillé de la couverture ;</p></li><li><p>un rapport XML destiné notamment à <strong>SonarQube</strong> ;</p></li><li><p>un <strong>Artifact GitHub</strong> permettant de récupérer le rapport HTML.</p></li></ul><hr><h2>📁 Emplacement du fichier</h2><p>Le workflow se trouve dans :</p><pre><code class="language-text">.github/
└── workflows/
    └── tests.yml
</code></pre><p>GitHub détecte automatiquement les fichiers YAML présents dans <code inline="">.github/workflows/</code>.</p><hr><h1>📄 Fichier <code inline="">tests.yml</code></h1><pre><code class="language-yaml">name: Tests

on:
  push:
  pull_request:

jobs:
  tests:
    runs-on: ubuntu-latest

    steps:
      - name: Récupérer le code
        uses: actions/checkout@v7

      - name: Installer Python
        uses: actions/setup-python@v7
        with:
          python-version: "3.9"

      - name: Installer les dépendances
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install pytest-cov

      - name: Lancer les tests
        run: |
          python -m pytest -v \
            --cov=app \
            --cov-report=term-missing \
            --cov-report=html:htmlcov \
            --cov-report=xml:coverage.xml

      - name: Publier le rapport HTML
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: pytest-html-report
          path: htmlcov/
</code></pre><hr><h1>🔎 Explication du workflow</h1><h2>1. Nom du workflow</h2><pre><code class="language-yaml">name: Tests
</code></pre><p>Définit le nom qui sera affiché dans l'onglet <strong>Actions</strong> de GitHub.</p><p>Dans GitHub Actions, le workflow apparaîtra donc sous le nom :</p><blockquote><p><strong>Tests</strong></p></blockquote><hr><h2>2. Déclenchement du workflow</h2><pre><code class="language-yaml">on:
  push:
  pull_request:
</code></pre><p>Le workflow est automatiquement exécuté dans deux situations.</p><h3><code inline="">push</code></h3><pre><code class="language-yaml">push:
</code></pre><p>Le workflow est lancé lorsqu'un commit est envoyé (<code inline="">push</code>) vers le dépôt GitHub.</p><h3><code inline="">pull_request</code></h3><pre><code class="language-yaml">pull_request:
</code></pre><p>Le workflow est également lancé lorsqu'une Pull Request est créée ou mise à jour.</p><p>Cela permet de vérifier automatiquement que les tests passent avant de fusionner une modification.</p><h3>Schéma</h3><pre><code class="language-text">Développeur
    │
    ├── git push ──────────────┐
    │                          │
    └── Pull Request ──────────┤
                               ↓
                         GitHub Actions
                               │
                               ↓
                           pytest
</code></pre><hr><h1>3. Définition du job</h1><pre><code class="language-yaml">jobs:
  tests:
</code></pre><p>Un workflow peut contenir plusieurs jobs.</p><p>Ici, nous avons un seul job appelé <code inline="">tests</code>.</p><p>Son objectif est d'installer l'environnement nécessaire et d'exécuter les tests.</p><hr><h1>4. Système utilisé</h1><pre><code class="language-yaml">runs-on: ubuntu-latest
</code></pre><p>Le job est exécuté sur une machine virtuelle Linux fournie par GitHub.</p><p>Cela permet d'avoir un environnement propre à chaque exécution.</p><pre><code class="language-text">GitHub
   │
   ↓
Machine virtuelle Ubuntu
   │
   ├── Python
   ├── dépendances
   └── pytest
</code></pre><hr><h1>5. Les étapes du job</h1><p>Toutes les opérations du job se trouvent dans :</p><pre><code class="language-yaml">steps:
</code></pre><p>Chaque élément de <code inline="">steps</code> représente une étape exécutée successivement.</p><hr><h2>5.1 Récupération du code</h2><pre><code class="language-yaml">- name: Récupérer le code
  uses: actions/checkout@v7
</code></pre><p>Cette action récupère le contenu du dépôt GitHub dans la machine virtuelle.</p><p>Sans cette étape, la machine GitHub Actions ne disposerait pas du code de CarteHoublon à tester.</p><hr><h2>5.2 Installation de Python</h2><pre><code class="language-yaml">- name: Installer Python
  uses: actions/setup-python@v7
  with:
    python-version: "3.9"
</code></pre><p>Cette étape installe et configure Python 3.9 dans l'environnement GitHub Actions.</p><p>Le projet utilise donc la même version de Python que celle définie dans le workflow.</p><hr><h1>6. Installation des dépendances</h1><pre><code class="language-yaml">- name: Installer les dépendances
  run: |
    python -m pip install --upgrade pip
    pip install -r requirements.txt
    pip install pytest-cov
</code></pre><p>Cette étape utilise des commandes shell.</p><h3>Mise à jour de pip</h3><pre><code class="language-bash">python -m pip install --upgrade pip
</code></pre><p>Met à jour <code inline="">pip</code>, le gestionnaire de paquets Python.</p><h3>Installation du projet</h3><pre><code class="language-bash">pip install -r requirements.txt
</code></pre><p>Installe les dépendances définies dans <code inline="">requirements.txt</code>.</p><h3>Installation de pytest-cov</h3><pre><code class="language-bash">pip install pytest-cov
</code></pre><p>Installe le plugin <code inline="">pytest-cov</code>.</p><p>Il permet à pytest de calculer la <strong>couverture du code par les tests</strong> et de générer différents rapports.</p><hr><h1>7. Exécution des tests</h1><pre><code class="language-yaml">- name: Lancer les tests
  run: |
    python -m pytest -v \
      --cov=app \
      --cov-report=term-missing \
      --cov-report=html:htmlcov \
      --cov-report=xml:coverage.xml
</code></pre><p>C'est l'étape principale du workflow.</p><hr><h2><code inline="">python -m pytest</code></h2><pre><code class="language-bash">python -m pytest
</code></pre><p>Lance le framework de tests <code inline="">pytest</code>.</p><p>Pytest recherche automatiquement les tests dans le projet, notamment les fichiers du type :</p><pre><code class="language-text">test_*.py
*_test.py
</code></pre><hr><h2>Option <code inline="">-v</code></h2><pre><code class="language-bash">-v
</code></pre><p>Signifie <strong>verbose</strong>.</p><p>Elle permet d'obtenir davantage de détails dans les logs GitHub Actions.</p><p>Par exemple :</p><pre><code class="language-text">test_validations.py::test_validation_nom PASSED
test_validations.py::test_validation_email PASSED
</code></pre><hr><h1>8. Calcul de la couverture</h1><pre><code class="language-bash">--cov=app
</code></pre><p>Indique à <code inline="">pytest-cov</code> de mesurer la couverture du code présent dans le dossier :</p><pre><code class="language-text">app/
</code></pre><p>La couverture permet de savoir quelle proportion du code est réellement exécutée par les tests.</p><p>Exemple :</p><pre><code class="language-text">Name                         Stmts   Miss  Cover
------------------------------------------------
app/main.py                     20      2    90%
app/validations.py              35      5    86%
app/routes/houblons.py          40     10    75%
------------------------------------------------
TOTAL                           95     17    82%
</code></pre><hr><h1>9. Rapport dans les logs</h1><pre><code class="language-bash">--cov-report=term-missing
</code></pre><p>Affiche le résultat de la couverture directement dans les logs GitHub Actions.</p><p>L'option <code inline="">term-missing</code> permet également d'indiquer les lignes qui ne sont pas couvertes.</p><p>Cela permet de voir rapidement le résultat sans avoir besoin de télécharger un rapport.</p><hr><h1>10. Génération du rapport HTML</h1><pre><code class="language-bash">--cov-report=html:htmlcov
</code></pre><p>Cette option demande à <code inline="">pytest-cov</code> de générer un rapport HTML dans :</p><pre><code class="language-text">htmlcov/
</code></pre><p>Le dossier est créé automatiquement par pytest-cov.</p><p>Il n'est donc <strong>pas nécessaire de créer ce dossier manuellement</strong>.</p><p>On obtient notamment :</p><pre><code class="language-text">htmlcov/
├── index.html
├── ...
</code></pre><p>Le fichier <code inline="">index.html</code> permet de consulter la couverture dans un navigateur.</p><p>Le rapport HTML est plus détaillé que celui affiché dans les logs.</p><hr><h1>11. Génération du rapport XML</h1><pre><code class="language-bash">--cov-report=xml:coverage.xml
</code></pre><p>Cette option génère un rapport XML :</p><pre><code class="language-text">coverage.xml
</code></pre><p>Ce fichier contient les informations de couverture dans un format standard exploitable par d'autres outils.</p><p>Dans notre projet, il sera notamment utilisé par <strong>SonarQube</strong>.</p><p>Il est donc important de conserver cette génération :</p><pre><code class="language-bash">--cov-report=xml:coverage.xml
</code></pre><p>⚠️ Il ne faut pas mettre d'espace après <code inline="">xml:</code>.</p><p>Correct :</p><pre><code class="language-bash">--cov-report=xml:coverage.xml
</code></pre><p>Incorrect :</p><pre><code class="language-bash">--cov-report=xml: coverage.xml
</code></pre><hr><h1>12. Publication du rapport HTML</h1><pre><code class="language-yaml">- name: Publier le rapport HTML
  if: always()
  uses: actions/upload-artifact@v4
  with:
    name: pytest-html-report
    path: htmlcov/
</code></pre><p>Cette étape permet de conserver le rapport HTML généré précédemment.</p><hr><h2><code inline="">if: always()</code></h2><pre><code class="language-yaml">if: always()
</code></pre><p>Demande à GitHub Actions d'exécuter cette étape même si une étape précédente a échoué.</p><p>C'est utile pour conserver le rapport de couverture lorsqu'un test échoue.</p><hr><h2><code inline="">actions/upload-artifact@v4</code></h2><pre><code class="language-yaml">uses: actions/upload-artifact@v4
</code></pre><p>Cette action officielle de GitHub permet de sauvegarder des fichiers générés pendant le workflow.</p><p>Ici, nous sauvegardons le dossier :</p><pre><code class="language-text">htmlcov/
</code></pre><hr><h2>Nom de l'Artifact</h2><pre><code class="language-yaml">name: pytest-html-report
</code></pre><p>L'Artifact sera visible dans GitHub sous le nom :</p><pre><code class="language-text">pytest-html-report
</code></pre><p>Il pourra être récupéré depuis l'exécution du workflow.</p><hr><h2>Dossier sauvegardé</h2><pre><code class="language-yaml">path: htmlcov/
</code></pre><p>Indique à GitHub quel fichier ou dossier doit être sauvegardé.</p><p>Dans notre cas :</p><pre><code class="language-text">htmlcov/
</code></pre><hr><h1>📊 Résultat global</h1><p>Le workflow produit donc plusieurs résultats :</p><pre><code class="language-text">                         GitHub Actions
                               │
                               ↓
                            pytest
                               │
              ┌────────────────┼────────────────┐
              ↓                ↓                ↓
         Tests réussis    Rapport HTML      Rapport XML
              │                │                │
              │             htmlcov/        coverage.xml
              │                │                │
              ↓                ↓                ↓
          GitHub          Artifact GitHub    SonarQube
</code></pre><hr><h1>🎯 Rôle de chaque rapport</h1>
Élément | Utilisation
-- | --
Résultat pytest | Vérifier que les tests passent
term-missing | Voir la couverture directement dans les logs
htmlcov/ | Consulter le détail de la couverture dans un navigateur
coverage.xml | Fournir les données de couverture à SonarQube
pytest-html-report | Télécharger le rapport HTML depuis GitHub

<hr><h1>🔄 Cycle complet</h1><p>À chaque <code inline="">push</code> ou Pull Request :</p><pre><code class="language-text">1. GitHub détecte le changement
          ↓
2. GitHub Actions démarre Ubuntu
          ↓
3. Le dépôt est récupéré
          ↓
4. Python 3.9 est installé
          ↓
5. Les dépendances sont installées
          ↓
6. pytest exécute les tests
          ↓
7. La couverture est calculée
          ↓
8. htmlcov/ est généré
          ↓
9. coverage.xml est généré
          ↓
10. htmlcov/ est sauvegardé comme Artifact
</code></pre><hr><h1>🚀 Évolution prévue avec SonarQube</h1><p>La prochaine étape consiste à utiliser le fichier :</p><pre><code class="language-text">coverage.xml
</code></pre><p>pour alimenter l'analyse SonarQube.</p><p>Le workflow évoluera alors vers :</p><pre><code class="language-text">GitHub Actions
      │
      ↓
    pytest
      │
      ├── Tests
      ├── htmlcov/
      └── coverage.xml
                   │
                   ↓
              SonarQube
                   │
          ┌────────┴────────┐
          ↓                 ↓
      Coverage         Analyse qualité
                            │
                            ↓
                       Quality Gate
</code></pre><p>L'objectif final est de pouvoir vérifier automatiquement la qualité du projet lors des Pull Requests.</p></body></html>