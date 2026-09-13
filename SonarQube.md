<html><head></head><body><h1>Intégration de SonarCloud au projet</h1><h2>Objectif</h2><p>L'objectif est d'intégrer <strong>SonarCloud</strong> au projet afin d'analyser automatiquement le code à chaque modification du dépôt GitHub.</p><p>L'intégration permet notamment de :</p><ul><li><p>détecter les bugs potentiels ;</p></li><li><p>détecter les vulnérabilités ;</p></li><li><p>identifier les problèmes de maintenabilité ;</p></li><li><p>contrôler les duplications de code ;</p></li><li><p>mesurer la couverture des tests ;</p></li><li><p>vérifier automatiquement une <strong>Quality Gate</strong> ;</p></li><li><p>afficher la qualité du projet directement dans SonarCloud.</p></li></ul><p>L'analyse est exécutée automatiquement avec <strong>GitHub Actions</strong>.</p><hr><h1>1. Création du projet SonarCloud</h1><p>Le projet GitHub doit d'abord être relié à SonarCloud.</p><p>Dans SonarCloud :</p><ol><li><p>Se connecter avec le compte GitHub.</p></li><li><p>Importer l'organisation ou le dépôt GitHub.</p></li><li><p>Sélectionner le dépôt à analyser.</p></li><li><p>Vérifier que le projet est bien associé au dépôt GitHub.</p></li></ol><p>Dans notre cas :</p><pre><code class="language-text">GitHub repository : DimitriGerson/cartehoublon
SonarCloud project : DimitriGerson_cartehoublon
SonarCloud organization : dimitrigerson
</code></pre><p>Le projet SonarCloud est donc lié au dépôt GitHub.</p><hr><h1>2. Désactivation de l'analyse automatique</h1><p>SonarCloud propose une analyse automatique du dépôt.</p><p>Cependant, dans notre cas, nous voulons contrôler l'analyse depuis <strong>GitHub Actions</strong>.</p><p>Il faut donc utiliser l'analyse via CI/CD et désactiver l'analyse automatique de SonarCloud.</p><p>Dans SonarCloud :</p><pre><code class="language-text">Project
└── Administration
    └── Analysis method
</code></pre><p>Puis sélectionner la méthode utilisant <strong>GitHub Actions / CI</strong>.</p><p>Cela évite d'avoir deux systèmes d'analyse concurrents.</p><hr><h1>3. Création du token SonarCloud</h1><p>GitHub Actions doit pouvoir s'authentifier auprès de SonarCloud.</p><p>Un token SonarCloud est donc nécessaire.</p><p>Le token est ensuite enregistré dans GitHub sous forme de <strong>Secret</strong>.</p><p>Dans GitHub :</p><pre><code class="language-text">Repository
└── Settings
    └── Secrets and variables
        └── Actions
</code></pre><p>Créer un secret nommé :</p><pre><code class="language-text">SONAR_TOKEN
</code></pre><p>La valeur correspond au token généré dans SonarCloud.</p><blockquote><p>Le token ne doit jamais être écrit directement dans le dépôt GitHub.</p></blockquote><hr><h1>4. Fichier sonar-project.properties</h1><p>Un fichier <code inline="">sonar-project.properties</code> est placé à la racine du projet.</p><p>Configuration utilisée :</p><pre><code class="language-properties">sonar.projectKey=DimitriGerson_cartehoublon
sonar.organization=dimitrigerson

sonar.sources=app,static
sonar.tests=tests

sonar.python.coverage.reportPaths=coverage.xml

sonar.exclusions=**/__pycache__/**,**/.venv/**,**/venv/**,legacy/**

sonar.sourceEncoding=UTF-8
</code></pre><h2>Explication</h2><h3>Project key</h3><pre><code class="language-properties">sonar.projectKey=DimitriGerson_cartehoublon
</code></pre><p>Identifie le projet dans SonarCloud.</p><h3>Organisation</h3><pre><code class="language-properties">sonar.organization=dimitrigerson
</code></pre><p>Indique l'organisation SonarCloud à laquelle appartient le projet.</p><h3>Sources</h3><pre><code class="language-properties">sonar.sources=app,static
</code></pre><p>Les répertoires contenant le code à analyser sont :</p><pre><code class="language-text">app/
static/
</code></pre><p>Cela permet notamment d'analyser :</p><ul><li><p>le code Python de <code inline="">app/</code> ;</p></li><li><p>le JavaScript et le HTML de <code inline="">static/</code>.</p></li></ul><h3>Tests</h3><pre><code class="language-properties">sonar.tests=tests
</code></pre><p>Le répertoire contenant les tests Python est :</p><pre><code class="language-text">tests/
</code></pre><h3>Couverture Python</h3><pre><code class="language-properties">sonar.python.coverage.reportPaths=coverage.xml
</code></pre><p>SonarCloud utilise le fichier <code inline="">coverage.xml</code> généré par <code inline="">pytest-cov</code>.</p><h3>Exclusions</h3><pre><code class="language-properties">sonar.exclusions=**/__pycache__/**,**/.venv/**,**/venv/**,legacy/**
</code></pre><p>Ces répertoires ne sont pas analysés :</p><ul><li><p><code inline="">__pycache__</code></p></li><li><p>environnements virtuels Python ;</p></li><li><p>ancien code situé dans <code inline="">legacy/</code>.</p></li></ul><hr><h1>5. Configuration de GitHub Actions</h1><p>Le workflow GitHub Actions permet d'exécuter les tests puis l'analyse SonarCloud.</p><p>Fichier :</p><pre><code class="language-text">.github/workflows/tests.yml
</code></pre><p>Configuration actuelle :</p><pre><code class="language-yaml">name: Tests

on:
  push:
  pull_request:

jobs:
  tests:
    runs-on: ubuntu-latest

    steps:
      - name: Récupérer le code
        uses: actions/checkout@v7
        with:
          fetch-depth: 0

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

      - name: Analyse SonarCloud
        uses: SonarSource/sonarqube-scan-action@v6
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
</code></pre><hr><h1>6. Génération du rapport de couverture</h1><p>La commande utilisée pour les tests est :</p><pre><code class="language-bash">python -m pytest -v \
  --cov=app \
  --cov-report=term-missing \
  --cov-report=html:htmlcov \
  --cov-report=xml:coverage.xml
</code></pre><p>Elle produit plusieurs résultats.</p><h3>Rapport dans le terminal</h3><pre><code class="language-text">--cov-report=term-missing
</code></pre><p>Permet de voir la couverture directement dans les logs GitHub Actions.</p><h3>Rapport HTML</h3><pre><code class="language-text">--cov-report=html:htmlcov
</code></pre><p>Génère un rapport HTML dans :</p><pre><code class="language-text">htmlcov/
</code></pre><p>Ce rapport est ensuite publié comme artefact GitHub Actions.</p><h3>Rapport XML</h3><pre><code class="language-text">--cov-report=xml:coverage.xml
</code></pre><p>Génère :</p><pre><code class="language-text">coverage.xml
</code></pre><p>Ce fichier est celui utilisé par SonarCloud.</p><hr><h1>7. Analyse SonarCloud</h1><p>L'étape :</p><pre><code class="language-yaml">- name: Analyse SonarCloud
  uses: SonarSource/sonarqube-scan-action@v6
  env:
    SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
</code></pre><p>lance l'analyse du projet.</p><p>SonarCloud détecte automatiquement les langages présents dans les répertoires configurés.</p><p>Dans notre projet, l'analyse porte notamment sur :</p><pre><code class="language-text">Python
JavaScript
HTML
CSS
</code></pre><hr><h1>8. Vérification de la couverture</h1><p>Lors de l'analyse, SonarCloud récupère :</p><pre><code class="language-text">coverage.xml
</code></pre><p>Le log GitHub Actions doit notamment contenir une ligne similaire à :</p><pre><code class="language-text">Parsing report '/home/runner/work/cartehoublon/cartehoublon/coverage.xml'
</code></pre><p>Cela confirme que SonarCloud a bien trouvé et interprété le rapport de couverture Python.</p><hr><h1>9. Quality Gate</h1><p>La Quality Gate permet de déterminer automatiquement si le code respecte les critères de qualité définis par SonarCloud.</p><p>La Quality Gate utilisée contient actuellement les conditions suivantes sur le <strong>New Code</strong> :</p>
Condition | Seuil
-- | --
Reliability Rating | A
Security Rating | A
Maintainability Rating | A
Security Hotspots Reviewed | 100 %
Coverage | ≥ 80 %
Duplicated Lines | ≤ 3 %

<p>Les conditions s'appliquent au <strong>nouveau code</strong>, et non nécessairement à l'ensemble du projet.</p><hr><h1>10. Pourquoi une couverture globale de 52,2 % peut passer</h1><p>La couverture affichée sur le projet peut être par exemple :</p><pre><code class="language-text">Coverage : 52,2 %
</code></pre><p>Cela ne signifie pas nécessairement que la Quality Gate doit échouer.</p><p>La Quality Gate actuelle demande :</p><pre><code class="language-text">Coverage on New Code &gt;= 80 %
</code></pre><p>Elle vérifie donc principalement la couverture du <strong>nouveau code</strong>.</p><p>Il est ainsi possible d'avoir :</p><pre><code class="language-text">Couverture globale : 52,2 %
Couverture du nouveau code : &gt;= 80 %
Quality Gate : Passed
</code></pre><p>Cette approche permet d'améliorer progressivement la couverture sans devoir immédiatement atteindre 80 % sur l'intégralité du code historique.</p><hr><h1>11. Particularité des petites modifications</h1><p>L'organisation possède également le réglage :</p><pre><code class="language-text">Ignore duplication and coverage on small changes
</code></pre><p>Les conditions concernant la couverture et les duplications du nouveau code peuvent être ignorées lorsqu'une modification contient moins de <strong>20 nouvelles lignes</strong>.</p><p>Cela peut expliquer pourquoi une petite modification ne fait pas nécessairement échouer la Quality Gate même si la couverture n'atteint pas immédiatement 80 %.</p><hr><h1>12. Branches et plan SonarCloud</h1><p>Lors des tests de configuration, l'analyse a été effectuée sur :</p><pre><code class="language-text">test/branchement-sonarqube
</code></pre><p>L'analyse SonarCloud a bien réussi.</p><p>Cependant, le plan SonarCloud utilisé ne conserve/analyse que la branche principale :</p><pre><code class="language-text">main
</code></pre><p>Les analyses effectuées sur les branches secondaires peuvent donc apparaître comme non analysées avec le plan actuel.</p><p>Pour l'analyse définitive, les changements doivent être fusionnés dans :</p><pre><code class="language-text">main
</code></pre><p>Une nouvelle exécution GitHub Actions déclenche alors l'analyse de la branche principale.</p><hr><h1>13. Vérification du fonctionnement</h1><p>Une intégration fonctionnelle doit produire dans les logs GitHub Actions :</p><pre><code class="language-text">ANALYSIS SUCCESSFUL
</code></pre><p>et :</p><pre><code class="language-text">EXECUTION SUCCESS
</code></pre><p>La présence de ces messages signifie que :</p><ul><li><p>GitHub Actions a réussi à exécuter le scanner ;</p></li><li><p>le token SonarCloud est valide ;</p></li><li><p>l'organisation est correctement configurée ;</p></li><li><p>le projet SonarCloud est correctement identifié ;</p></li><li><p>le code a été analysé ;</p></li><li><p>le rapport <code inline="">coverage.xml</code> a été trouvé ;</p></li><li><p>le rapport de couverture a été importé ;</p></li><li><p>l'analyse a été envoyée à SonarCloud.</p></li></ul><hr><h1>14. Badge SonarCloud dans le README</h1><p>Il est possible d'afficher le résultat de la Quality Gate directement dans le README du projet.</p><p>Ajouter :</p><pre><code class="language-markdown">[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=DimitriGerson_cartehoublon&amp;metric=alert_status)](https://sonarcloud.io/summary/new_code?id=DimitriGerson_cartehoublon)
</code></pre><p>Il est également possible d'afficher la couverture :</p><pre><code class="language-markdown">[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=DimitriGerson_cartehoublon&amp;metric=coverage)](https://sonarcloud.io/summary/new_code?id=DimitriGerson_cartehoublon)
</code></pre><p>Exemple :</p><pre><code class="language-markdown"># Carte Houblon

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=DimitriGerson_cartehoublon&amp;metric=alert_status)](https://sonarcloud.io/summary/new_code?id=DimitriGerson_cartehoublon)

[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=DimitriGerson_cartehoublon&amp;metric=coverage)](https://sonarcloud.io/summary/new_code?id=DimitriGerson_cartehoublon)
</code></pre><hr><h1>15. Architecture finale</h1><p>L'intégration fonctionne ainsi :</p><pre><code class="language-text">                    GitHub
                       │
                       │ push / pull request
                       ▼
              GitHub Actions
                       │
              ┌────────┴────────┐
              │                 │
              ▼                 ▼
          pytest             coverage
              │                 │
              │            coverage.xml
              │                 │
              └────────┬────────┘
                       ▼
                SonarCloud Scanner
                       │
                       ▼
                  SonarCloud
                       │
              ┌────────┴─────────┐
              │                  │
              ▼                  ▼
        Analyse du code     Quality Gate
              │                  │
              └────────┬─────────┘
                       ▼
                  🟢 Passed
                  🔴 Failed
</code></pre><hr><h1>16. Dépannage</h1><h2>Erreur 403 / token</h2><p>Vérifier que le secret GitHub existe :</p><pre><code class="language-text">SONAR_TOKEN
</code></pre><p>Ne jamais mettre directement le token dans le fichier YAML.</p><hr><h2>Mauvaise organisation</h2><p>Vérifier :</p><pre><code class="language-properties">sonar.organization=dimitrigerson
</code></pre><p>La valeur est la clé de l'organisation SonarCloud, pas nécessairement son nom affiché.</p><hr><h2>Rapport de couverture introuvable</h2><p>Vérifier que les tests génèrent bien :</p><pre><code class="language-text">coverage.xml
</code></pre><p>et que l'analyse SonarCloud intervient <strong>après</strong> l'exécution de pytest.</p><hr><h2>Quality Gate correcte mais couverture globale faible</h2><p>Vérifier la couverture du :</p><pre><code class="language-text">New Code
</code></pre><p>et pas uniquement :</p><pre><code class="language-text">Overall Coverage
</code></pre><p>La Quality Gate actuelle impose une couverture de 80 % sur le nouveau code.</p><hr><h1>17. État final de l'intégration</h1><p>L'intégration SonarCloud est considérée comme fonctionnelle lorsque :</p><ul class="contains-task-list"><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Le dépôt GitHub est lié au projet SonarCloud</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Le projet SonarCloud est configuré</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> L'analyse automatique SonarCloud est désactivée au profit de GitHub Actions</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Le secret <code inline="">SONAR_TOKEN</code> est configuré dans GitHub</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> <code inline="">sonar-project.properties</code> est présent à la racine</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Les tests Python sont exécutés par GitHub Actions</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> <code inline="">coverage.xml</code> est généré</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> SonarCloud récupère <code inline="">coverage.xml</code></p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Le code Python est analysé</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> Le JavaScript/HTML est analysé</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> La Quality Gate est appliquée</p></li><li class="task-list-item"><p><input type="checkbox" checked="" disabled=""> L'analyse SonarCloud se termine avec <code inline="">EXECUTION SUCCESS</code></p></li><li class="task-list-item"><p><input type="checkbox" disabled=""> Les tests JavaScript avec couverture seront ajoutés ultérieurement</p></li></ul><p>L'intégration SonarCloud + GitHub Actions est donc <strong>opérationnelle</strong>. La prochaine amélioration prévue est l'ajout de tests JavaScript afin d'intégrer également leur couverture à l'analyse de qualité.</p></body></html>