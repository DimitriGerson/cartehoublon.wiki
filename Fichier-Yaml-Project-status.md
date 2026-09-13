<html><head></head><body><h1>GitHub Action — Mise à jour automatique du statut d’une Issue</h1><h2>1. Objectif</h2><p>L'objectif de cette GitHub Action est d'automatiser la gestion du <strong>GitHub Project</strong> du projet CarteHoublon.</p><p>Lorsqu'un <code inline="">push</code> est effectué avec un commit contenant le numéro d'une Issue, par exemple :</p><pre><code class="language-text">Ajout d'un premier github action pour lancer les tests automatiquement. #15
</code></pre><p>la GitHub Action :</p><ol><li><p>récupère le numéro de l'Issue (<code inline="">#15</code>) ;</p></li><li><p>recherche cette Issue dans le GitHub Project ;</p></li><li><p>récupère son statut actuel ;</p></li><li><p>si le statut est <code inline="">Ready</code>, le remplace automatiquement par <code inline="">In progress</code>.</p></li></ol><p>Le fonctionnement est donc :</p><pre><code class="language-text">git push
    │
    ▼
Message du commit
    │
    │ contient #15
    ▼
Recherche de l'Issue #15
    │
    ▼
Recherche de l'Issue dans le Project
    │
    ▼
Lecture du champ Status
    │
    ▼
Status = Ready ?
    │
   Oui
    │
    ▼
Status = In progress
</code></pre><hr><h1>2. Pourquoi utiliser une GitHub Action ?</h1><p>Sans automatisation, il faut modifier manuellement le statut de l'Issue dans le Project après avoir commencé à travailler dessus.</p><p>Avec cette Action, le changement est automatique.</p><p>Par exemple :</p><pre><code class="language-text">Issue #15
Status : Ready
</code></pre><p>Après un commit faisant référence à cette Issue :</p><pre><code class="language-text">Issue #15
Status : In progress
</code></pre><p>Cela permet de garder le Project synchronisé avec l'activité du dépôt.</p><hr><h1>3. Emplacement du fichier</h1><p>Le fichier doit être placé dans :</p><pre><code class="language-text">.github/
└── workflows/
    └── project-status.yml
</code></pre><p>Si le dossier <code inline="">.github/workflows</code> n'existe pas encore, il faut le créer.</p><p>Le fichier peut porter un autre nom, par exemple :</p><pre><code class="language-text">.github/workflows/project-status.yml
</code></pre><p>Le nom du fichier n'a pas d'importance particulière. C'est son emplacement dans <code inline="">.github/workflows/</code> qui permet à GitHub de reconnaître le workflow.</p><hr><h1>4. Déclenchement du workflow</h1><p>La première partie du fichier est :</p><pre><code class="language-yaml">name: Project status

on:
  push:
</code></pre><h2><code inline="">name</code></h2><pre><code class="language-yaml">name: Project status
</code></pre><p>Définit le nom affiché dans l'onglet <strong>Actions</strong> de GitHub.</p><h2><code inline="">on</code></h2><pre><code class="language-yaml">on:
  push:
</code></pre><p>Indique quand le workflow doit être exécuté.</p><p>Ici, le workflow est lancé à chaque <code inline="">push</code>.</p><p>Cela correspond au besoin suivant :</p><pre><code class="language-text">Développeur
    │
    ▼
git commit
    │
    ▼
git push
    │
    ▼
GitHub Action
</code></pre><hr><h1>5. Permissions</h1><p>Le workflow contient :</p><pre><code class="language-yaml">permissions:
  contents: read
</code></pre><p>Cette permission autorise le workflow à lire le contenu du dépôt.</p><p>Cependant, cette permission ne permet pas de modifier directement un GitHub Project appartenant à un utilisateur.</p><p>C'est important car le Project utilisé ici est un <strong>ProjectV2 appartenant à l'utilisateur GitHub</strong>.</p><p>Le token automatique de GitHub (<code inline="">GITHUB_TOKEN</code>) n'est donc pas suffisant pour cette opération.</p><hr><h1>6. Création du token GitHub</h1><p>Pour accéder au Project, un token personnel a été créé.</p><p>Dans les secrets du dépôt, il est enregistré sous le nom :</p><pre><code class="language-text">PROJECT_TOKEN
</code></pre><p>Le workflow peut alors utiliser ce secret :</p><pre><code class="language-yaml">env:
  GH_TOKEN: ${{ secrets.PROJECT_TOKEN }}
</code></pre><p>Le token est utilisé par GitHub CLI (<code inline="">gh</code>) pour authentifier les requêtes GraphQL.</p><p>Le token ne doit <strong>jamais</strong> être écrit directement dans le fichier YAML.</p><h3>Correct</h3><pre><code class="language-yaml">GH_TOKEN: ${{ secrets.PROJECT_TOKEN }}
</code></pre><h3>Incorrect</h3><pre><code class="language-yaml">GH_TOKEN: ghp_xxxxxxxxxxxxxxxxx
</code></pre><p>Le secret doit rester dans :</p><pre><code class="language-text">GitHub
→ Settings
→ Secrets and variables
→ Actions
</code></pre><hr><h1>7. Pourquoi utiliser GraphQL ?</h1><p>Un GitHub Project moderne est un <strong>ProjectV2</strong>.</p><p>Pour manipuler les éléments et les champs du Project, l'API GraphQL de GitHub est particulièrement adaptée.</p><p>Les requêtes sont exécutées avec :</p><pre><code class="language-bash">gh api graphql
</code></pre><p>Par exemple :</p><pre><code class="language-bash">gh api graphql \
  -f query='
    query {
      user(login: "DimitriGerson") {
        projectV2(number: 11) {
          id
          number
          title
        }
      }
    }
  '
</code></pre><p>Cette requête permet de récupérer le Project utilisateur numéro <code inline="">11</code>.</p><hr><h1>8. Identifier le Project</h1><p>Le Project utilisé par cette Action est :</p><pre><code class="language-text">Utilisateur : DimitriGerson
Project : #11
</code></pre><p>Son identifiant interne est :</p><pre><code class="language-text">PVT_kwHOAxGRpc4BiwlU
</code></pre><p>Le numéro <code inline="">11</code> et l'identifiant interne sont deux choses différentes.</p><h3>Numéro</h3><pre><code class="language-text">11
</code></pre><p>Il est utilisé pour retrouver le Project :</p><pre><code class="language-graphql">projectV2(number: 11)
</code></pre><h3>ID</h3><pre><code class="language-text">PVT_kwHOAxGRpc4BiwlU
</code></pre><p>Il est utilisé ensuite par la mutation permettant de modifier le statut.</p><hr><h1>9. Récupérer le numéro de l'Issue</h1><p>Le workflow récupère le message du commit :</p><pre><code class="language-yaml">env:
  COMMIT_MESSAGE: ${{ github.event.head_commit.message }}
</code></pre><p>Puis il recherche une référence de type :</p><pre><code class="language-text">#15
#42
#123
</code></pre><p>avec :</p><pre><code class="language-bash">ISSUE_NUMBER=$(echo "$COMMIT_MESSAGE" | grep -oE '#[0-9]+' | head -1 | tr -d '#')
</code></pre><h2>Décomposition</h2><h3>Récupérer le message</h3><pre><code class="language-bash">echo "$COMMIT_MESSAGE"
</code></pre><h3>Rechercher un numéro d'Issue</h3><pre><code class="language-bash">grep -oE '#[0-9]+'
</code></pre><p>Cette expression recherche :</p><pre><code class="language-text">#
</code></pre><p>suivi d'un ou plusieurs chiffres.</p><p>Par exemple :</p><pre><code class="language-text">#15
</code></pre><h3>Garder uniquement la première correspondance</h3><pre><code class="language-bash">head -1
</code></pre><h3>Supprimer le <code inline="">#</code></h3><pre><code class="language-bash">tr -d '#'
</code></pre><p>On obtient finalement :</p><pre><code class="language-text">15
</code></pre><hr><h1>10. Exemple</h1><p>Avec le commit :</p><pre><code class="language-text">Voici le changement 10 d'issus #15
</code></pre><p>le workflow affiche :</p><pre><code class="language-text">Message du commit :
Voici le changement 10 d'issus #15

Issue trouvée : 15
</code></pre><p>La variable :</p><pre><code class="language-bash">ISSUE_NUMBER
</code></pre><p>contient donc :</p><pre><code class="language-text">15
</code></pre><hr><h1>11. Vérification de l'absence d'Issue</h1><p>Le workflow vérifie ensuite :</p><pre><code class="language-bash">if [ -z "$ISSUE_NUMBER" ]; then
  echo "Aucune Issue trouvée dans le commit."
  exit 0
fi
</code></pre><p>Cela évite de faire des requêtes inutiles lorsqu'un commit ne contient aucune référence à une Issue.</p><p>Par exemple :</p><pre><code class="language-text">Correction du README
</code></pre><p>ne contient pas de <code inline="">#15</code>.</p><p>Le workflow s'arrête donc proprement.</p><hr><h1>12. Rechercher l'Issue dans le Project</h1><p>Le numéro de l'Issue ne suffit pas.</p><p>Il faut vérifier que l'Issue fait bien partie du Project.</p><p>Le workflow récupère les éléments du Project :</p><pre><code class="language-graphql">projectV2(number: 11) {
  items(first: 100) {
    nodes {
      id
      content {
        ... on Issue {
          number
          title
        }
      }
    }
  }
}
</code></pre><p>Chaque élément du Project possède un identifiant interne.</p><p>Pour l'Issue #15, nous avons obtenu :</p><pre><code class="language-text">PVTI_lAHOAxGRpc4BiwlUzg52l-A
</code></pre><p>Cet identifiant est appelé <strong>Project Item ID</strong>.</p><p>Il est différent de l'ID de l'Issue GitHub.</p><hr><h1>13. Pourquoi avons-nous besoin du Project Item ID ?</h1><p>Une Issue possède son propre identifiant.</p><p>Mais dans un Project, l'Issue devient un <strong>item du Project</strong>.</p><p>C'est cet item qui possède le statut :</p><pre><code class="language-text">Ready
</code></pre><p>ou :</p><pre><code class="language-text">In progress
</code></pre><p>La modification doit donc être faite sur :</p><pre><code class="language-text">Project
    │
    └── Item correspondant à l'Issue #15
             │
             └── Status
</code></pre><p>C'est pourquoi le workflow récupère :</p><pre><code class="language-text">ITEM_ID
</code></pre><hr><h1>14. Récupérer le statut actuel</h1><p>Les champs du Project sont ensuite parcourus :</p><pre><code class="language-graphql">fieldValues(first: 20) {
  nodes {
    ... on ProjectV2ItemFieldSingleSelectValue {
      name
      field {
        ... on ProjectV2SingleSelectField {
          name
        }
      }
    }
  }
}
</code></pre><p>Le workflow cherche le champ :</p><pre><code class="language-text">Status
</code></pre><p>et récupère sa valeur.</p><p>Pour notre Issue :</p><pre><code class="language-text">Status = Ready
</code></pre><hr><h1>15. Les statuts du Project</h1><p>Le champ <code inline="">Status</code> possède plusieurs options :</p><pre><code class="language-text">Backlog
Ready
In progress
In review
Done
</code></pre><p>Les identifiants des options sont :</p>
Statut | ID
-- | --
Backlog | f75ad846
Ready | 61e4505c
In progress | 47fc9ee4
In review | df73e18b
Done | 98236657

<hr><h1>22. Évolution possible</h1><p>Ce workflow constitue une première automatisation du cycle de développement.</p><p>Il pourrait ensuite être étendu pour automatiser plusieurs transitions :</p><pre><code class="language-text">Ready
   │
   │ git push
   ▼
In progress
   │
   │ Pull Request
   ▼
In review
   │
   │ Pull Request merged
   ▼
Done
</code></pre><p>On pourrait également utiliser plusieurs workflows selon les événements GitHub :</p><pre><code class="language-text">Push
  └── Ready → In progress

Pull Request ouverte
  └── In progress → In review

Pull Request fusionnée
  └── In review → Done
</code></pre><p>Cela permettrait de transformer progressivement le GitHub Project en un véritable suivi automatique du cycle de développement.</p></body></html>