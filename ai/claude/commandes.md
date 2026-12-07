[< Back to menu](https://github.com/gsoulie/angular-resources/blob/master/ai-prompt.md)     

# Commandes utiles

## 1. Initialisation et pilotage de session

Commandes utilisées pour démarrer et organiser son environnement de travail.

| Commande | Description |
|---|---|
| `/claude` | Démarrer une session |
| `/init` | Initialiser le projet et générer le fichier `CLAUDE.md` (première utilisation) |
| `/clear` | Réinitialiser le contexte lors d'un changement de tâche ou d'une dérive |
| `/color` | Attribuer une couleur à sa session pour distinguer plusieurs sessions |
| `/statusline` | Personnaliser la barre de statut |
| `/doctor prompt-audit` | Diagnostiquer l'environnement, l'installation et la configuration |

## 2. Configuration et maîtrise de l'IA

Commandes permettant d'adapter le comportement et les ressources de Claude.

| Commande | Description |
|---|---|
| `/model` | Changer de modèle |
| `/effort` | Régler le niveau de raisonnement |
| `/permission` | Gérer les permissions de Claude |
| `/fewer-permission-prompts` | Analyser les sessions récentes pour proposer des commandes autorisées |
| `/usage` | Consulter la consommation des sessions |

## 3. Planification et orchestration

Commandes permettant de structurer le travail et de répartir les tâches.

| Commande | Description |
|---|---|
| `/plan` | Passer en mode plan pour concevoir une fonctionnalité |
| `/agents` | Créer et gérer des agents |
| `/loop` | Exécuter un traitement en boucle |

## 4. Développement et manipulation du code

Commandes intervenant directement dans la production et la modification du code.

| Commande | Description |
|---|---|
| `!<bash command>` | Exécuter une commande Bash directement depuis le prompt |
| `/simplify` | Simplifier et améliorer le code existant |

## 5. Qualité, validation et sécurité

Commandes essentielles pour vérifier le travail produit par l'IA.

| Commande | Description |
|---|---|
| `/verify` | Vérifier que les modifications fonctionnent réellement |
| `/code-review` | Lancer une revue de code |
| `/code-review high develop` | Rechercher les bugs dans le diff de la branche par rapport à `develop` |
| `/security-review` | Identifier les problèmes de sécurité potentiels |

## 6. Gestion du contexte et récupération

Commandes permettant de maîtriser la mémoire de travail et de sécuriser les modifications.

| Commande | Description |
|---|---|
| `/context` | Visualiser l'état de la fenêtre de contexte |
| `/compact` | Résumer le contexte lorsque sa limite approche |
| `/rewind` | Revenir à un précédent snapshot et annuler des modifications |
| `/diff` | Visualiser les modifications en cours dans le terminal |

## 7. Finalisation et amélioration continue

Commandes permettant de finaliser le travail et d'améliorer son environnement IA.

| Commande | Description |
|---|---|
| `/ship` | Créer le commit, ouvrir la PR, la relire et effectuer les corrections |
| `/skill-doctor` | Identifier les skills qui ne sont jamais utilisés |



- `CTRL+L` vider le prompt
- `@` : permet de sélectionner un fichier

## Précisions

**`/effort`**  
* `low` : Idéal pour les petites modifications et les questions rapides ; consomme moins de jetons et s'exécute plus rapidement.
* `medium` : Paramètre par défaut pour le codage standard au jour le jour.
* `high` : Recommandé pour les refactorisations complexes ou le travail d'architecture.
* `max` / ultracode` : Pousse le raisonnement au maximum pour les tâches extrêmement complexes, au prix d'un temps de réponse plus long et d'une plus forte consommation.

**`/verify`**
* S'appuie sur les mécanismes de validation disponibles dans le projet (ex: lint, test, build...)
* **Ne remplace PAS les tests !**

**`/security-review`**
* Recherche les catégories : Injection SQL, XSS, Authentification, Autorisation, Gestion des données, Dépendances
* Ne modifie pas automatiquement le code mais liste les problèmes identifiés.
* La commande peut être personnalisées selon les besoins spécifiques du projet
* Ce n'est **PAS un pentest**

## Claude code setup

Claude embarque nativement un plugin permettant d'analyser la configuration d'un projet et de faire des propositions d'amélioration de cette configuration.

Pour cela il suffit de déclencher ce plugin via un prompt de type 

````
recommande des automatisations pour ce projet
````

## `worktree` : Travailler sur plusieurs branches Git en même temps

Un worktree est une copie d'un projet, similaire à un clone du projet à la différence qu'il parrtage le même repository Git. Chaque worktree possède ses preopres fichiers, staging et `HEAD`. Ils partagent également le même historique git et branches.

La commande `claude -w <feature-name>` vous permet de créer un worktree isolé. Cela permet donc de créer plusieurs worktree git en parallèle et donc de travailler sur plusieurs branches git en même temps
