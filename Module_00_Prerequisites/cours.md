# Module 00 - Prérequis et Environnement de Développement

> **Durée estimée** : 8 heures | **Niveau** : Débutant | **Module** : 00/13

---

## Objectifs Pédagogiques

A l'issue de ce module, vous serez capable de :

- Installer et configurer un environnement de développement fullstack complet
- Utiliser la ligne de commande sous Linux et Windows
- Maîtriser les commandes Git de base
- Écrire du JavaScript ES6+ moderne (fonctions fléchées, destructuring, Promises, async/await)
- Écrire des requêtes SQL fondamentales (SELECT, JOIN, GROUP BY)
- Vérifier que votre environnement est opérationnel pour la suite de la formation

---

## 1. Installation et Configuration de l'Environnement

### 1.1 JDK 17 (Java Development Kit)

Le JDK 17 est la version **LTS (Long-Term Support)** de Java que nous utiliserons tout au long de la formation.

#### Téléchargement

Plusieurs distributions sont disponibles, toutes compatibles :

| Distribution | Fournisseur | URL de téléchargement |
|--------------|-------------|----------------------|
| **Eclipse Temurin** (recommandé) | Eclipse Foundation | https://adoptium.net |
| **Oracle JDK** | Oracle | https://www.oracle.com/java |
| **Amazon Corretto** | Amazon | https://aws.amazon.com/corretto |
| **Microsoft Build of OpenJDK** | Microsoft | https://www.microsoft.com/openjdk |

#### Installation sur Windows

1. Télécharger l'installateur `.msi` depuis https://adoptium.net
2. Choisir **Eclipse Temurin 17 (LTS)**
3. Lancer l'installateur et suivre les étapes
4. Cocher "Set JAVA_HOME variable" et "Add to PATH"
5. Redémarrer le terminal

#### Installation sur macOS

```bash
# Avec Homebrew (recommandé)
brew install --cask temurin@17

# Vérification
java -version
javac -version
```

#### Installation sur Linux (Ubuntu/Debian)

```bash
# Mise à jour des paquets
sudo apt update

# Installation du JDK 17
sudo apt install openjdk-17-jdk

# Vérification
java -version
javac -version

# Définir JAVA_HOME manuellement si nécessaire
export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH

# Rendre permanent dans ~/.bashrc
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

#### Vérification de l'Installation

```bash
# Vérifier la version Java
java -version
# Résultat attendu :
# openjdk version "17.0.x" 2023-xx-xx
# OpenJDK Runtime Environment Temurin-17.x.x
# OpenJDK 64-Bit Server VM Temurin-17.x.x

# Vérifier le compilateur Java
javac -version
# Résultat attendu :
# javac 17.0.x

# Vérifier JAVA_HOME
echo $JAVA_HOME        # Linux/macOS
echo %JAVA_HOME%       # Windows (cmd)
$env:JAVA_HOME         # Windows (PowerShell)
```

#### Test Rapide : Premier Programme Java

```bash
# Créer un fichier HelloWorld.java
cat > HelloWorld.java << 'EOF'
public class HelloWorld {
    public static void main(String[] args) {
        System.out.println("Java 17 est installé et fonctionne !");
        System.out.println("Version : " + System.getProperty("java.version"));
    }
}
EOF

# Compiler
javac HelloWorld.java

# Exécuter
java HelloWorld
# Résultat : Java 17 est installé et fonctionne !
```

---

### 1.2 Maven

Maven est l'outil de build et de gestion des dépendances Java le plus utilisé en entreprise.

#### Téléchargement et Installation

```bash
# Télécharger Maven depuis https://maven.apache.org/download.cgi
# Choisir "Binary tar.gz archive" ou "Binary zip archive"

# Linux/macOS - Extraction
tar -xzf apache-maven-3.9.x-bin.tar.gz
sudo mv apache-maven-3.9.x /opt/maven

# Configurer les variables d'environnement (Linux/macOS)
echo 'export MAVEN_HOME=/opt/maven' >> ~/.bashrc
echo 'export PATH=$MAVEN_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc

# Windows : Dézipper dans C:\Program Files\Maven
# Ajouter C:\Program Files\Maven\bin au PATH système
```

#### Vérification

```bash
mvn -version
# Résultat attendu :
# Apache Maven 3.9.x
# Maven home: /opt/maven
# Java version: 17.0.x, vendor: Eclipse Adoptium
```

#### Structure d'un Projet Maven

```
mon-projet/
├── pom.xml                    ← Fichier de configuration Maven
├── src/
│   ├── main/
│   │   ├── java/              ← Code source principal
│   │   │   └── com/exemple/
│   │   │       └── App.java
│   │   └── resources/         ← Fichiers de configuration
│   │       └── application.properties
│   └── test/
│       ├── java/              ← Tests unitaires
│       │   └── com/exemple/
│       │       └── AppTest.java
│       └── resources/
└── target/                    ← Fichiers compilés (généré par Maven)
```

#### Commandes Maven Essentielles

```bash
# Nettoyer le projet (supprimer le dossier target)
mvn clean

# Compiler le projet
mvn compile

# Exécuter les tests
mvn test

# Construire le JAR (sans les tests)
mvn package -DskipTests

# Construire le JAR (avec les tests)
mvn package

# Installer dans le dépôt local Maven (~/.m2)
mvn install

# Tout nettoyer et reconstruire
mvn clean install

# Voir les dépendances du projet (arbre)
mvn dependency:tree
```

---

### 1.3 Node.js et npm

Node.js est nécessaire pour exécuter les outils Angular (Angular CLI, webpack, etc.).

#### Téléchargement

Utiliser **nvm** (Node Version Manager) pour gérer plusieurs versions de Node.js :

```bash
# Installation de nvm (Linux/macOS)
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Recharger le terminal
source ~/.bashrc

# Lister les versions disponibles
nvm list-remote --lts

# Installer Node.js 20 LTS (recommandé avec Angular 21)
nvm install 20
nvm use 20
nvm alias default 20

# Vérification
node --version   # v20.x.x
npm --version    # 10.x.x
```

#### Installation sur Windows

1. Télécharger **nvm-windows** depuis https://github.com/coreybutler/nvm-windows
2. Installer nvm-windows
3. Ouvrir un terminal en tant qu'administrateur :

```powershell
nvm install 20
nvm use 20
node --version
npm --version
```

#### Installation d'Angular CLI

```bash
# Installation globale d'Angular CLI
npm install -g @angular/cli@latest

# Vérification
ng version
# Résultat attendu :
# Angular CLI: 21.x.x
# Node: 20.x.x
# Package Manager: npm 10.x.x

# Créer un premier projet test
ng new mon-projet-test --routing --style=css
cd mon-projet-test
ng serve
# Ouvrir http://localhost:4200
```

---

### 1.4 VS Code (Visual Studio Code)

#### Téléchargement

Télécharger depuis https://code.visualstudio.com

#### Extensions Indispensables pour Angular

Ouvrir VS Code et installer les extensions suivantes (Ctrl+Shift+X) :

```
Extensions Angular :
- Angular Language Service (angular.ng-template)
- Angular Snippets (johnpapa.angular2)
- TypeScript Importer (pmneo.tsimporter)

Extensions Générales :
- ESLint (dbaeumer.vscode-eslint)
- Prettier - Code formatter (esbenp.prettier-vscode)
- GitLens (eamodio.gitlens)
- Material Icon Theme (pkief.material-icon-theme)
- REST Client (humao.rest-client)
- Thunder Client (rangav.vscode-thunder-client)

Extensions CSS/HTML :
- Auto Rename Tag (formulahendry.auto-rename-tag)
- CSS Peek (pranaygp.vscode-css-peek)
- Bootstrap 5 Quick Snippets (anbuselvanrocky.bootstrap5-vscode)
```

#### Configuration VS Code (settings.json)

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.tabSize": 2,
  "editor.wordWrap": "on",
  "typescript.preferences.importModuleSpecifier": "relative",
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "[typescript]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  },
  "[html]": {
    "editor.defaultFormatter": "esbenp.prettier-vscode"
  }
}
```

---

### 1.5 IntelliJ IDEA

#### Téléchargement

- **Community Edition** (gratuite) : https://www.jetbrains.com/idea/download/
- **Ultimate Edition** (payante, recommandée) : inclut Spring, JPA, SQL, etc.

#### Plugins Recommandés

```
Plugins IntelliJ IDEA :
- Lombok (intégré dans les versions récentes)
- Spring Boot (intégré dans Ultimate)
- SonarLint
- GitToolBox
- Rainbow Brackets
- Key Promoter X (aide à mémoriser les raccourcis)
- Presentation Assistant
```

#### Raccourcis Clavier Essentiels (IntelliJ)

| Action | Windows/Linux | macOS |
|--------|---------------|-------|
| Rechercher partout | Double Shift | Double Shift |
| Aller à la définition | Ctrl+B | Cmd+B |
| Refactorer (renommer) | Shift+F6 | Shift+F6 |
| Exécuter le programme | Shift+F10 | Ctrl+R |
| Exécuter les tests | Shift+F9 | Ctrl+D |
| Formatter le code | Ctrl+Alt+L | Cmd+Option+L |
| Importer les classes | Alt+Enter | Option+Enter |
| Générer du code | Alt+Insert | Cmd+N |

---

### 1.6 Postman

Postman est l'outil de référence pour tester et documenter les API REST.

#### Installation

Télécharger depuis https://www.postman.com/downloads/

#### Concepts Clés Postman

```
Collection      → Groupe de requêtes organisées par projet/module
Environment     → Variables d'environnement (URL, tokens, etc.)
Request         → Requête HTTP (GET, POST, PUT, DELETE...)
Pre-request     → Script exécuté avant la requête
Tests           → Script de validation de la réponse
```

#### Exemple de Collection Postman pour notre API

```javascript
// Environnement "Local"
{
  "base_url": "http://localhost:8080",
  "token": "",
  "user_id": ""
}

// Requête : POST /auth/login
// Body (JSON) :
{
  "email": "admin@example.com",
  "password": "Admin123!"
}

// Script de test post-requête (onglet "Tests") :
pm.test("Status 200", () => {
  pm.response.to.have.status(200);
});

pm.test("Token présent", () => {
  const jsonData = pm.response.json();
  pm.expect(jsonData.token).to.be.a('string');
  pm.environment.set("token", jsonData.token);
});
```

---

### 1.7 Docker Desktop

Docker permet de lancer des bases de données et services en quelques secondes sans installation complexe.

#### Installation

Télécharger Docker Desktop depuis https://www.docker.com/products/docker-desktop

```bash
# Vérification de l'installation
docker --version
# Docker version 24.x.x

docker-compose --version
# Docker Compose version v2.x.x

# Tester Docker
docker run hello-world

# Lancer PostgreSQL avec Docker
docker run -d \
  --name postgres-formation \
  -e POSTGRES_USER=formation \
  -e POSTGRES_PASSWORD=formation123 \
  -e POSTGRES_DB=formation_db \
  -p 5432:5432 \
  postgres:15

# Vérifier que le conteneur tourne
docker ps

# Se connecter à PostgreSQL
docker exec -it postgres-formation psql -U formation -d formation_db
```

#### Fichier docker-compose.yml de Base

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:15
    container_name: formation-postgres
    environment:
      POSTGRES_USER: formation
      POSTGRES_PASSWORD: formation123
      POSTGRES_DB: formation_db
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  pgadmin:
    image: dpage/pgadmin4
    container_name: formation-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@formation.com
      PGADMIN_DEFAULT_PASSWORD: admin123
    ports:
      - "5050:80"
    depends_on:
      - postgres

volumes:
  postgres_data:
```

```bash
# Lancer tous les services
docker-compose up -d

# Arrêter tous les services
docker-compose down

# Accéder à pgAdmin : http://localhost:5050
```

---

## 2. Bases de la Ligne de Commande

### 2.1 Navigation dans le Système de Fichiers

```bash
# Afficher le répertoire courant
pwd
# /home/utilisateur/projets

# Lister les fichiers et dossiers
ls             # Simple
ls -la         # Détaillé avec fichiers cachés
ls -lh         # Avec tailles lisibles (Ko, Mo)

# Se déplacer dans un répertoire
cd /home/utilisateur/projets
cd projets          # Relatif
cd ..               # Remonter d'un niveau
cd ~                # Aller dans le répertoire home
cd -                # Revenir au répertoire précédent

# Créer un répertoire
mkdir mon-projet
mkdir -p src/main/java/com/exemple    # Créer récursivement

# Créer un fichier vide
touch fichier.txt

# Supprimer un fichier
rm fichier.txt
rm -rf dossier/    # Supprimer un dossier et son contenu (ATTENTION !)

# Copier
cp source.txt destination.txt
cp -r dossier/ copie-dossier/

# Déplacer / Renommer
mv ancien.txt nouveau.txt
mv fichier.txt /chemin/vers/destination/

# Afficher le contenu d'un fichier
cat fichier.txt
less fichier.txt    # Navigation avec les flèches, q pour quitter
head -n 10 fichier.txt   # Les 10 premières lignes
tail -n 20 fichier.txt   # Les 20 dernières lignes
tail -f logs.log         # Suivre un fichier en temps réel

# Rechercher du texte dans des fichiers
grep "mot" fichier.txt
grep -r "mot" dossier/    # Récursif
grep -i "mot" fichier.txt # Insensible à la casse

# Trouver des fichiers
find . -name "*.java"
find . -type d -name "target"

# Variables d'environnement
export MA_VARIABLE="valeur"
echo $MA_VARIABLE
env                    # Lister toutes les variables
```

### 2.2 Commandes Utiles en Développement

```bash
# Afficher les processus en cours
ps aux
ps aux | grep java     # Filtrer les processus Java

# Voir les ports utilisés
netstat -tlnp         # Linux
lsof -i :8080         # Trouver ce qui utilise le port 8080

# Tuer un processus
kill 12345            # Par PID
kill -9 12345         # Force kill
pkill -f "java"       # Par nom

# Vérifier la connectivité réseau
ping google.com
curl -I http://localhost:8080/api/health
curl -X POST http://localhost:8080/api/users \
  -H "Content-Type: application/json" \
  -d '{"name":"Alice","email":"alice@example.com"}'

# Compresser / Décompresser
tar -czf archive.tar.gz dossier/
tar -xzf archive.tar.gz
zip -r archive.zip dossier/
unzip archive.zip

# Permissions de fichiers
chmod +x script.sh       # Rendre exécutable
chmod 755 script.sh      # rwxr-xr-x
chown utilisateur:groupe fichier

# Historique des commandes
history
history | grep maven
Ctrl+R                   # Recherche dans l'historique (mode interactif)
```

---

## 3. Introduction à Git

Git est le système de gestion de version incontournable. Il est utilisé dans TOUS les projets professionnels.

### 3.1 Configuration Initiale

```bash
# Configurer votre identité (OBLIGATOIRE avant le premier commit)
git config --global user.name "Prénom Nom"
git config --global user.email "votre.email@exemple.com"

# Configurer l'éditeur par défaut
git config --global core.editor "code --wait"    # VS Code
git config --global core.editor "nano"            # Nano (simple)

# Configurer les fins de ligne (important Windows/Linux)
git config --global core.autocrlf true    # Windows
git config --global core.autocrlf input   # Linux/macOS

# Afficher toute la configuration
git config --list
git config --global --list
```

### 3.2 Les Commandes Git Fondamentales

```bash
# =============================================
# INITIALISATION ET CLONAGE
# =============================================

# Initialiser un nouveau dépôt Git
mkdir mon-projet && cd mon-projet
git init
# Résultat : Initialized empty Git repository in .git/

# Cloner un dépôt existant
git clone https://github.com/utilisateur/mon-repo.git
git clone https://github.com/utilisateur/mon-repo.git mon-dossier

# Ajouter un remote (dépôt distant)
git remote add origin https://github.com/utilisateur/mon-repo.git
git remote -v    # Vérifier les remotes

# =============================================
# CYCLE DE VIE DES FICHIERS
# =============================================

# Voir l'état des fichiers
git status
git status -s    # Format court

# Ajouter des fichiers à la zone de staging
git add fichier.java
git add src/                    # Ajouter un dossier entier
git add *.java                  # Tous les fichiers .java
git add .                       # TOUS les fichiers modifiés (avec précaution !)
git add -p                      # Ajouter interactivement (recommandé)

# Supprimer de la zone de staging
git restore --staged fichier.java
git reset HEAD fichier.java     # Ancienne syntaxe

# Annuler les modifications (non committées)
git restore fichier.java
git checkout -- fichier.java    # Ancienne syntaxe

# =============================================
# COMMITS
# =============================================

# Créer un commit
git commit -m "feat: ajout du service utilisateur"
git commit -m "fix: correction de la validation email"

# Commit avec description longue
git commit -m "feat: ajout du système d'authentification JWT

- Implémentation de JwtTokenProvider
- Ajout des endpoints /auth/login et /auth/register
- Configuration Spring Security
- Tests unitaires pour AuthService"

# Modifier le dernier commit (AVANT push !)
git commit --amend -m "Message corrigé"

# =============================================
# BRANCHES
# =============================================

# Lister les branches
git branch
git branch -a    # Toutes les branches (locales + distantes)

# Créer une nouvelle branche
git branch feature/ajout-utilisateurs
git checkout -b feature/ajout-utilisateurs    # Créer ET se déplacer
git switch -c feature/ajout-utilisateurs      # Syntaxe moderne

# Se déplacer sur une branche
git checkout main
git switch main    # Syntaxe moderne

# Supprimer une branche
git branch -d feature/ajout-utilisateurs     # Fusionnée
git branch -D feature/ajout-utilisateurs     # Forcer

# =============================================
# SYNCHRONISATION
# =============================================

# Récupérer les changements distants (sans fusionner)
git fetch origin

# Récupérer ET fusionner
git pull origin main
git pull --rebase origin main    # Avec rebase (historique plus propre)

# Envoyer les changements
git push origin feature/ajout-utilisateurs
git push -u origin feature/ajout-utilisateurs    # Premier push

# =============================================
# HISTORIQUE
# =============================================

# Voir l'historique des commits
git log
git log --oneline                # Format compact
git log --oneline --graph --all  # Avec graphe des branches
git log --author="Alice"         # Filtrer par auteur
git log --since="2024-01-01"     # Depuis une date

# Voir les changements d'un commit
git show abc1234
git show HEAD        # Dernier commit

# Comparer deux branches ou commits
git diff main feature/ma-branche
git diff HEAD~1 HEAD    # Dernier commit vs avant-dernier
```

### 3.3 Fichier .gitignore

```gitignore
# .gitignore pour projet Java/Spring Boot

# Dossiers de build Maven
target/
*.class

# IDE IntelliJ IDEA
.idea/
*.iml
*.iws
out/

# IDE Eclipse
.eclipse/
.classpath
.project
.settings/

# IDE VS Code
.vscode/
*.code-workspace

# Logs
logs/
*.log
*.log.*

# Variables d'environnement (JAMAIS dans Git !)
.env
.env.local
.env.*.local
application-local.properties
application-secret.properties

# Fichiers de configuration secrets
*-secret.*
*-credentials.*

# OS
.DS_Store        # macOS
Thumbs.db        # Windows
desktop.ini      # Windows
```

---

## 4. Bases HTML/CSS/JavaScript ES6+

### 4.1 HTML5 Fondamental

```html
<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Ma Page</title>
  <link rel="stylesheet" href="styles.css">
</head>
<body>
  <!-- En-tête -->
  <header>
    <nav>
      <ul>
        <li><a href="#accueil">Accueil</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>
    </nav>
  </header>

  <!-- Contenu principal -->
  <main>
    <section id="accueil">
      <h1>Titre Principal</h1>
      <p>Un paragraphe de texte.</p>

      <!-- Formulaire -->
      <form id="monFormulaire">
        <label for="nom">Nom :</label>
        <input type="text" id="nom" name="nom" required>

        <label for="email">Email :</label>
        <input type="email" id="email" name="email" required>

        <button type="submit">Envoyer</button>
      </form>

      <!-- Tableau -->
      <table>
        <thead>
          <tr>
            <th>Nom</th>
            <th>Email</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>Alice</td>
            <td>alice@exemple.com</td>
          </tr>
        </tbody>
      </table>
    </section>
  </main>

  <footer>
    <p>&copy; 2026 Ma Formation</p>
  </footer>

  <script src="app.js"></script>
</body>
</html>
```

### 4.2 CSS Fondamental

```css
/* Variables CSS */
:root {
  --couleur-principale: #2196F3;
  --couleur-texte: #333333;
  --espacement: 16px;
}

/* Reset basique */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* Styles globaux */
body {
  font-family: 'Segoe UI', Arial, sans-serif;
  color: var(--couleur-texte);
  line-height: 1.6;
}

/* Flexbox */
.conteneur {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--espacement);
}

/* Grid */
.grille {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

/* Responsive avec media queries */
@media (max-width: 768px) {
  .grille {
    grid-template-columns: 1fr;
  }

  .conteneur {
    flex-direction: column;
  }
}

/* Classes utilitaires */
.hidden { display: none; }
.visible { display: block; }
.text-center { text-align: center; }
.mt-16 { margin-top: 16px; }
```

### 4.3 JavaScript ES6+ Moderne

#### Variables : let, const, var

```javascript
// var : à éviter (scope fonction, hissage)
var ancienneVariable = "je suis var";

// let : variable réassignable (scope bloc)
let compteur = 0;
compteur = 1;       // OK

// const : constante (ne peut pas être réassignée)
const PI = 3.14159;
// PI = 3.14; // ERREUR !

// Attention : const avec objet - l'objet est mutable
const utilisateur = { nom: "Alice", age: 25 };
utilisateur.age = 26;  // OK ! (modification de propriété)
// utilisateur = {};   // ERREUR ! (réassignation interdite)
```

#### Fonctions Fléchées (Arrow Functions)

```javascript
// Fonction traditionnelle
function addition(a, b) {
  return a + b;
}

// Fonction fléchée - équivalent
const addition = (a, b) => {
  return a + b;
};

// Fonction fléchée - forme concise (une seule expression)
const addition = (a, b) => a + b;

// Un seul paramètre : parenthèses optionnelles
const doubler = n => n * 2;

// Retourner un objet : entourer d'accolades + parenthèses
const creerUtilisateur = (nom, email) => ({ nom, email });

// Exemples pratiques
const nombres = [1, 2, 3, 4, 5];
const doubles = nombres.map(n => n * 2);          // [2, 4, 6, 8, 10]
const pairs   = nombres.filter(n => n % 2 === 0); // [2, 4]
const somme   = nombres.reduce((acc, n) => acc + n, 0); // 15
```

#### Destructuring (Déstructuration)

```javascript
// Destructuring d'objet
const utilisateur = { nom: "Alice", age: 25, email: "alice@exemple.com" };

// Avant ES6
const nom   = utilisateur.nom;
const age   = utilisateur.age;

// Avec destructuring
const { nom, age, email } = utilisateur;
console.log(nom);   // "Alice"
console.log(age);   // 25

// Renommer lors de la déstructuration
const { nom: prenom, age: annees } = utilisateur;
console.log(prenom);  // "Alice"

// Valeurs par défaut
const { nom, ville = "Paris" } = utilisateur;
console.log(ville);   // "Paris" (non défini dans l'objet)

// Destructuring de tableau
const couleurs = ["rouge", "vert", "bleu"];
const [premiere, deuxieme, troisieme] = couleurs;
const [, , derniere] = couleurs;    // Ignorer les premiers éléments

// Swap de variables
let a = 1, b = 2;
[a, b] = [b, a];
console.log(a, b);  // 2 1

// Destructuring dans les paramètres de fonction
function afficherUtilisateur({ nom, age }) {
  console.log(`${nom} a ${age} ans`);
}
afficherUtilisateur(utilisateur);    // "Alice a 25 ans"
```

#### Template Literals (Littéraux de gabarit)

```javascript
const nom = "Alice";
const age = 25;

// Avant ES6 (concaténation)
const message = "Bonjour " + nom + ", vous avez " + age + " ans.";

// Avec template literals (backticks)
const message = `Bonjour ${nom}, vous avez ${age} ans.`;

// Multi-lignes
const html = `
  <div class="carte">
    <h2>${nom}</h2>
    <p>Age : ${age}</p>
    <p>Email : ${utilisateur.email}</p>
  </div>
`;

// Expressions
const prix = 100;
const tva = 0.20;
const total = `Total TTC : ${(prix * (1 + tva)).toFixed(2)}€`;
```

#### Modules ES6

```javascript
// ============ math.js ============
// Exporter des fonctions
export function addition(a, b) { return a + b; }
export function soustraction(a, b) { return a - b; }

// Export par défaut (un seul par fichier)
export default function multiplier(a, b) { return a * b; }

// ============ app.js ============
// Importer des exports nommés
import { addition, soustraction } from './math.js';

// Importer l'export par défaut
import multiplier from './math.js';

// Importer tout sous un alias
import * as Math from './math.js';
Math.addition(2, 3);   // 5

console.log(addition(5, 3));       // 8
console.log(soustraction(10, 4));  // 6
console.log(multiplier(4, 7));     // 28
```

#### Spread et Rest Operators

```javascript
// Spread (...) - Étaler les éléments
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combiné = [...arr1, ...arr2];  // [1, 2, 3, 4, 5, 6]

// Copier un tableau
const copie = [...arr1];  // Copie superficielle

// Copier/merger des objets
const obj1 = { a: 1, b: 2 };
const obj2 = { c: 3, d: 4 };
const fusionné = { ...obj1, ...obj2 };  // { a: 1, b: 2, c: 3, d: 4 }

// Écraser des propriétés
const utilisateurMisAJour = { ...utilisateur, age: 26 };

// Rest (...) dans les paramètres - Capturer le reste
function somme(...nombres) {
  return nombres.reduce((acc, n) => acc + n, 0);
}
somme(1, 2, 3, 4, 5);  // 15

// Dans la déstructuration
const [premier, ...reste] = [1, 2, 3, 4];
console.log(premier);  // 1
console.log(reste);    // [2, 3, 4]
```

#### Promises et Fetch API

```javascript
// Créer une Promise
const maPromesse = new Promise((resolve, reject) => {
  // Simulation d'une opération asynchrone
  setTimeout(() => {
    const succès = true;
    if (succès) {
      resolve("Données chargées !");
    } else {
      reject(new Error("Échec du chargement"));
    }
  }, 2000);
});

// Consommer une Promise avec .then/.catch
maPromesse
  .then(données => {
    console.log("Succès :", données);
  })
  .catch(erreur => {
    console.error("Erreur :", erreur.message);
  })
  .finally(() => {
    console.log("Opération terminée (succès ou échec)");
  });

// Chaîner des Promises
fetch('https://api.exemple.com/utilisateurs')
  .then(response => {
    if (!response.ok) throw new Error('Erreur HTTP : ' + response.status);
    return response.json();
  })
  .then(utilisateurs => {
    console.log("Utilisateurs :", utilisateurs);
    return fetch(`https://api.exemple.com/commandes?userId=${utilisateurs[0].id}`);
  })
  .then(response => response.json())
  .then(commandes => console.log("Commandes :", commandes))
  .catch(erreur => console.error("Erreur :", erreur));

// Promise.all - Exécuter plusieurs promises en parallèle
const [utilisateurs, produits] = await Promise.all([
  fetch('/api/utilisateurs').then(r => r.json()),
  fetch('/api/produits').then(r => r.json())
]);
```

#### Async / Await

```javascript
// Async/await : Syntaxe plus lisible pour les Promises

// Déclaration d'une fonction async
async function chargerUtilisateurs() {
  try {
    // await suspend l'exécution jusqu'à résolution de la Promise
    const response = await fetch('https://api.exemple.com/utilisateurs');

    // Vérifier le statut HTTP
    if (!response.ok) {
      throw new Error(`Erreur HTTP ${response.status}`);
    }

    // Parser le JSON
    const utilisateurs = await response.json();
    console.log("Utilisateurs chargés :", utilisateurs.length);
    return utilisateurs;

  } catch (erreur) {
    console.error("Erreur lors du chargement :", erreur.message);
    throw erreur;    // Propager l'erreur
  } finally {
    console.log("Chargement terminé");
  }
}

// Fonction async fléchée
const creerUtilisateur = async (userData) => {
  const response = await fetch('/api/utilisateurs', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(userData)
  });
  return response.json();
};

// Appel de la fonction async
chargerUtilisateurs()
  .then(utilisateurs => console.log(utilisateurs))
  .catch(err => console.error(err));

// Ou avec await (dans un contexte async)
const utilisateurs = await chargerUtilisateurs();
```

---

## 5. Bases du SQL

### 5.1 Création de Tables (DDL)

```sql
-- Créer une base de données
CREATE DATABASE formation_db;
USE formation_db;

-- Créer une table simple
CREATE TABLE utilisateurs (
    id          BIGINT PRIMARY KEY AUTO_INCREMENT,
    nom         VARCHAR(100) NOT NULL,
    email       VARCHAR(255) NOT NULL UNIQUE,
    age         INT,
    ville       VARCHAR(100) DEFAULT 'Inconnue',
    actif       BOOLEAN DEFAULT TRUE,
    created_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);

-- Créer une table avec clé étrangère
CREATE TABLE commandes (
    id              BIGINT PRIMARY KEY AUTO_INCREMENT,
    utilisateur_id  BIGINT NOT NULL,
    montant         DECIMAL(10, 2) NOT NULL,
    statut          VARCHAR(50) DEFAULT 'EN_ATTENTE',
    date_commande   TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    CONSTRAINT fk_commandes_utilisateurs
        FOREIGN KEY (utilisateur_id) REFERENCES utilisateurs(id)
        ON DELETE CASCADE
);

-- Modifier une table
ALTER TABLE utilisateurs ADD COLUMN telephone VARCHAR(20);
ALTER TABLE utilisateurs DROP COLUMN age;
ALTER TABLE utilisateurs MODIFY COLUMN nom VARCHAR(200) NOT NULL;

-- Supprimer une table
DROP TABLE IF EXISTS commandes;
```

### 5.2 Manipulation des Données (DML)

```sql
-- INSERT : Insérer des données
INSERT INTO utilisateurs (nom, email, ville)
VALUES ('Alice Dupont', 'alice@exemple.com', 'Paris');

INSERT INTO utilisateurs (nom, email, ville) VALUES
    ('Bob Martin', 'bob@exemple.com', 'Lyon'),
    ('Claire Petit', 'claire@exemple.com', 'Marseille'),
    ('David Leroy', 'david@exemple.com', 'Paris'),
    ('Emma Bernard', 'emma@exemple.com', 'Toulouse');

-- SELECT : Lire des données
SELECT * FROM utilisateurs;
SELECT id, nom, email FROM utilisateurs;
SELECT DISTINCT ville FROM utilisateurs;

-- WHERE : Filtrer
SELECT * FROM utilisateurs WHERE ville = 'Paris';
SELECT * FROM utilisateurs WHERE ville IN ('Paris', 'Lyon');
SELECT * FROM utilisateurs WHERE nom LIKE 'A%';       -- Commence par A
SELECT * FROM utilisateurs WHERE nom LIKE '%dupont%'; -- Contient "dupont"
SELECT * FROM utilisateurs WHERE actif = TRUE AND ville = 'Paris';
SELECT * FROM utilisateurs WHERE id BETWEEN 2 AND 4;

-- UPDATE : Mettre à jour
UPDATE utilisateurs SET ville = 'Bordeaux' WHERE id = 3;
UPDATE utilisateurs SET actif = FALSE WHERE ville = 'Toulouse';

-- DELETE : Supprimer
DELETE FROM utilisateurs WHERE id = 5;
DELETE FROM utilisateurs WHERE actif = FALSE;
-- ATTENTION : DELETE sans WHERE supprime TOUT !

-- ORDER BY : Trier
SELECT * FROM utilisateurs ORDER BY nom ASC;
SELECT * FROM utilisateurs ORDER BY created_at DESC;
SELECT * FROM utilisateurs ORDER BY ville ASC, nom ASC;

-- LIMIT : Limiter les résultats
SELECT * FROM utilisateurs LIMIT 10;
SELECT * FROM utilisateurs LIMIT 10 OFFSET 20;    -- Page 3 (20 ignorés)
```

### 5.3 Fonctions d'Agrégation et GROUP BY

```sql
-- Fonctions d'agrégation
SELECT COUNT(*) AS total_utilisateurs FROM utilisateurs;
SELECT COUNT(DISTINCT ville) AS nb_villes FROM utilisateurs;
SELECT SUM(montant) AS total_ventes FROM commandes;
SELECT AVG(montant) AS montant_moyen FROM commandes;
SELECT MIN(montant) AS plus_petite_commande FROM commandes;
SELECT MAX(montant) AS plus_grande_commande FROM commandes;

-- GROUP BY : Regrouper
SELECT ville, COUNT(*) AS nb_utilisateurs
FROM utilisateurs
GROUP BY ville;

SELECT ville, COUNT(*) AS nb_utilisateurs
FROM utilisateurs
GROUP BY ville
ORDER BY nb_utilisateurs DESC;

-- HAVING : Filtrer après GROUP BY
SELECT ville, COUNT(*) AS nb_utilisateurs
FROM utilisateurs
GROUP BY ville
HAVING COUNT(*) >= 2    -- Seulement les villes avec 2+ utilisateurs
ORDER BY nb_utilisateurs DESC;
```

### 5.4 Jointures (JOIN)

```sql
-- INNER JOIN : Lignes correspondantes dans les deux tables
SELECT
    u.nom AS utilisateur,
    u.email,
    c.id AS commande_id,
    c.montant,
    c.statut
FROM utilisateurs u
INNER JOIN commandes c ON u.id = c.utilisateur_id;

-- LEFT JOIN : Tous les utilisateurs, même sans commande
SELECT
    u.nom AS utilisateur,
    COALESCE(COUNT(c.id), 0) AS nb_commandes,
    COALESCE(SUM(c.montant), 0) AS total_dépensé
FROM utilisateurs u
LEFT JOIN commandes c ON u.id = c.utilisateur_id
GROUP BY u.id, u.nom
ORDER BY total_dépensé DESC;

-- Exemple complet avec plusieurs jointures
CREATE TABLE produits (
    id      BIGINT PRIMARY KEY AUTO_INCREMENT,
    nom     VARCHAR(200) NOT NULL,
    prix    DECIMAL(10, 2) NOT NULL
);

CREATE TABLE lignes_commande (
    id          BIGINT PRIMARY KEY AUTO_INCREMENT,
    commande_id BIGINT NOT NULL,
    produit_id  BIGINT NOT NULL,
    quantite    INT NOT NULL,
    FOREIGN KEY (commande_id) REFERENCES commandes(id),
    FOREIGN KEY (produit_id) REFERENCES produits(id)
);

-- Rapport complet
SELECT
    u.nom AS client,
    c.id AS commande,
    p.nom AS produit,
    lc.quantite,
    p.prix,
    (lc.quantite * p.prix) AS sous_total
FROM utilisateurs u
INNER JOIN commandes c ON u.id = c.utilisateur_id
INNER JOIN lignes_commande lc ON c.id = lc.commande_id
INNER JOIN produits p ON lc.produit_id = p.id
WHERE c.statut = 'LIVRÉE'
ORDER BY u.nom, c.id;
```

---

## 6. Exercices Pratiques

### Exercice 1 : Vérification de l'Environnement

**Objectif** : S'assurer que tout est installé et opérationnel.

```bash
# Créer un script de vérification
cat > verification.sh << 'EOF'
#!/bin/bash
echo "=== Vérification de l'environnement ==="
echo ""

# Java
echo -n "Java : "
java -version 2>&1 | head -1

# Maven
echo -n "Maven : "
mvn -version 2>&1 | head -1

# Node.js
echo -n "Node.js : "
node --version

# npm
echo -n "npm : "
npm --version

# Angular CLI
echo -n "Angular CLI : "
ng version 2>&1 | grep "Angular CLI"

# Git
echo -n "Git : "
git --version

# Docker
echo -n "Docker : "
docker --version

echo ""
echo "=== Vérification terminée ==="
EOF
chmod +x verification.sh
./verification.sh
```

### Exercice 2 : Premier Projet Git

**Objectif** : Créer un dépôt Git et faire votre premier commit.

```bash
# 1. Créer un dossier projet
mkdir exercice-git && cd exercice-git

# 2. Initialiser Git
git init

# 3. Créer un fichier .gitignore
echo "*.log" > .gitignore
echo "node_modules/" >> .gitignore
echo "target/" >> .gitignore

# 4. Créer un fichier README
echo "# Mon Premier Projet" > README.md
echo "" >> README.md
echo "Projet créé dans le cadre de la formation fullstack." >> README.md

# 5. Vérifier le statut
git status

# 6. Ajouter les fichiers
git add .gitignore README.md

# 7. Faire le premier commit
git commit -m "docs: initialisation du projet"

# 8. Voir l'historique
git log --oneline

# 9. Créer une branche et y faire des modifications
git checkout -b feature/ajouter-index
echo "<!DOCTYPE html><html><body><h1>Hello World</h1></body></html>" > index.html
git add index.html
git commit -m "feat: ajout de la page index"

# 10. Revenir sur main et fusionner
git checkout main
git merge feature/ajouter-index
git log --oneline --graph
```

### Exercice 3 : JavaScript ES6+

**Objectif** : Pratiquer les fonctionnalités ES6+.

```javascript
// Fichier : exercice-es6.js
// Exécuter avec : node exercice-es6.js

// === Données de départ ===
const etudiants = [
  { id: 1, nom: "Alice", note: 18, matiere: "Java" },
  { id: 2, nom: "Bob", note: 12, matiere: "Angular" },
  { id: 3, nom: "Claire", note: 15, matiere: "Java" },
  { id: 4, nom: "David", note: 9, matiere: "SQL" },
  { id: 5, nom: "Emma", note: 16, matiere: "Angular" },
  { id: 6, nom: "Félix", note: 14, matiere: "Java" }
];

// TODO 1 : Trouver tous les étudiants avec une note >= 15
const excellents = etudiants.filter(e => e.note >= 15);
console.log("Excellents :", excellents.map(e => e.nom)); // ["Alice", "Claire", "Emma"]

// TODO 2 : Calculer la moyenne générale
const moyenne = etudiants.reduce((acc, e) => acc + e.note, 0) / etudiants.length;
console.log(`Moyenne générale : ${moyenne.toFixed(2)}`); // 14.00

// TODO 3 : Grouper les étudiants par matière
const parMatiere = etudiants.reduce((groupes, etudiant) => {
  const matiere = etudiant.matiere;
  if (!groupes[matiere]) groupes[matiere] = [];
  groupes[matiere].push(etudiant.nom);
  return groupes;
}, {});
console.log("Par matière :", parMatiere);

// TODO 4 : Créer un tableau de rapport
const rapports = etudiants.map(({ nom, note, matiere }) => ({
  nom,
  matiere,
  note,
  mention: note >= 16 ? "TB" : note >= 14 ? "B" : note >= 10 ? "P" : "F"
}));
console.log("Rapports :", rapports);

// TODO 5 : Simuler un appel API asynchrone
const chargerEtudiant = (id) => new Promise((resolve, reject) => {
  setTimeout(() => {
    const etudiant = etudiants.find(e => e.id === id);
    etudiant ? resolve(etudiant) : reject(new Error(`Étudiant ${id} non trouvé`));
  }, 100);
});

async function afficherEtudiant(id) {
  try {
    const etudiant = await chargerEtudiant(id);
    console.log(`Étudiant trouvé : ${etudiant.nom} (${etudiant.note}/20)`);
  } catch (err) {
    console.error(err.message);
  }
}

afficherEtudiant(3);   // Étudiant trouvé : Claire (15/20)
afficherEtudiant(99);  // Étudiant 99 non trouvé
```

### Exercice 4 : Requêtes SQL

**Objectif** : Pratiquer les jointures et les agrégations.

```sql
-- Créer la base de données de test
CREATE DATABASE IF NOT EXISTS exercice_sql;
USE exercice_sql;

-- Créer les tables
CREATE TABLE categories (
    id    INT PRIMARY KEY AUTO_INCREMENT,
    libelle VARCHAR(100) NOT NULL
);

CREATE TABLE articles (
    id           INT PRIMARY KEY AUTO_INCREMENT,
    titre        VARCHAR(200) NOT NULL,
    prix         DECIMAL(8,2) NOT NULL,
    stock        INT DEFAULT 0,
    categorie_id INT,
    FOREIGN KEY (categorie_id) REFERENCES categories(id)
);

-- Insérer des données
INSERT INTO categories (libelle) VALUES ('Informatique'), ('Livres'), ('Vêtements');

INSERT INTO articles (titre, prix, stock, categorie_id) VALUES
    ('Clavier mécanique', 89.99, 15, 1),
    ('Souris ergonomique', 49.99, 30, 1),
    ('Écran 27 pouces', 299.99, 8, 1),
    ('Clean Code', 35.00, 20, 2),
    ('Effective Java', 45.00, 12, 2),
    ('T-shirt développeur', 25.00, 50, 3),
    ('Hoodie Java', 45.00, 25, 3);

-- TODO 1 : Lister tous les articles avec leur catégorie
SELECT a.titre, a.prix, c.libelle AS categorie
FROM articles a
INNER JOIN categories c ON a.categorie_id = c.id
ORDER BY c.libelle, a.titre;

-- TODO 2 : Nombre d'articles par catégorie
SELECT c.libelle, COUNT(a.id) AS nb_articles
FROM categories c
LEFT JOIN articles a ON c.id = a.categorie_id
GROUP BY c.id, c.libelle
ORDER BY nb_articles DESC;

-- TODO 3 : Prix moyen par catégorie
SELECT c.libelle, ROUND(AVG(a.prix), 2) AS prix_moyen, SUM(a.stock) AS stock_total
FROM categories c
LEFT JOIN articles a ON c.id = a.categorie_id
GROUP BY c.id, c.libelle
HAVING COUNT(a.id) > 0;

-- TODO 4 : Les articles les plus chers
SELECT titre, prix, stock,
       ROUND(prix * stock, 2) AS valeur_stock
FROM articles
ORDER BY prix DESC
LIMIT 3;

-- TODO 5 : Articles en stock faible (< 15 unités)
SELECT a.titre, a.stock, c.libelle AS categorie
FROM articles a
INNER JOIN categories c ON a.categorie_id = c.id
WHERE a.stock < 15
ORDER BY a.stock ASC;
```

---

## Récapitulatif du Module 00

| Compétence | Statut |
|------------|--------|
| JDK 17 installé et fonctionnel | A vérifier |
| Maven installé | A vérifier |
| Node.js 20 et npm installés | A vérifier |
| Angular CLI installé | A vérifier |
| VS Code configuré avec extensions | A vérifier |
| IntelliJ IDEA installé | A vérifier |
| Docker Desktop fonctionnel | A vérifier |
| Git configuré (user.name, user.email) | A vérifier |
| Premier commit Git réalisé | A vérifier |
| JavaScript ES6+ maîtrisé | A vérifier |
| Requêtes SQL JOIN exécutées | A vérifier |

---

**Module suivant** : [Module 01 - Java 17](../Module_01_Java17/cours.md)
