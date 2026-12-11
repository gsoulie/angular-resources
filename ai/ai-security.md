[< Back to menu](https://github.com/gsoulie/angular-resources/blob/master/ai-prompt.md)    


# Sécurisation de l'environnement Claude

## Sécuriser les mises à jour de versions NPM

[BenBK](https://www.youtube.com/watch?v=lVEG0j4qg9Y)


Initialisation claude : `créé moi un hook qui empêche l'utilisation de npm, utilise uniquement pnpm
Au niveau du fichier pnpm-workspace.yaml, ajoute les informations suivantes`

````
minimumReleaseAge: 10080
minimumReleaseAgeStrict: true
minimumReleaseAgeIgnoreMissingTime: false

trustPolicy: no-downgrade
blockExoticSubdeps: true
trustLockfile: false

strictDepBuilds: true
dangerouslyAllowBuilds: false

audit:
  level: high
```` 

## Sécurisation des variables d'environnement

Eviter à Claude de lire les fichier contenants les variables d'environnement

.claude/settings.json

````json
{
	"permissions": {
		"deny": [
			"Read(.env*)",
			"Edit(.env*)",
			"Bash(cat *.env*)",
			"Bash(head *.env*)",
			"Bash(tail *.env*)",
			"Bash(less *.env*)",
			"Bash(more *.env*)",
		]
	}
}
````
