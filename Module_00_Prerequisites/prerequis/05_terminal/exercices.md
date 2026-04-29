# Exercices — Terminal / Ligne de Commande

> **Prérequis** : Avoir lu [cours.md](./cours.md)
> **Comment tester** : Ouvrez un terminal (Git Bash sur Windows, Terminal sur Mac/Linux)

---

## Exercice 1 — Navigation et Exploration

**Objectif** : Se repérer dans le système de fichiers.

Réalisez les opérations suivantes **uniquement avec des commandes terminal** :

1. Affichez le répertoire dans lequel vous vous trouvez actuellement
2. Listez tous les fichiers et dossiers de votre répertoire personnel (`~`) en format long, y compris les fichiers cachés
3. Naviguez vers le dossier de la formation (`FORMATION/`) et affichez son arborescence avec `ls -R` ou `find . -type f`
4. Affichez le contenu du fichier `README.md` de la formation (utilisez `less` pour naviguer si le fichier est long)
5. Revenez au répertoire précédent

```bash
# Séquence de commandes attendue (à adapter à votre chemin) :
pwd
ls -la ~
cd "/chemin/vers/FORMATION"
ls -R | head -50
less README.md
cd -
```

---

## Exercice 2 — Gestion de Fichiers et Dossiers

**Objectif** : Créer une structure de projet manuellement.

Créez la structure suivante avec uniquement des commandes terminal :

```
exercice-terminal/
├── src/
│   ├── main/
│   │   └── java/
│   └── test/
│       └── java/
├── logs/
├── config/
│   └── application.properties
├── .gitignore
└── README.md
```

Le fichier `.gitignore` doit contenir :
```
target/
*.class
*.log
.env
```

Le fichier `README.md` doit contenir :
```
# Exercice Terminal
Projet créé via la ligne de commande.
```

Le fichier `config/application.properties` doit contenir :
```
server.port=8080
spring.datasource.url=jdbc:postgresql://localhost:5432/demo
```

<details>
<summary>Solution</summary>

```bash
# Créer la structure
mkdir -p exercice-terminal/src/main/java
mkdir -p exercice-terminal/src/test/java
mkdir -p exercice-terminal/logs
mkdir -p exercice-terminal/config

# Créer les fichiers
cat > exercice-terminal/.gitignore << 'EOF'
target/
*.class
*.log
.env
EOF

cat > exercice-terminal/README.md << 'EOF'
# Exercice Terminal
Projet créé via la ligne de commande.
EOF

cat > exercice-terminal/config/application.properties << 'EOF'
server.port=8080
spring.datasource.url=jdbc:postgresql://localhost:5432/demo
EOF

# Vérifier la structure créée
find exercice-terminal/ -type f
ls -la exercice-terminal/
```
</details>

---

## Exercice 3 — Recherche dans des Fichiers

**Objectif** : Maîtriser `grep` et `find`.

Depuis le dossier racine de la formation, répondez à ces questions **avec des commandes terminal** :

1. Combien de fichiers `.md` y a-t-il dans toute la formation ?
2. Dans combien de fichiers trouve-t-on le mot "Angular" ?
3. Dans quel(s) fichier(s) est-il question de "JWT" ?
4. Affichez toutes les lignes contenant "TODO" dans tous les fichiers, avec leur numéro de ligne
5. Trouvez les 5 fichiers `.md` les plus récemment modifiés

<details>
<summary>Solution</summary>

```bash
# Se placer à la racine de la formation
cd "/chemin/vers/FORMATION"

# 1. Nombre de fichiers .md
find . -name "*.md" | wc -l

# 2. Fichiers contenant "Angular"
grep -rl "Angular" . --include="*.md" | wc -l

# 3. Fichiers mentionnant JWT
grep -rl "JWT" . --include="*.md"

# 4. Toutes les lignes avec TODO et numéros
grep -rn "TODO" . --include="*.md"

# 5. Fichiers .md les plus récents
find . -name "*.md" -printf "%T@ %p\n" | sort -rn | head -5 | awk '{print $2}'
# Alternative plus simple :
find . -name "*.md" | xargs ls -lt | head -5
```
</details>

---

## Exercice 4 — Pipes et Traitement de Texte

**Objectif** : Combiner des commandes avec des pipes.

Créez un fichier `donnees.csv` avec ce contenu :

```
nom,ville,age,salaire
Alice,Paris,28,45000
Bob,Lyon,35,52000
Claire,Paris,22,38000
David,Marseille,41,61000
Emma,Lyon,31,49000
Félix,Paris,27,42000
```

Puis répondez aux questions suivantes avec des commandes :

1. Affichez uniquement les noms (colonne 1) sans l'en-tête
2. Comptez combien de personnes habitent à Paris
3. Affichez les lignes triées par salaire décroissant (colonne 4)
4. Calculez... (afficher uniquement les données de Lyon)
5. Affichez le contenu du fichier en remplaçant les virgules par des tabulations

<details>
<summary>Solution</summary>

```bash
# Créer le fichier
cat > donnees.csv << 'EOF'
nom,ville,age,salaire
Alice,Paris,28,45000
Bob,Lyon,35,52000
Claire,Paris,22,38000
David,Marseille,41,61000
Emma,Lyon,31,49000
Félix,Paris,27,42000
EOF

# 1. Noms sans en-tête
tail -n +2 donnees.csv | cut -d',' -f1

# 2. Personnes à Paris
grep ",Paris," donnees.csv | wc -l

# 3. Triés par salaire décroissant
tail -n +2 donnees.csv | sort -t',' -k4 -rn

# 4. Données de Lyon uniquement
grep ",Lyon," donnees.csv

# 5. Virgules → tabulations
cat donnees.csv | tr ',' '\t'
```
</details>

---

## Exercice 5 — Script de Vérification d'Environnement

**Objectif** : Écrire un script Bash utile.

Créez un script `verifier-env.sh` qui vérifie que tous les outils nécessaires à la formation sont installés et affiche un rapport coloré.

Le script doit vérifier : Java, Maven, Node.js, npm, Angular CLI, Git, Docker.

Pour chaque outil :
- Afficher ✓ en vert si installé avec la version
- Afficher ✗ en rouge si non installé

À la fin, afficher un récapitulatif : "X/7 outils installés".

<details>
<summary>Solution</summary>

```bash
#!/bin/bash
# verifier-env.sh — Vérification de l'environnement de développement

# Couleurs ANSI
VERT='\033[0;32m'
ROUGE='\033[0;31m'
JAUNE='\033[1;33m'
RESET='\033[0m'
GRAS='\033[1m'

# Compteurs
INSTALLE=0
TOTAL=0

# Fonction de vérification
verifier() {
    local nom="$1"
    local commande="$2"
    local args="${3:---version}"

    TOTAL=$((TOTAL + 1))

    if command -v "$commande" &> /dev/null; then
        local version
        version=$($commande $args 2>&1 | head -1)
        echo -e "  ${VERT}✓${RESET} ${GRAS}$nom${RESET} : $version"
        INSTALLE=$((INSTALLE + 1))
    else
        echo -e "  ${ROUGE}✗${RESET} ${GRAS}$nom${RESET} : non installé"
    fi
}

echo ""
echo -e "${GRAS}=== Vérification de l'Environnement de Formation ===${RESET}"
echo ""

# Vérifications
verifier "Java"        "java"    "-version"
verifier "Maven"       "mvn"     "-version"
verifier "Node.js"     "node"    "--version"
verifier "npm"         "npm"     "--version"
verifier "Angular CLI" "ng"      "version"
verifier "Git"         "git"     "--version"
verifier "Docker"      "docker"  "--version"

# Récapitulatif
echo ""
echo -e "${GRAS}--- Récapitulatif ---${RESET}"
if [ "$INSTALLE" -eq "$TOTAL" ]; then
    echo -e "${VERT}$INSTALLE/$TOTAL outils installés — Environnement complet !${RESET}"
elif [ "$INSTALLE" -ge $((TOTAL / 2)) ]; then
    echo -e "${JAUNE}$INSTALLE/$TOTAL outils installés — Environnement incomplet.${RESET}"
else
    echo -e "${ROUGE}$INSTALLE/$TOTAL outils installés — Installation requise.${RESET}"
fi
echo ""
```

```bash
# Utilisation
chmod +x verifier-env.sh
./verifier-env.sh
```
</details>

---

## Exercice 6 (Avancé) — Analyse de Logs

**Objectif** : Utiliser des pipes pour analyser des fichiers de logs.

Créez un fichier de logs simulé :

```bash
cat > app.log << 'EOF'
2026-04-27 08:01:23 INFO  Application démarrée sur le port 8080
2026-04-27 08:05:11 INFO  Requête GET /api/users — 200 — 45ms
2026-04-27 08:06:34 ERROR NullPointerException dans UserService.getById()
2026-04-27 08:06:34 ERROR   at com.formation.UserService.getById(UserService.java:42)
2026-04-27 08:07:01 WARN  Tentative de connexion échouée pour admin@exemple.com
2026-04-27 08:08:15 INFO  Requête POST /api/auth/login — 200 — 123ms
2026-04-27 08:10:00 ERROR SocketTimeoutException connexion base de données
2026-04-27 08:10:01 ERROR Reconnexion à la base de données...
2026-04-27 08:10:02 INFO  Connexion base de données rétablie
2026-04-27 08:15:30 WARN  Temps de réponse élevé : 2300ms pour GET /api/reports
2026-04-27 08:20:45 INFO  Requête GET /api/products — 200 — 67ms
2026-04-27 08:25:00 ERROR IllegalArgumentException: email ne peut pas être null
EOF
```

Répondez à ces questions avec des commandes :

1. Combien d'erreurs (ERROR) y a-t-il dans ce fichier de log ?
2. Affichez uniquement les lignes d'erreur avec leur numéro de ligne
3. Combien de requêtes HTTP ont abouti (lignes contenant "200") ?
4. Y a-t-il des avertissements (WARN) ? Lesquels ?
5. Créez un fichier `erreurs.log` contenant uniquement les erreurs triées chronologiquement

<details>
<summary>Solution</summary>

```bash
# 1. Nombre d'erreurs
grep -c "ERROR" app.log

# 2. Lignes d'erreur avec numéros
grep -n "ERROR" app.log

# 3. Requêtes HTTP réussies (200)
grep -c "200" app.log

# 4. Avertissements
grep "WARN" app.log

# 5. Fichier erreurs.log
grep "ERROR" app.log | sort > erreurs.log
cat erreurs.log
```
</details>
