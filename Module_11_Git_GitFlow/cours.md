# Module 11 — Git, Gitflow, GitLab, GitHub

## Objectifs pédagogiques

À l'issue de ce module, l'apprenant sera capable de :

- Maîtriser les fondamentaux et les fonctionnalités avancées de Git
- Comprendre l'architecture interne de Git et le cycle de vie des fichiers
- Mettre en œuvre le modèle de branches Gitflow sur un projet professionnel
- Utiliser GitLab et ses outils de CI/CD (`.gitlab-ci.yml`)
- Utiliser GitHub et ses GitHub Actions pour automatiser les pipelines
- Appliquer les bonnes pratiques de collaboration en équipe
- Rédiger des messages de commit selon la convention Conventional Commits
- Gérer les situations complexes : conflits, historique, récupération de commits perdus

---

## 1. Architecture de Git

Git est un système de contrôle de version distribué (DVCS). Contrairement aux systèmes centralisés, chaque développeur possède une copie complète du dépôt.

### Les quatre zones de Git

```
┌─────────────────┐    git add     ┌──────────────┐   git commit   ┌───────────────────┐   git push   ┌──────────────────┐
│ Working         │ ─────────────► │ Staging Area │ ─────────────► │ Local Repository  │ ───────────► │ Remote Repository│
│ Directory       │                │ (Index)      │                │ (.git/objects)    │              │ (GitHub/GitLab)  │
└─────────────────┘                └──────────────┘                └───────────────────┘              └──────────────────┘
        ▲                                                                    │
        │                                                                    │
        └────────────────────────── git checkout / git restore ─────────────┘
```

| Zone | Description |
|------|-------------|
| **Working Directory** | Les fichiers tels qu'ils sont sur votre disque dur |
| **Staging Area (Index)** | Zone intermédiaire contenant les modifications prêtes à être commitées |
| **Local Repository** | L'historique complet des commits stocké dans `.git/` |
| **Remote Repository** | Le dépôt distant hébergé sur GitHub, GitLab, Bitbucket, etc. |

### États d'un fichier

```
Untracked ──── git add ────► Staged ──── git commit ────► Committed
                                │                              │
                            git restore                   git restore
                            --staged                      HEAD~1
```

---

## 2. Commandes Git fondamentales

### Initialisation et clonage

```bash
# Initialiser un nouveau dépôt Git local
git init

# Initialiser avec un nom de branche par défaut
git init --initial-branch=main

# Cloner un dépôt distant
git clone https://github.com/user/repo.git

# Cloner dans un dossier spécifique
git clone https://github.com/user/repo.git mon-projet

# Cloner une branche spécifique
git clone --branch develop https://github.com/user/repo.git
```

### Staging et commit

```bash
# Vérifier l'état du dépôt
git status
git status -s  # Format court

# Ajouter un fichier au staging
git add fichier.java

# Ajouter tous les fichiers modifiés
git add .
git add -A

# Ajouter de manière interactive (choisir les hunks)
git add -p fichier.java

# Committer avec un message
git commit -m "feat: ajouter le service de gestion des utilisateurs"

# Committer en ajoutant directement les fichiers suivis
git commit -am "fix: corriger la validation du formulaire"

# Modifier le dernier commit (message ou contenu)
git commit --amend -m "feat: ajouter le service utilisateur avec validation"
```

### Synchronisation avec le remote

```bash
# Récupérer les modifications sans fusionner
git fetch origin

# Récupérer et fusionner
git pull origin main

# Récupérer avec rebase (propre)
git pull --rebase origin develop

# Envoyer sur le remote
git push origin feature/ma-feature

# Envoyer et créer le tracking
git push -u origin feature/ma-feature

# Forcer le push (DANGEREUX - à éviter sur branches partagées)
git push --force-with-lease origin feature/ma-feature
```

### Visualisation de l'historique

```bash
# Historique simple
git log

# Format compact sur une ligne
git log --oneline

# Visualisation graphique des branches
git log --oneline --graph --all

# Format personnalisé
git log --pretty=format:"%h %an %ar %s" --all

# Filtrer par auteur
git log --author="Nom Auteur"

# Filtrer par date
git log --since="2024-01-01" --until="2024-12-31"

# Filtrer par message
git log --grep="feat:"

# Voir les modifications d'un commit
git show SHA

# Comparer deux branches
git log main..develop --oneline
```

### Diff

```bash
# Voir les modifications non stagées
git diff

# Voir les modifications stagées
git diff --staged
git diff --cached

# Comparer deux branches
git diff main develop

# Comparer deux commits
git diff SHA1 SHA2

# Voir seulement les noms des fichiers modifiés
git diff --name-only main develop
```

---

## 3. Gestion des branches

### Créer et naviguer

```bash
# Lister les branches locales
git branch

# Lister toutes les branches (locales + remote)
git branch -a

# Créer une branche
git branch feature/login

# Créer et basculer vers la nouvelle branche
git checkout -b feature/login

# Nouvelle syntaxe recommandée (Git >= 2.23)
git switch -c feature/login

# Basculer vers une branche existante
git checkout develop
git switch develop

# Renommer une branche
git branch -m ancien-nom nouveau-nom

# Supprimer une branche (si mergée)
git branch -d feature/login

# Forcer la suppression
git branch -D feature/login

# Supprimer une branche remote
git push origin --delete feature/login
```

### Merge vs Rebase

#### Git Merge

```bash
# Fusionner feature dans develop
git switch develop
git merge feature/login

# Merge avec commit explicite (recommandé pour garder l'historique)
git merge --no-ff feature/login -m "Merge branch 'feature/login' into develop"
```

Le merge crée un **commit de fusion** et préserve l'historique des branches :

```
      A---B---C feature/login
     /         \
D---E---F---G---H develop   (H = commit de merge)
```

#### Git Rebase

```bash
# Rebaser feature sur develop
git switch feature/login
git rebase develop
```

Le rebase **réécrit l'historique** en rejouant les commits sur la branche cible :

```
Avant:                    Après git rebase develop:
      A---B feature              A'--B' feature
     /                          /
D---E---F develop    D---E---F develop
```

| Critère | Merge | Rebase |
|---------|-------|--------|
| Historique | Préservé (non linéaire) | Réécrit (linéaire) |
| Traçabilité | Oui, on voit l'origine | Non, commits réécrits |
| Utilisation | Branches partagées, releases | Feature branches locales |
| Risque | Faible | Risqué sur branches partagées |

**Règle d'or** : Ne jamais rebaser une branche partagée avec d'autres développeurs.

### Rebase interactif

Le rebase interactif permet de réécrire l'historique des N derniers commits :

```bash
# Réécrire les 3 derniers commits
git rebase -i HEAD~3
```

L'éditeur s'ouvre avec :
```
pick a1b2c3 feat: ajouter le formulaire de connexion
pick d4e5f6 fix: correction typo
pick g7h8i9 wip: debug temporaire

# Commandes disponibles:
# p, pick   = utiliser le commit tel quel
# r, reword = modifier le message du commit
# e, edit   = arrêter pour amender
# s, squash = fusionner avec le commit précédent (garder le message)
# f, fixup  = fusionner avec le commit précédent (supprimer le message)
# d, drop   = supprimer ce commit
```

Exemple : squash des commits WIP avant de merger

```
pick a1b2c3 feat: ajouter le formulaire de connexion
fixup d4e5f6 fix: correction typo
drop g7h8i9 wip: debug temporaire
```

### Résolution de conflits

Quand Git ne peut pas fusionner automatiquement, il marque les conflits :

```java
<<<<<<< HEAD (branche courante)
public String getNom() {
    return this.nom.trim();
}
=======
public String getNom() {
    return this.nom.toUpperCase();
}
>>>>>>> feature/uppercase-names (branche à merger)
```

**Étapes de résolution :**

```bash
# 1. Voir les fichiers en conflit
git status

# 2. Ouvrir chaque fichier et résoudre manuellement

# 3. Utiliser un outil de merge (optionnel)
git mergetool

# 4. Marquer comme résolu
git add src/main/java/MonService.java

# 5. Finaliser le merge
git commit

# Annuler le merge si nécessaire
git merge --abort
```

### Cherry-pick

Appliquer un commit spécifique d'une branche sur une autre :

```bash
# Appliquer un commit spécifique
git cherry-pick a1b2c3d

# Appliquer une plage de commits
git cherry-pick a1b2c3d..e4f5g6h

# Cherry-pick sans committer (pour modifier)
git cherry-pick --no-commit a1b2c3d
```

---

## 4. Stash — Mise en attente des modifications

Le stash permet de sauvegarder temporairement des modifications non commitées.

```bash
# Sauvegarder les modifications courantes
git stash push -m "WIP: formulaire de connexion en cours"

# Sauvegarder aussi les fichiers non suivis
git stash push -u -m "WIP: avec nouveaux fichiers"

# Lister les stash
git stash list
# stash@{0}: On feature/login: WIP: formulaire de connexion en cours
# stash@{1}: On develop: WIP: ancienne sauvegarde

# Appliquer et supprimer le dernier stash
git stash pop

# Appliquer un stash spécifique sans le supprimer
git stash apply stash@{1}

# Supprimer un stash
git stash drop stash@{1}

# Voir le contenu d'un stash
git stash show -p stash@{0}

# Créer une branche depuis un stash
git stash branch feature/nouvelle-branch stash@{0}

# Vider tous les stash
git stash clear
```

---

## 5. Tags

Les tags marquent des points importants dans l'historique, typiquement les releases.

```bash
# Créer un tag léger (simple pointeur)
git tag v1.0.0

# Créer un tag annoté (avec métadonnées)
git tag -a v1.0.0 -m "Release version 1.0.0 - Première version stable"

# Tagger un commit spécifique
git tag -a v0.9.0 a1b2c3d -m "Release candidate 1"

# Lister les tags
git tag
git tag -l "v1.*"

# Voir les détails d'un tag
git show v1.0.0

# Pousser un tag spécifique
git push origin v1.0.0

# Pousser tous les tags
git push --tags
git push origin --tags

# Supprimer un tag local
git tag -d v1.0.0

# Supprimer un tag remote
git push origin --delete v1.0.0

# Basculer sur un tag (détached HEAD)
git checkout v1.0.0
```

---

## 6. Gestion des remotes

```bash
# Voir les remotes configurés
git remote -v

# Ajouter un remote
git remote add origin https://github.com/user/repo.git

# Ajouter un deuxième remote (ex: GitLab en plus de GitHub)
git remote add gitlab https://gitlab.com/user/repo.git

# Modifier l'URL d'un remote
git remote set-url origin https://github.com/user/nouveau-repo.git

# Renommer un remote
git remote rename origin upstream

# Supprimer un remote
git remote remove gitlab

# Voir les informations détaillées d'un remote
git remote show origin
```

---

## 7. Commandes avancées

### Visualisation avancée de l'historique

```bash
# Graphe complet de toutes les branches
git log --oneline --graph --all --decorate

# Alias utile à configurer
git config --global alias.lg "log --oneline --graph --all --decorate"
git lg
```

### Git Bisect — Trouver un commit problématique

`git bisect` utilise une recherche binaire pour trouver le commit qui a introduit un bug.

```bash
# Démarrer la session bisect
git bisect start

# Marquer le commit actuel comme mauvais
git bisect bad

# Marquer un commit connu comme bon (avant le bug)
git bisect good v1.0.0

# Git va checkout un commit intermédiaire
# Tester, puis indiquer si c'est bon ou mauvais
git bisect good   # ou
git bisect bad

# Répéter jusqu'à trouver le commit fautif
# Git affiche : "a1b2c3d is the first bad commit"

# Terminer et revenir à HEAD
git bisect reset

# Automatiser avec un script
git bisect start
git bisect bad HEAD
git bisect good v1.0.0
git bisect run ./test.sh   # script retournant 0 si OK, 1 si KO
```

### Git Blame — Identifier l'auteur de chaque ligne

```bash
# Voir l'auteur de chaque ligne
git blame src/main/java/MonService.java

# Format court
git blame -s src/main/java/MonService.java

# Limiter aux lignes 10-20
git blame -L 10,20 src/main/java/MonService.java

# Ignorer les reformatages (whitespace)
git blame -w src/main/java/MonService.java
```

### Git Reflog — Récupérer des commits perdus

Le reflog enregistre toutes les opérations effectuées sur le dépôt local.

```bash
# Voir le reflog
git reflog

# Exemple de sortie:
# a1b2c3d HEAD@{0}: commit: feat: ajout service
# d4e5f6g HEAD@{1}: reset: moving to HEAD~1
# g7h8i9a HEAD@{2}: commit: fix: correction bug

# Récupérer un commit perdu après un reset
git checkout d4e5f6g   # basculer sur le commit perdu
git checkout -b recovery/mon-travail  # créer une branche

# Ou directement restaurer
git reset --hard HEAD@{2}
```

### Git Reset — Annuler des commits

```bash
# --soft : annule le commit, garde les modifications stagées
git reset --soft HEAD~1

# --mixed (défaut) : annule le commit, garde les modifications non stagées
git reset --mixed HEAD~1
git reset HEAD~1

# --hard : annule le commit ET supprime les modifications (IRRÉVERSIBLE)
git reset --hard HEAD~1

# Dépiler N commits
git reset --soft HEAD~3
```

| Option | Commit | Staging Area | Working Directory |
|--------|--------|--------------|-------------------|
| `--soft` | Annulé | Modifié | Intact |
| `--mixed` | Annulé | Vidé | Modifié |
| `--hard` | Annulé | Vidé | Vidé |

### Git Revert — Annuler de façon sécurisée

Contrairement à `reset`, `revert` crée un nouveau commit qui annule les modifications. Sûr sur les branches partagées.

```bash
# Créer un commit qui inverse le commit SHA
git revert a1b2c3d

# Revert sans ouvrir l'éditeur
git revert --no-edit a1b2c3d

# Revert plusieurs commits
git revert HEAD~3..HEAD

# Préparer le revert sans committer
git revert --no-commit a1b2c3d
```

### .gitignore

```gitignore
# Fichiers de compilation Java
target/
*.class
*.jar
*.war

# IDE
.idea/
*.iml
.vscode/
.eclipse/
*.swp

# Node.js / Angular
node_modules/
dist/
.angular/

# Fichiers sensibles
.env
.env.local
application-local.properties
secrets.yml

# OS
.DS_Store
Thumbs.db
```

Gitignore global (pour tous les projets) :

```bash
# Configurer un gitignore global
git config --global core.excludesfile ~/.gitignore_global
```

### Git Config — Configuration et alias

```bash
# Configuration de base
git config --global user.name "Jean Dupont"
git config --global user.email "jean.dupont@example.com"
git config --global core.editor "code --wait"
git config --global init.defaultBranch main

# Alias utiles
git config --global alias.st "status -s"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.lg "log --oneline --graph --all --decorate"
git config --global alias.undo "reset --soft HEAD~1"
git config --global alias.staged "diff --cached"

# Voir la configuration
git config --list
git config --global --list
```

---

## 8. Conventional Commits

La convention Conventional Commits définit un format standardisé pour les messages de commit, facilitant la génération automatique de changelogs et la gestion sémantique des versions.

### Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types principaux

| Type | Usage | Exemple |
|------|-------|---------|
| `feat` | Nouvelle fonctionnalité | `feat(auth): ajouter la connexion OAuth2` |
| `fix` | Correction de bug | `fix(api): corriger le retour 500 sur /users` |
| `docs` | Documentation uniquement | `docs: mettre à jour le README` |
| `style` | Formatage, pas de logique | `style: reformatter selon Checkstyle` |
| `refactor` | Refactorisation sans changement de comportement | `refactor(user): extraire la validation dans un service` |
| `test` | Ajout ou modification de tests | `test(user): ajouter tests unitaires UserService` |
| `chore` | Tâches de maintenance | `chore: mettre à jour les dépendances Maven` |
| `perf` | Amélioration des performances | `perf(query): optimiser la requête SQL des commandes` |
| `ci` | Configuration CI/CD | `ci: ajouter le pipeline GitHub Actions` |
| `build` | Système de build | `build: migrer vers Maven 3.9` |

### Exemples complets

```
feat(user-service): ajouter l'endpoint de création d'utilisateur

Implémentation de POST /api/users avec validation des données
et hashage du mot de passe avec BCrypt.

Closes #42
```

```
fix(auth): corriger l'expiration du token JWT

Le token expirait prématurément à cause d'un calcul incorrect
de la date d'expiration en UTC.

Fixes #87
BREAKING CHANGE: la durée du token passe de 1h à 24h par défaut
```

---

## 9. Gitflow — Modèle de branches

### Concept (Vincent Driessen, 2010)

Gitflow est un modèle de branches structuré conçu pour des projets avec des cycles de release planifiés.

```
main      ●────────────────────────────────────────●────────►
           \                                       /
hotfix      └──●──────────────────────────────────/
                                                 /
main      ●───────────────────────────────────●─/───────────►
           \                               ↑  /
release     └──●──●───────────────────●───/──/
                                     ↑  /
develop   ●───●───●───●─────────────●──────●────────────────►
               \       \           /   \   /
feature/A       └──●────●──────────/    \ /
feature/B                \──────────────●
```

### Branches principales

**`main` (ou `master`)** — Branche de production
- Contient uniquement du code stable et déployé en production
- Chaque commit sur `main` correspond à une release taguée
- Personne ne commit directement sur `main`

**`develop`** — Branche d'intégration
- Contient le code de la prochaine release
- C'est depuis `develop` que partent les branches `feature`
- Toujours en état déployable

### Branches de support

#### Feature branches

```bash
# Créer une feature branch depuis develop
git switch develop
git switch -c feature/gestion-commandes

# Développer...
git add .
git commit -m "feat(order): ajouter le modèle Order"
git commit -m "feat(order): implémenter OrderService"
git commit -m "test(order): ajouter tests unitaires"

# Merger dans develop via Pull/Merge Request
git switch develop
git merge --no-ff feature/gestion-commandes
git branch -d feature/gestion-commandes
git push origin develop
```

Conventions de nommage :
- `feature/TICKET-123-description-courte`
- `feature/ajout-authentification-oauth`

#### Release branches

```bash
# Créer une release depuis develop quand les features sont prêtes
git switch develop
git switch -c release/1.2.0

# Mettre à jour les numéros de version
# pom.xml : <version>1.2.0</version>
# package.json : "version": "1.2.0"
git commit -am "chore: bump version to 1.2.0"

# Corrections mineures uniquement sur cette branche
git commit -m "fix(release): corriger le message d'erreur 404"

# Merger dans main ET develop
git switch main
git merge --no-ff release/1.2.0
git tag -a v1.2.0 -m "Release version 1.2.0"

git switch develop
git merge --no-ff release/1.2.0

git branch -d release/1.2.0
git push origin main develop --tags
```

#### Hotfix branches

```bash
# Bug critique découvert en production
git switch main
git switch -c hotfix/correction-securite-jwt

# Corriger le bug
git commit -m "fix(security): corriger la validation du token JWT"

# Merger dans main ET develop
git switch main
git merge --no-ff hotfix/correction-securite-jwt
git tag -a v1.2.1 -m "Hotfix: correction sécurité JWT"

git switch develop
git merge --no-ff hotfix/correction-securite-jwt

git branch -d hotfix/correction-securite-jwt
git push origin main develop --tags
```

### Gitflow CLI

```bash
# Installer git-flow
# macOS: brew install git-flow
# Ubuntu: apt-get install git-flow

# Initialiser gitflow dans un projet
git flow init

# Feature
git flow feature start gestion-commandes
git flow feature finish gestion-commandes

# Release
git flow release start 1.2.0
git flow release finish 1.2.0

# Hotfix
git flow hotfix start correction-jwt
git flow hotfix finish correction-jwt
```

### Workflow complet Gitflow — Étape par étape

```
Étape 1 : Sprint démarre
  → Créer feature/user-management depuis develop
  → git switch -c feature/user-management develop

Étape 2 : Développement
  → Committer régulièrement
  → git commit -m "feat(user): ajouter entité User"
  → git commit -m "feat(user): implémenter CRUD UserService"
  → git commit -m "test(user): tests unitaires UserService"

Étape 3 : Mise à jour régulière depuis develop
  → git fetch origin
  → git rebase origin/develop  (garder l'historique propre)

Étape 4 : Pull Request / Merge Request
  → Pousser la branche : git push -u origin feature/user-management
  → Créer une MR/PR sur GitLab/GitHub
  → Code review par l'équipe
  → Corriger les remarques
  → Approuver et merger (--no-ff)

Étape 5 : Préparer la release
  → git switch -c release/2.0.0 develop
  → Bumper les versions
  → Tests d'intégration
  → Corrections mineures

Étape 6 : Livraison
  → Merger release/2.0.0 dans main
  → Tagger : git tag -a v2.0.0
  → Merger release/2.0.0 dans develop
  → Supprimer la branche release

Étape 7 : Déploiement
  → Le tag v2.0.0 déclenche le pipeline CI/CD
  → Déploiement en production
```

### Variantes de workflow

#### GitHub Flow (simplifié)

Idéal pour le déploiement continu :

```
main ←──── Pull Requests ←──── feature branches
```
- Une seule branche principale (`main`)
- Les features partent de `main`, retournent dans `main`
- Déploiement automatique à chaque merge dans `main`
- Adapté aux SaaS et applications web à déploiement fréquent

#### GitLab Flow

Extension de GitHub Flow avec des branches d'environnement :

```
feature → main → staging → production
```

#### Trunk-Based Development

- Tous les développeurs committent directement sur `main` (le trunk)
- Features incomplètes masquées par des feature flags
- Intégration continue extrême
- Adopté par Google, Facebook

| Workflow | Cadence de release | Équipe | Complexité |
|----------|-------------------|--------|------------|
| Gitflow | Plannifiée (sprints) | Moyenne/Grande | Élevée |
| GitHub Flow | Continue (CD) | Petite/Moyenne | Faible |
| GitLab Flow | Par environnement | Moyenne | Moyenne |
| Trunk-Based | Continue | Toute taille | Faible (avec feature flags) |

---

## 10. GitLab

### GitLab vs GitHub

| Fonctionnalité | GitLab | GitHub |
|----------------|--------|--------|
| CI/CD intégré | Oui (natif) | Via Actions |
| Auto DevOps | Oui | Non |
| Container Registry | Oui (intégré) | Oui (GHCR) |
| Self-hosted gratuit | Oui (Community) | Non (Payant) |
| Issues + Boards | Oui | Oui |
| Merge Requests | Oui | Pull Requests |
| Runners | Oui | Runners GitHub Actions |

### Merge Requests (MR)

Une Merge Request est une proposition de fusion de code qui déclenche une revue de code.

**Création d'une MR :**
1. Pousser la branche feature sur GitLab
2. GitLab affiche un lien direct pour créer la MR
3. Renseigner : titre, description, assigné, reviewers, labels, milestone
4. Lier à une issue : `Closes #42` dans la description
5. Configurer les options de merge : Delete source branch, Squash commits

**Règles d'approbation :**
- Settings > Merge requests > Approval rules
- Exemple : Requérir 2 approbations dont 1 senior
- CODEOWNERS pour les fichiers critiques

**Stratégies de merge :**
- Merge commit (--no-ff)
- Squash and merge
- Rebase and merge

### Issues et Boards

```markdown
## Issue #42 : Implémenter la gestion des commandes

**Labels :** backend, sprint-3, priority::high
**Milestone :** v2.0.0
**Assigné :** Jean Dupont

### Description
Implémenter le CRUD complet pour les commandes.

### Critères d'acceptation
- [ ] GET /api/orders - Lister les commandes
- [ ] GET /api/orders/{id} - Détail commande
- [ ] POST /api/orders - Créer une commande
- [ ] PUT /api/orders/{id} - Modifier une commande
- [ ] DELETE /api/orders/{id} - Supprimer une commande
```

### CI/CD avec `.gitlab-ci.yml`

```yaml
# .gitlab-ci.yml complet pour un projet Java Spring Boot + Angular

image: ubuntu:22.04

stages:
  - test
  - build
  - quality
  - docker
  - deploy

variables:
  MAVEN_OPTS: "-Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository"
  DOCKER_IMAGE: $CI_REGISTRY_IMAGE
  JAVA_VERSION: "17"

cache:
  paths:
    - .m2/repository
    - frontend/node_modules

# ─── Backend Tests ────────────────────────────────────────────────
test-backend:
  stage: test
  image: maven:3.9-eclipse-temurin-17
  script:
    - cd backend
    - mvn test --no-transfer-progress
  coverage: '/Total.*?([0-9]{1,3})%/'
  artifacts:
    when: always
    reports:
      junit: backend/target/surefire-reports/TEST-*.xml
    paths:
      - backend/target/surefire-reports/
    expire_in: 1 week
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_BRANCH == "main"

# ─── Frontend Tests ───────────────────────────────────────────────
test-frontend:
  stage: test
  image: node:20-alpine
  script:
    - cd frontend
    - npm ci
    - npm run test -- --watch=false --browsers=ChromeHeadless
  artifacts:
    when: always
    reports:
      junit: frontend/coverage/junit.xml
    expire_in: 1 week

# ─── Build Backend ────────────────────────────────────────────────
build-backend:
  stage: build
  image: maven:3.9-eclipse-temurin-17
  script:
    - cd backend
    - mvn package -DskipTests --no-transfer-progress
  artifacts:
    paths:
      - backend/target/*.jar
    expire_in: 1 day

# ─── Build Frontend ───────────────────────────────────────────────
build-frontend:
  stage: build
  image: node:20-alpine
  script:
    - cd frontend
    - npm ci
    - npm run build -- --configuration=production
  artifacts:
    paths:
      - frontend/dist/
    expire_in: 1 day

# ─── SonarQube ────────────────────────────────────────────────────
sonarqube-analysis:
  stage: quality
  image: maven:3.9-eclipse-temurin-17
  script:
    - cd backend
    - mvn sonar:sonar
      -Dsonar.host.url=$SONAR_HOST_URL
      -Dsonar.login=$SONAR_TOKEN
      -Dsonar.projectKey=$CI_PROJECT_PATH_SLUG
  allow_failure: true
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
    - if: $CI_COMMIT_BRANCH == "main"

# ─── Docker Build & Push ──────────────────────────────────────────
docker-build:
  stage: docker
  image: docker:24
  services:
    - docker:24-dind
  before_script:
    - docker login -u $CI_REGISTRY_USER -p $CI_REGISTRY_PASSWORD $CI_REGISTRY
  script:
    - docker build -t $DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA ./backend
    - docker build -t $DOCKER_IMAGE/frontend:$CI_COMMIT_SHORT_SHA ./frontend
    - docker push $DOCKER_IMAGE:$CI_COMMIT_SHORT_SHA
    - docker push $DOCKER_IMAGE/frontend:$CI_COMMIT_SHORT_SHA
  rules:
    - if: $CI_COMMIT_BRANCH == "main"
    - if: $CI_COMMIT_TAG

# ─── Deploy ───────────────────────────────────────────────────────
deploy-staging:
  stage: deploy
  image: alpine:3.18
  before_script:
    - apk add --no-cache openssh-client
    - eval $(ssh-agent -s)
    - echo "$SSH_PRIVATE_KEY" | ssh-add -
  script:
    - ssh -o StrictHostKeyChecking=no deploy@$STAGING_HOST
      "docker-compose pull && docker-compose up -d"
  environment:
    name: staging
    url: https://staging.monapp.com
  rules:
    - if: $CI_COMMIT_BRANCH == "develop"
```

### Protected Branches

Settings > Repository > Protected branches :
- `main` : Maintainers peuvent merger, personne ne peut push directement
- `develop` : Developers peuvent merger via MR, pas de push direct
- `release/*` : Maintainers uniquement

---

## 11. GitHub

### Pull Requests

**Création :** Pousser une branche → GitHub propose de créer la PR automatiquement

**CODEOWNERS** — Reviewers automatiques par fichier :

```
# .github/CODEOWNERS

# Propriétaires globaux
* @senior-dev

# Backend Java
/backend/ @java-team-lead @backend-dev

# Frontend Angular
/frontend/ @angular-team-lead @frontend-dev

# Configuration CI/CD
/.github/ @devops-lead
/docker-compose*.yml @devops-lead
```

**Branch Protection Rules** :
- Require pull request reviews before merging (2 reviewers)
- Require status checks (CI pipeline doit passer)
- Require branches to be up to date before merging
- Require signed commits
- Do not allow force pushes

### GitHub Actions

Structure d'un workflow :

```yaml
# .github/workflows/ci.yml

name: CI Pipeline Java + Angular

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main, develop ]
  workflow_dispatch:    # Déclenchement manuel
  schedule:
    - cron: '0 2 * * 1'  # Chaque lundi à 2h du matin

env:
  JAVA_VERSION: '17'
  NODE_VERSION: '20'

jobs:
  # ─── Tests Backend ──────────────────────────────────────────────
  test-backend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./backend

    steps:
      - name: Checkout du code
        uses: actions/checkout@v4

      - name: Configuration JDK ${{ env.JAVA_VERSION }}
        uses: actions/setup-java@v4
        with:
          java-version: ${{ env.JAVA_VERSION }}
          distribution: 'temurin'
          cache: 'maven'

      - name: Exécution des tests
        run: mvn test --no-transfer-progress

      - name: Publication des rapports de tests
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: test-results-backend
          path: backend/target/surefire-reports/

  # ─── Tests Frontend ─────────────────────────────────────────────
  test-frontend:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: ./frontend

    steps:
      - uses: actions/checkout@v4

      - name: Configuration Node.js ${{ env.NODE_VERSION }}
        uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Installation des dépendances
        run: npm ci

      - name: Exécution des tests
        run: npm run test -- --watch=false --browsers=ChromeHeadless

  # ─── Build et Push Docker ───────────────────────────────────────
  docker:
    needs: [ test-backend, test-frontend ]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'

    steps:
      - uses: actions/checkout@v4

      - name: Login au GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build et push de l'image Docker
        uses: docker/build-push-action@v5
        with:
          context: ./backend
          push: true
          tags: |
            ghcr.io/${{ github.repository }}/backend:latest
            ghcr.io/${{ github.repository }}/backend:${{ github.sha }}

  # ─── Déploiement en staging ─────────────────────────────────────
  deploy-staging:
    needs: docker
    runs-on: ubuntu-latest
    environment:
      name: staging
      url: https://staging.monapp.com

    steps:
      - name: Déploiement sur le serveur staging
        uses: appleboy/ssh-action@v1.0.0
        with:
          host: ${{ secrets.STAGING_HOST }}
          username: ${{ secrets.STAGING_USER }}
          key: ${{ secrets.SSH_PRIVATE_KEY }}
          script: |
            cd /app
            docker-compose pull
            docker-compose up -d
            docker system prune -f
```

**Secrets GitHub :**
- Settings > Secrets and variables > Actions
- `STAGING_HOST`, `SSH_PRIVATE_KEY`, `SONAR_TOKEN`
- Référence : `${{ secrets.NOM_SECRET }}`

### Dependabot

```yaml
# .github/dependabot.yml
version: 2
updates:
  # Mises à jour Maven (Java)
  - package-ecosystem: "maven"
    directory: "/backend"
    schedule:
      interval: "weekly"
      day: "monday"
    open-pull-requests-limit: 10
    reviewers:
      - "java-team-lead"

  # Mises à jour npm (Angular)
  - package-ecosystem: "npm"
    directory: "/frontend"
    schedule:
      interval: "weekly"
    open-pull-requests-limit: 10

  # Mises à jour des GitHub Actions
  - package-ecosystem: "github-actions"
    directory: "/"
    schedule:
      interval: "weekly"
```

---

## 12. Bonnes pratiques de collaboration

### Code Review — Ce qu'il faut vérifier

**Checklist de code review :**

```
Fonctionnel
  □ Le code fait ce que la spécification demande
  □ Les cas limites (null, vide, erreur) sont gérés
  □ Pas de régression visible

Qualité
  □ Nommage clair et cohérent (variables, méthodes, classes)
  □ Pas de code dupliqué (DRY)
  □ Fonctions courtes et responsabilité unique (SRP)
  □ Pas de magic numbers/strings → constantes nommées

Tests
  □ Tests unitaires pour la logique métier
  □ Couverture suffisante des nouvelles fonctions
  □ Tests significatifs (pas que des happy paths)

Sécurité
  □ Pas de secrets hardcodés
  □ Validation des entrées utilisateur
  □ Pas de SQL injection possible

Performance
  □ Pas de requêtes N+1
  □ Pas de boucles dans les boucles inutiles
  □ Ressources correctement fermées (try-with-resources)
```

### Commits atomiques

Chaque commit doit représenter un changement logique unique et cohérent.

Mauvais :
```
✗ git commit -m "plein de trucs"  (contient 15 fichiers sans lien)
✗ git commit -m "wip"
✗ git commit -m "correction"
```

Bon :
```
✓ feat(user): ajouter l'entité User avec ses validations
✓ feat(user): implémenter UserRepository avec JPA
✓ feat(user): créer UserService avec CRUD
✓ test(user): ajouter tests unitaires UserService
```

### Stratégies de merge comparées

| Stratégie | Historique | Traçabilité | Utilisation |
|-----------|-----------|-------------|-------------|
| **Merge commit** | Préservé avec commit de merge | Haute | Branches de longue durée (feature, release) |
| **Squash and merge** | N commits → 1 commit | Moyenne | Features avec beaucoup de WIP commits |
| **Rebase and merge** | Historique linéaire | Bonne | Features propres, petites |

---

## Récapitulatif des commandes essentielles

```bash
# Quotidien
git status          # État du dépôt
git log --oneline   # Historique
git diff            # Modifications
git add -p          # Staging interactif
git commit -m ""    # Committer
git pull --rebase   # Synchroniser
git push            # Envoyer

# Branches
git switch -c feature/xxx   # Nouvelle branche
git switch develop           # Changer de branche
git merge --no-ff feature/x  # Merger

# Dépannage
git stash push -m ""     # Sauvegarder
git reflog               # Retrouver commits perdus
git bisect start         # Trouver un bug
git revert SHA           # Annuler un commit (safe)
git reset --soft HEAD~1  # Défaire le dernier commit
```
