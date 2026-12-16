# SanimarcInc/.github

Standard de travail de l'organisation. Le détail est dans [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Fichiers par défaut
Tout repo qui n'a pas ses propres fichiers en hérite automatiquement :

- `.github/pull_request_template.md` : template de PR
- `.github/ISSUE_TEMPLATE/` : formulaires d'issue (bug, fonctionnalité, tâche)
- `CONTRIBUTING.md` : le standard (issues, branches, commits, PR, agents AI)

## Workflows réutilisables (`.github/workflows/`)

| Workflow | Rôle | Appel depuis un repo |
|---|---|---|
| `pr-guard.yml` | Vérifie branche, titre, description et issue liée ; étiquette `agent-ai` | `templates/pr-guard.yml` |
| `claude.yml` | *(non activé : pas de clé API)* Revue de code automatique des PR par Claude, et réponse aux mentions `@claude` | `templates/claude.yml` (secret `ANTHROPIC_API_KEY`) |
| `ci-dotnet.yml` | restore, build, test .NET | `uses: SanimarcInc/.github/.github/workflows/ci-dotnet.yml@main` |
| `ci-node.yml` | install, lint, test, build Node | `uses: SanimarcInc/.github/.github/workflows/ci-node.yml@main` |
| `ci-validation.yml` | Syntaxe TypeScript/JavaScript, Python, JSON et YAML ; liens Markdown brisés en avertissement (repos de scripts et de documentation) | `uses: SanimarcInc/.github/.github/workflows/ci-validation.yml@main` |
| `ci-php.yml` | syntaxe PHP, composer, tests Laravel en option | `uses: SanimarcInc/.github/.github/workflows/ci-php.yml@main` |
| `deploy-plesk.yml` | Déploiement sur un serveur Plesk par son runner auto-hébergé : construction chez GitHub, sauvegarde, `rsync` qui protège les données, commande après déploiement, vérification d'URL et retour arrière automatique. Option `artifact` : déployer un site déjà construit par le workflow appelant (ex. un site statique construit avec un jeton), sans checkout ni construction. push sur `dev` → serveur de dev, push sur `release` → prod ; `main` ne déploie rien. Aucun secret | `uses: SanimarcInc/.github/.github/workflows/deploy-plesk.yml@main` (exemple : `Webhooks-Sanimarc/.github/workflows/deploy.yml`) |
| `deploy-paquet.yml` | Pour les apps qui ont leur propre script de déploiement (Suite, SaniPlan, Apps) : paquet git de la branche poussée, remis au lanceur `/usr/local/sbin/sanimarc-deployer` du serveur (règle sudo limitée à lui), qui lance le script de l'app. Le serveur ne contacte jamais GitHub. Aucun secret | `uses: SanimarcInc/.github/.github/workflows/deploy-paquet.yml@main` |

### Runners auto-hébergés
Un runner par serveur Plesk, groupe `deploiement-serveurs` (repos privés choisis seulement) : `ppanel1-gsm` et `ppanel1-whc` (prod), `ppanel2-gsm` et `ppanel2-whc` (dev). Ils tournent sous le compte de l'abonnement Plesk, jamais root. **Ce repo est public : aucun de ses propres workflows ne doit viser ces runners.**

## Modèles (`templates/`)
À copier dans un repo existant. Pour un **nouveau** repo, partez plutôt du repo modèle [`SanimarcInc/template-projet`](https://github.com/SanimarcInc/template-projet) (*Use this template*), qui contient déjà tout.

- `AGENTS.md` : instructions pour les agents AI (Claude, Codex, Copilot, Cursor…)
- `CLAUDE.md` : importe `AGENTS.md` pour Claude Code

## Étiquettes communes
`bug`, `enhancement`, `documentation`, `securite`, `dette-technique`, `dependencies`, `p1-urgent`, `p2-important`, `p3-normal`, `agent-ai`, `bloque`

> Ce repo est public parce que GitHub l'exige pour les fichiers par défaut. **N'y mettez jamais de code, de secret ni d'information interne.**
