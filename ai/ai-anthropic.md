[< Back to menu](https://github.com/gsoulie/angular-resources/blob/master/ai-prompt.md)     

* [Installation](#installation)
* [Commandes](#commandes)
* [Status line](#status-line)
* [Tools](#tools)
* [CLAUDE.md](#CLAUDEmd)
* [Settings](#settings)     
* [Economiser les tokens](#economiser-les-tokens)
* [Modes de raisonnement](#modes-de-raisonnement)
* [Hooks](#hooks)
* [Skills](#skills)
* [Agent team](#agent-team)     
* [Sub-agents](#sub-agents)
* [Debugging](#debugging)
* [Bonnes pratiques générales](#bonnes-pratiques-générales)    

# Claude Code

Claude code est un outil de programmation agentique. Il peut être utilisé directement via son CLI ou être intégré dans un IDE.

[Les fondamentaux #1](https://www.youtube.com/watch?v=oHQkpV2Sgnk)     
[Série de vidéos formation #2](https://www.youtube.com/watch?v=Bge_XJu7fzg)     

# Installation

1. Window powershell `irm https://claude.ai/install.ps1 | iex`     
2. démarrer une session (se positionner dans le répertoire cible voulu) et exécuter la	commande `claude`    
3. installer l'extension VSCode Claude Code     

# Commandes

|commande|description|
|-|-|
|`/claude`|démarrer une session|
|`/init`|à exécuter uniquement la première fois, va générer le fichier CLAUDE.md|
|`/clear`|nettoyage du contexte. Tout est perdu sauf l'info du CLAUDE.md, skills et fichiers edités. **A utiliser lorsqu'on change de tâche ou si claude commence à dériver**|
|`/compact`|résumer le contexte actuel (à jouer lorsque le contexte approche de sa limite)|
|`/rewind`|annuler le code et les modifications jusqu'à un précédent snapshot|
|`/agents`|créer un nouvel agent|
|`/context`|visualiser l'état de la fenêtre de contexte actuelle|
|`/model`|changer de modèle|
|`/usage`|consulter sa consommation|
|`/statusline`||
|`/loop`|exécuter un traitement en boucle|
|`!<bash command>`|exécute la commande dans le prompt|
|`/permission`||

- CTRL+L vider le prompt
- @ : permet de sélectionner un fichier

## Commande custom 

Les commandes customs ont été fusionnées avec les skills. Créer une commande revient à créer un skill

*Exemple : refactor.md*
````
Refactor the selected code to improve readability and maintainability.
Focus on clean code principles and best practices.
````

*Exemple : security-check.md*

````
---
allowed-tools: Read, Grep, Glob
description: Run security vulnerability scan
model: claude-opus-4-7
---

Analyze the codebase for security vulnerabilities including:
- SQL injection risks
- XSS vulnerabilities
- Exposed credentials
- Insecure configurations
````

- Les commandes peuvent inclure des fichiers particuliers  : utiliser le préfixe `@<nom-fichier>` dans le .md
- Les commandes peuvent prendre des arguments : utiliser `$1 $2 ... $X` dans le .md


# Status line

Il est possible ed créer une status line directement via claude avec la commande `/statusline <description de ce qu'on souhaite afficher>`. Ou bien suivre les étapes de customisation de la documentation

````
1. `/statusline j'utilise window. Ceci doit être set-up de manière globale. Utilise un fichierps1 séparé pour le script`
2. Ajoute ces informations à la statusline dans l'ordre :$
- Model name in cyan color
- Progress bar : Green (< 50%), Yellow (50-75%), Red (>75%)
- Percentage context used : same color as progress bar
- Tokens : Magenta
- Git branch : Gray
````

**Informations utiles à afficher**
* % de consommation du contexte + progressbar      
* nombre de token consommé / nb token total     
* branche git active     

# Tools

| Name           | Purpose                                      |
|----------------|----------------------------------------------|
| Agent          | Launch a subagent to handle a task           |
| Bash           | Run a shell command                          |
| Edit           | Edit a file                                  |
| Glob           | Find files based upon a pattern              |
| Grep           | Search the contents of a file                |
| LS             | List files and directories                   |
| MultiEdit      | Make several edits at the same time          |
| NotebookEdit   | Write to a cell in a Jupyter notebook        |
| NotebookRead   | Read a cell                                  |
| Read          | Read a file                                  |
| TodoRead      | Read one of the created to-do's              |
| TodoWrite     | Update the list of to-do's                   |
| WebFetch      | Fetch from a URL                             |
| WebSearch     | Search the web                               |
| Write         | Write to a file                              |

# CLAUDE.md

Le fichier ````CLAUDE.md```` est la *"mémoire"* du projet :
- architecture
- structure repo     
- conventions     
- préférences    
- commandes     
- points d'attentions     
- workflows     
- à ne pas faire...). 

Il est **inclut par la suite dans TOUTES les requêtes faites à claude**. Ce fichier inclut le **contexte projet**, soit un résumé du projet, liste les commandes importantes, l'architecture du projet et les règles de codage etc...

On peut modifier ce fichier à souhait, et il doit dans l'idéal contenir toutes les contraintes qui doivent systématiquement être appliquées (ex: normes de dev, préférences, choses à ne jamais faire etc...) . Les contraintes plus spécifiques ou éphémères qui ne s'appliquent pas systématiquement doivent être définies plutôt dans les fichiers skills.

Ce fichier est commité, donc partagé à tous les membres du projet. 

On peut créer ce fichier à la main, ou bien utiliser la commande :
````/init```` => initialise le fichier CLAUDE.md

Il est aussi possible de créer un fichier ````CLAUDE.local.md```` qui ne sera pas commit et permet d'ajouter des instructions et personnalidations privées

Enfin un fichier ````~/.claude/CLAUDE.md```` peut être créé pour être utilisé dans **tous** les projets présents sur la machine. Il contient des instructions que l'on souhaite appliquer à l'ensemble des projets

**En résumé**
|Fichier|Description|
|-|-|
|````project/.claude/CLAUDE.md````|Fichier de contexte d'un projet, partagé à l'équipe. Contient les instructions / bonnes pratiques à appliquer au projet|
|````CLAUDE.local.md````|Fichier de contexte local non partagé|
|````~/.claude/CLAUDE.md````|Fichier de contexte global à la machine. Contient les instructions à appliquer à l'ensemble des projets sur la machine|

## Bonnes pratiques
- bien spécifier à Claude de créer du code modulaire et évolutif
- respecter la séparation des responsabilité dans le code généré     
- spécifier de privilégier du code simple et clair      
- lui demander d'ajouter une entrée dans un fichier CHANGELOG.md à chaque ajout de nouvelle fonctionnalité     
- créer des sessions thématiques
- demander à claude de mettre à jour le fichier CLAUDE.md régulièrement
- spécifier d'utiliser la méthodologie TDD
   ````
   ## Méthodologie
	- TDD (Test Driven Development) : écrire les tests AVANT l'implémentation
	- Cycle : Red (test échoue) → Green (implémentation minimale) → Refactor
	````

# Settings

Le fichier `.claude/settings.json` permet entre autre de configurer les permissions de claude

# Economiser les tokens

*token d'entrée* : lorsque le contexte arrive aux alentour de 40%, utiliser la commande `/compact` (claude code) ou `/clear` pour 
vider le contexte si on en a plus besoin. 
Si on souhaite conserver tout l'historique, ne pas hésiter à tout copier dans un fichier et à le donner au modèle.

*token de sortie* : les IA parlent trop (très verbeux). Ne pas hésiter à orienter le format de sortie,
ou demander à l'IA de répondre de manière consise 

- Utiliser **le bon modèle pour la bonne utilisation**. On a pas besoin d'un opus 4.7 pour faire un résumé de texte, **préférer Sonet pour les tâches courantes**.    
- Ne pas activer les mcp par défaut. Les activer au besoin, unitairement    
- Ne pas surcharger le fichier CLAUDE.md    
- Faire attention aux fichiers envoyés au LLM : le texte basique est le plus optimisé. PDF/DOC = 10x plus de token utilisés, Image / screen = 20x plus de token utiliés que du texte de base (ou du md)    
- Utiliser les sous-agents uniquement pour des tâches isolées. Sinon plusieurs agents pourraient relire le contexte principal pour effectuer leur tâche. Ainsi un contexte principal pourrait être consommé x fois.    



# Modes de raisonnement

## plan mode

dans le cas d'exécution de tâche complexe, il est recommandé de basculer en *plan mode*. Cette fonctionnalité permet à Claude d'epxlorer le projet en profondeur avant d'y apporter des modifications.

Ceci aura pour effet de : 
* Consulter d'autres fichiers dans le projet 
* Créer un plan de mise en œuvre détaillé 
* Montrer précisément ce que le plan vise à faire 
* Attend votre approbation avant de poursuivre

## thinking mode

Claude propose différent niveau de raisonnement "thinking". Ces niveaux permette à claude de passer plus ou moins de temps de raisonnement en fonction de la complexité de la tâche avant de fourninr une solutions.

Bien entendu, plus le niveau de thinking est grand et plus il est consommateur de tokens

* "Think" - Basic reasoning
* "Think more" - Extended reasoning
* "Think a lot" - Comprehensive reasoning
* "Think longer" - Extended time reasoning
* "Ultrathink" - Maximum reasoning capability

Le mode **plan** est recommandé pour :

* Tâches nécessitant une compréhension approfondie de votre base de code
* Implémentation en plusieurs étapes
* Changements qui affectent plusieurs fichiers ou composants 

Le mode **thinking** est conseillé pour :

* Résolution de problèmes complexes
* Debugger des cas complexes
* Algorithmes complexes


# Hooks

Les *Hooks* permettent d'exécuter une commande **avant** (preToolUse) ou **après** (postToolUse) que Claude face quelque chose.

* Exécuter un *code formatter* après que Claude est édité un fichier
* Exécuter des tests automatiquement après qu'un fichier ait été modifié
* Bloquer l'éutilisation d'une fonction dépréciée
* Vérifier les commentaires TODO ajoutés dans le code par Claude et les ajouter dans un fichier de log
* Empêcher Claude de lire ou éditer un fichier particulier

On peut créer un hook manuellement ou utiliser la commande ````/hooks````

Les hooks sont définis dans :

|||
|-|-|
|**Global**|````~/.claude/settings.json````|
|**Project**|````.claude/settings.json````|
|**Project (not committed)**|````.claude/settings.local.json````|

Un hook prend la forme suivante :

````json
{
	"hooks": {
		"PreToolUse": [
			"matcher": "Read",	// tool name
			"hooks": [
				{"type": "command", "command": "node /home/hooks/read_hook.ts"}
			]
		],
		"PostToolUse": [...]
	}
}
````

*Explication* : Dans cet exemple, le hook va exécuter la commande définie **Avant** que Claude n'utilise le tool **Read**

Liste des hooks existants :

|Hook|Description|
|-|-|
|PreToolUse||
|PostToolUse||
|Notification|Exécuté lorsque Claude envoi une notification|
|Stop|Exécuté lorsque Claude a terminé de répondre|
|SubagentStop|Exécuté lorsqu'un subagent a terminé son travail|
|PreCompact|Exécuté avant qu'une opération de compactage intervienne|
|UserPromptSubmit|Exécuté lorsque l'utilisateur soumet son prompt|
|SessionStart||
|SessionEnd||

## [Collection de hooks utiles](https://github.com/gsoulie/angular-resources/tree/master/ai/claude/hooks)    

# Skills

[**Bibliothèque de skills**](https://skillsmp.com/)    

[**Voire aussi la documentation complète ici**](https://code.claude.com/docs/en/skills) 

Contrairement au fichier *CLAUDE.md*, les skills ne sont chargés qu'à la demande. Au démarrage, Claude ne va charger que le nom et la description de chaque skill (afin de constituer sa base). Par la suite, un skill sera chargé uniquement à la demande, c'est à ce moment que le fichier complet du skill sera chargé.

Tout comme le fichier CLAUDE.md, les skills peuvent être définis au niveau de la machine ou du projet.

Pour définir les skills au niveau du projet, il suffit de créer un répertoire ````project/.claude/skills/<skill-name>/SKILL.md```` et y créer les fichiers skills que l'on souhaite (ex: custom-guidelines.md, pr-review.md, security-review.md ...)

````
mon-skill/
    |- SKILL.md
    |- reference.md (optionnel - documentation) 
    |- example.md   (optionnel - exemples)
    |- scripts/     (optionnel - scripts utilitaires)
          |- helper.py
````

**Skill Priority**    

Que ce passe t'il si un projet cloné possède un skill qui a le même nom qu'un skill personnel ?

Voici l'ordre de priorité pour la prise en compte des skills :

**1. Enterprise** — managed settings, priorité la plus haute (managed-settings.json)      
**2. Personal** — répertoire home (````~/.claude/skills````)      
**3. Project** — répertoire ````project/.claude/skills````      
**4. Plugins** — plugins installés, priorité la plus basse (````project/.claude-plugins/skills````)        


## Bonnes pratiques 
- **Toujours ajouter une description** au skill : permet à Claude de savoir s'il doit l'utiliser ou non
- Créer des **skills spécialisés** : ne pas créer un gros skill qui fait tout. 1 tâche = 1 skill

## Exemples 
*Exemple de fichier skill Angular moderne*

<details>
	<summary>Fichier skill</summary>

````
---
name: angular-modern
description: >
  Bonnes pratiques Angular modernes (v17+, compatible v21+). Utilise ce skill
  pour toute tâche Angular : création de composants, services, routing, gestion
  d'état, formulaires, optimisation de performance, tests. Déclenche ce skill
  dès qu'un fichier .ts/.html Angular est impliqué, ou quand l'utilisateur
  mentionne Angular, signals, standalone components, SSR avec Angular Universal,
  ou demande de l'aide sur une architecture Angular.
---

# Angular Modern Best Practices (v17–v21+)

## Principes fondamentaux

- **Standalone par défaut** — plus de `NgModule` sauf cas legacy. Tout composant, directive, pipe est `standalone: true`.
- **Signals-first** — `signal()`, `computed()`, `effect()` pour tout état local et dérivé. Évite `BehaviorSubject` pour le state UI.
- **OnPush partout** — `changeDetection: ChangeDetectionStrategy.OnPush` sur chaque composant, sans exception.
- **Inject function** — utilise `inject()` plutôt que l'injection par constructeur.
- **Functional guards/resolvers** — finis les classes `CanActivate`. Utilise des fonctions pures.

---

## Structure de projet recommandée

```
src/
├── app/
│   ├── core/               # Services singleton, interceptors, guards globaux
│   │   ├── auth/
│   │   └── http/
│   ├── shared/             # Composants/pipes/directives réutilisables
│   │   ├── ui/             # Composants UI génériques (boutons, modals…)
│   │   └── utils/
│   ├── features/           # Feature modules (lazy-loaded)
│   │   └── dashboard/
│   │       ├── data-access/    # Services, stores, API calls
│   │       ├── ui/             # Composants présentationnels
│   │       └── dashboard.routes.ts
│   └── app.routes.ts
```

---

## Composants

### Template

```typescript
// ✅ Moderne
@Component({
  selector: 'app-user-card',
  standalone: true,
  imports: [CommonModule, RouterLink],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <div class="card">
      <h2>{{ user().name }}</h2>
      @if (isAdmin()) {
        <span class="badge">Admin</span>
      }
      @for (role of user().roles; track role.id) {
        <span>{{ role.label }}</span>
      }
    </div>
  `,
})
export class UserCardComponent {
  user = input.required<User>();
  isAdmin = computed(() => this.user().roles.includes('admin'));
}
```

### Inputs / Outputs (v17.1+)

```typescript
// Utilise les nouvelles API signal-based
name = input<string>('');               // optionnel avec défaut
userId = input.required<number>();      // requis
theme = input<'light' | 'dark'>('light');

clicked = output<void>();
selected = output<User>();
```

---

## Signals — patterns essentiels

```typescript
@Injectable({ providedIn: 'root' })
export class CartStore {
  // State privé
  private _items = signal<CartItem[]>([]);

  // Lecture publique (readonly)
  items = this._items.asReadonly();

  // Dérivé avec computed
  total = computed(() =>
    this._items().reduce((sum, item) => sum + item.price * item.qty, 0)
  );
  count = computed(() => this._items().length);

  // Mutations
  addItem(item: CartItem): void {
    this._items.update(items => [...items, item]);
  }

  removeItem(id: string): void {
    this._items.update(items => items.filter(i => i.id !== id));
  }
}
```

### effect() — règles d'usage

```typescript
// ✅ Bon usage : synchronisation avec une API externe (localStorage, analytics)
effect(() => {
  localStorage.setItem('theme', this.theme());
});

// ⚠️ Évite effect() pour modifier d'autres signals → préfère computed()
// ❌ Mauvais
effect(() => {
  this.derivedValue.set(this.source() * 2); // bug potentiel, boucle
});
// ✅ Correct
derivedValue = computed(() => this.source() * 2);
```

---

## Services et injection

```typescript
// ✅ inject() function — plus flexible, compatible avec les fonctions utilitaires
@Injectable({ providedIn: 'root' })
export class UserService {
  private http = inject(HttpClient);
  private router = inject(Router);
  private authStore = inject(AuthStore);

  getUser(id: number): Observable<User> {
    return this.http.get<User>(`/api/users/${id}`);
  }
}

// inject() hors classe — fonctionne dans les guards, resolvers, etc.
export function authGuard(): CanActivateFn {
  return () => {
    const auth = inject(AuthStore);
    const router = inject(Router);
    return auth.isLoggedIn() ? true : router.createUrlTree(['/login']);
  };
}
```

---

## Routing

```typescript
// app.routes.ts
export const routes: Routes = [
  {
    path: 'dashboard',
    loadComponent: () =>
      import('./features/dashboard/dashboard.component').then(m => m.DashboardComponent),
    canActivate: [authGuard],
    resolve: { data: dashboardResolver },
  },
  {
    path: 'admin',
    loadChildren: () =>
      import('./features/admin/admin.routes').then(m => m.ADMIN_ROUTES),
    canMatch: [roleGuard('admin')],
  },
];

// Guard fonctionnel avec paramètre
function roleGuard(role: string): CanMatchFn {
  return () => inject(AuthStore).hasRole(role);
}

// Resolver fonctionnel
const dashboardResolver: ResolveFn<DashboardData> = (route) => {
  return inject(DashboardService).loadData(route.params['id']);
};
```

---

## HTTP et RxJS

```typescript
@Injectable({ providedIn: 'root' })
export class ApiService {
  private http = inject(HttpClient);

  // Resource API (v19+) — pour les reads simples
  // userResource = resource({ request: () => this.userId(), loader: ... });

  getUsers(): Observable<User[]> {
    return this.http.get<User[]>('/api/users').pipe(
      retry({ count: 2, delay: 1000 }),
      catchError(err => {
        console.error(err);
        return EMPTY;
      })
    );
  }
}

// Dans un composant — utilise toSignal pour éviter async pipe
@Component({ ... })
export class UsersComponent {
  private usersService = inject(UsersService);

  users = toSignal(this.usersService.getUsers(), { initialValue: [] });
}
```

---

## Performance

### Defer blocks (v17+)

```typescript
// Chargement lazy natif dans le template
@defer (on viewport) {
  <app-heavy-chart [data]="chartData()" />
} @placeholder {
  <div class="skeleton h-64"></div>
} @loading (minimum 500ms) {
  <app-spinner />
} @error {
  <p>Erreur lors du chargement.</p>
}
```

### trackBy obligatoire dans @for

```typescript
// ✅ Toujours fournir track
@for (item of items(); track item.id) {
  <app-item [item]="item" />
}
```

### Image optimization

```typescript
// Utilise NgOptimizedImage
import { NgOptimizedImage } from '@angular/common';

// Template
<img ngSrc="hero.jpg" width="800" height="400" priority />
```

---

## SSR / SSG (Angular Universal intégré v17+)

```typescript
// server.ts — généré par ng add @angular/ssr
// Utilise les Transfer State pour éviter les double-fetches

@Injectable({ providedIn: 'root' })
export class DataService {
  private http = inject(HttpClient);
  private transferState = inject(TransferState);

  getData(): Observable<Data[]> {
    const KEY = makeStateKey<Data[]>('app-data');
    const cached = this.transferState.get(KEY, null);

    if (cached) return of(cached);

    return this.http.get<Data[]>('/api/data').pipe(
      tap(data => this.transferState.set(KEY, data))
    );
  }
}
```

---

## Tests

### Unit — composant avec signals

```typescript
describe('UserCardComponent', () => {
  it('should display admin badge', async () => {
    await TestBed.configureTestingModule({
      imports: [UserCardComponent],
    }).compileComponents();

    const fixture = TestBed.createComponent(UserCardComponent);
    fixture.componentRef.setInput('user', { name: 'Alice', roles: ['admin'] });
    fixture.detectChanges();

    expect(fixture.nativeElement.querySelector('.badge')).toBeTruthy();
  });
});
```

### Service avec inject

```typescript
describe('CartStore', () => {
  let store: CartStore;

  beforeEach(() => {
    TestBed.configureTestingModule({});
    store = TestBed.inject(CartStore);
  });

  it('should compute total', () => {
    store.addItem({ id: '1', price: 10, qty: 2 });
    expect(store.total()).toBe(20);
  });
});
```

---

## Ce qu'il faut éviter

| ❌ Déprécié / anti-pattern | ✅ Alternative moderne |
|---|---|
| `NgModule` (nouveau code) | Standalone components |
| `BehaviorSubject` pour UI state | `signal()` |
| `async` pipe | `toSignal()` |
| `*ngIf`, `*ngFor` | `@if`, `@for` |
| Injection par constructeur | `inject()` |
| Classes `CanActivate` | Functional guards |
| `ViewChild` pour tout | `viewChild()` signal-based (v17.2+) |
| `ngOnDestroy` + `takeUntil` | `takeUntilDestroyed(destroyRef)` |

---

## Références rapides

- [Angular Signals guide](https://angular.dev/guide/signals)
- [NgRx Signal Store](https://ngrx.io/guide/signals/signal-store)
- [Standalone migration](https://angular.dev/reference/migrations/standalone)
- [Angular SSR](https://angular.dev/guide/ssr)
````

	
</details>

<details>
	<summary>Exemple skill code-reviewer</summary>

````
skills/code-reviewer/
    | SKILL.md
	| guidelines.md
````

*SKILL.md*
````
---
name: code-reviewer
description: Review le code pour les bonnes pratiques et les problèmes potentiels. Utilise quand l'utilisateur demande une review de code, un check de PR, ou une analyse de qualité.
allowed-tools: Read, Grep, Glob
---

# Code Reviewer

## Instructions

1. Lis les fichiers cibles avec l'outil Read
2. Cherche des patterns avec Grep
3. Trouve les fichiers liés avec Glob
4. Fournis un feedback détaillé

## Checklist de review

Pour chaque fichier, vérifie :

### 1. Organisation et structure
- [ ] Le code est-il bien organisé ?
- [ ] Les fonctions sont-elles courtes et focalisées ?
- [ ] Les noms sont-ils descriptifs ?

### 2. Gestion des erreurs
- [ ] Les erreurs sont-elles gérées correctement ?
- [ ] Y a-t-il des try/catch appropriés ?
- [ ] Les messages d'erreur sont-ils clairs ?

### 3. Performance
- [ ] Y a-t-il des boucles inefficaces ?
- [ ] Les requêtes sont-elles optimisées ?
- [ ] Y a-t-il des re-renders inutiles (React) ?

### 4. Sécurité
- [ ] Les inputs sont-ils validés ?
- [ ] Y a-t-il des données sensibles exposées ?
- [ ] Les dépendances sont-elles à jour ?

### 5. Tests
- [ ] Le code est-il testable ?
- [ ] Les edge cases sont-ils couverts ?

Pour les guidelines détaillées, voir [guidelines.md](guidelines.md).

## Format de sortie

Structure ta review ainsi :

    ## Résumé
    [Impression générale en 2-3 phrases]
    
    ## Points positifs
    - [Ce qui est bien fait]
    
    ## Problèmes critiques
    - [Bugs, failles de sécurité]
    
    ## Suggestions d'amélioration
    - [Optimisations, refactoring]
    
    ## Score : X/10
````

*guidelines.md*

````
# Guidelines détaillées

## React / TypeScript

### Hooks
- Toujours mettre les dépendances correctes dans useEffect
- Éviter les hooks conditionnels
- Extraire la logique complexe dans des custom hooks

### Types
- Éviter `any` — utiliser `unknown` si nécessaire
- Définir des interfaces pour les props
- Utiliser les generics quand approprié

### Performance
- Mémoiser avec useMemo/useCallback quand nécessaire
- Éviter les re-renders avec React.memo
- Lazy load les composants lourds

## Node.js / Express

### Sécurité
- Valider tous les inputs avec Zod ou Joi
- Utiliser helmet pour les headers HTTP
- Rate limiting sur les endpoints sensibles

### Erreurs
- Utiliser un error handler centralisé
- Logger les erreurs avec contexte
- Ne jamais exposer les stack traces en prod
````

</details>

## Bonnes pratiques
Les skills partagent la fenêtre de contexte de Claude avec votre conversation. Lorsqu'il active une compétence, le contenu du fichier SKILL.md correspondant est chargé dans le contexte. Or, il arrive que vous ayez besoin de références, d'exemples ou de scripts utilitaires dont la compétence dépend.

Tout condenser dans un seul fichier de 2 000 lignes pose deux problèmes : cela occupe beaucoup d’espace dans la fenêtre de contexte et ce n’est pas agréable à maintenir.

La divulgation progressive résout ce problème. Conservez les instructions essentielles dans le fichier ````SKILL.md```` et placez les documents de référence détaillés dans des fichiers séparés que Claude ne consultera qu'en cas de besoin (dans des sous-répertoires du répertoire skill).

La norme ouverte suggère d'organiser votre répertoire de compétences comme suit :

* scripts/ — Code exécutable     
* references/ — Documentation supplémentaire      
* resources/ — Images, modèles ou autres fichiers de données
* 
Ensuite, dans SKILL.md, insérez un lien vers les fichiers de support en fournissant des instructions claires sur le moment où les charger.

# Agent team

Un subagent simple ne parle qu'avec claude, pas aux autres agents. Dans une team de subagent, les subagents se parlent entre eux.

Pour autoriser les agent teams à travailler entre eux et désactivez l’isolation, ajouter les paramètres suivants dans le fichier *settings.json* :
````
"env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  },
  "worktree": { "bgIsolation": "none" },
````

*Exemple de prompt agent team*
````
Crée 3 membres d’équipe pour examiner ma codebase : sécurité, performances et documentation. Fais-les partager leurs constats, contester les priorités des autres, puis produire un plan d’action commun.
````

# Sub-agents

La commande `/agents` permet de créer des agents spécialisés en fonction de ses besoins.

*exemple création d'un agent code reviewer en ligne de commande*

````
claude --agents @'
{
  "code-reviewer": {
    "description": "Expert code reviewer. Use proactively after code changes.",
    "prompt": "You are a senior code reviewer. Focus on code quality, security, and best practices.",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  },
  "debugger": {
    "description": "Debugging specialist for errors and test failures.",
    "prompt": "You are an expert debugger. Analyze errors, identify root causes, and provide fixes."
  }
}
'@
````

Les agents sont ensuite créés dans le répertoire `.claude/agents` du projet ou de la machine

Pour utiliser l'agent, dans le prompt, spécifier à claude le nom de l'agent à utiliser

# Debugging

Comment bien utiliser Claude pour solutionner un bug :

*template à fournir*
- Comportement attendu
- Comportement actuel
- Etapes de reproduction
- Contexte technique (+ stacktrace)
- Ce qui a déjà été testé

# Bonnes pratiques générales

- Demander à Claude de mettre à jour un fichier CHANGELOG.md en fin de session de travail afin d'avoir un suivi des modifications    
- Exécuter `/clear` à chaque changement de tâche ou lorsque claude commence à dériver    
- Exécuter `/compact` lorsque le contexte arrive à 60% d'utilisation    
- Utiliser le plan mode (shift + Tab)
- Si un même tâche est réalisée plus de 2 fois par jour, alors la transformer en skill    
