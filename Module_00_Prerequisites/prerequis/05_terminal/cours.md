# Module Prérequis 05 — Terminal / Ligne de Commande

> **Durée estimée** : 2 heures | **Shell** : Bash (Linux, macOS, Git Bash sur Windows)

---

## Objectifs

À l'issue de ce module, vous serez capable de :

- Naviguer dans le système de fichiers avec aisance
- Créer, copier, déplacer et supprimer des fichiers et dossiers
- Rechercher des fichiers et du contenu dans des fichiers
- Utiliser les variables d'environnement
- Comprendre et utiliser les pipes et redirections
- Gérer les permissions de fichiers
- Utiliser les raccourcis de productivité

---

## 1. Pourquoi Apprendre le Terminal ?

En développement, vous utiliserez le terminal pour :
- Lancer des serveurs (`npm start`, `mvn spring-boot:run`)
- Gérer le code source avec Git
- Installer des outils (`npm install`, `apt install`)
- Automatiser des tâches répétitives
- Accéder à des serveurs distants (SSH)
- Debugger des problèmes de déploiement

Un développeur à l'aise dans le terminal est **plus rapide** et **plus autonome**.

---

## 2. Naviguer dans le Système de Fichiers

### Commandes de base

```bash
# Afficher le répertoire courant (Print Working Directory)
pwd
# /home/alice/projets

# Lister les fichiers du répertoire courant
ls
ls -l         # Format long (permissions, taille, date)
ls -la        # Inclut les fichiers cachés (commençant par .)
ls -lh        # Tailles lisibles (Ko, Mo au lieu de bytes)
ls -lt        # Trié par date de modification
ls src/       # Lister un autre répertoire sans s'y déplacer

# Se déplacer dans le système de fichiers (Change Directory)
cd /home/alice/projets   # Chemin absolu (depuis la racine)
cd projets               # Chemin relatif (depuis le répertoire courant)
cd ..                    # Remonter d'un niveau
cd ../..                 # Remonter de deux niveaux
cd ~                     # Aller dans le répertoire personnel (~)
cd -                     # Retourner au répertoire précédent (pratique !)

# Afficher l'arborescence d'un répertoire
tree                     # Si tree est installé
find . -type d           # Alternative si tree n'est pas disponible
```

### Chemins absolus vs relatifs

```
Système de fichiers :
/
├── home/
│   └── alice/
│       ├── projets/
│       │   ├── formation/     ← Vous êtes ici
│       │   └── test/
│       └── documents/
└── usr/
    └── bin/

Depuis /home/alice/projets/formation/ :
  Absolu : /home/alice/projets/test/  (commence par /)
  Relatif : ../test/                  (commence par . ou ..)
```

---

## 3. Gestion des Fichiers et Dossiers

### Créer

```bash
# Créer un dossier
mkdir mon-projet
mkdir -p src/main/java/com/exemple    # Créer tous les dossiers intermédiaires
mkdir dossier1 dossier2 dossier3      # Créer plusieurs dossiers à la fois

# Créer un fichier vide
touch fichier.txt
touch src/main/resources/application.properties

# Créer un fichier avec du contenu
echo "Hello World" > fichier.txt          # Créer ou écraser
echo "Nouvelle ligne" >> fichier.txt      # Ajouter à la fin
cat > config.json << 'EOF'
{
  "port": 8080,
  "debug": true
}
EOF
```

### Lire des fichiers

```bash
# Afficher tout le contenu
cat fichier.txt

# Afficher avec numéros de ligne
cat -n fichier.txt

# Naviguer dans un long fichier
less fichier.txt
# Dans less : flèches pour naviguer, q pour quitter, / pour chercher

# Afficher les premières/dernières lignes
head fichier.txt           # 10 premières lignes (défaut)
head -n 20 fichier.txt     # 20 premières lignes
tail fichier.txt           # 10 dernières lignes
tail -n 50 fichier.txt     # 50 dernières lignes

# Suivre un fichier en temps réel (logs)
tail -f logs/app.log
tail -f -n 100 logs/app.log   # 100 dernières lignes puis suivi en temps réel
```

### Copier, Déplacer, Supprimer

```bash
# Copier un fichier
cp source.txt destination.txt
cp fichier.txt /chemin/vers/autre/dossier/

# Copier un dossier entier (récursif)
cp -r mon-dossier/ copie-dossier/
cp -r src/ backup-src/

# Déplacer / Renommer
mv ancien-nom.txt nouveau-nom.txt     # Renommer
mv fichier.txt /chemin/vers/dossier/  # Déplacer
mv dossier/ /nouveau/chemin/          # Déplacer un dossier

# Supprimer un fichier
rm fichier.txt
rm -i fichier.txt    # Demande confirmation avant de supprimer

# Supprimer un dossier vide
rmdir dossier-vide/

# Supprimer un dossier et tout son contenu
rm -r mon-dossier/
rm -rf mon-dossier/    # Force (sans confirmation) — DANGEREUX !

# Règle d'or : toujours vérifier avec ls avant rm -rf !
ls mon-dossier/       # Vérifier ce qui est dans le dossier
rm -rf mon-dossier/   # Seulement si vous êtes sûr
```

---

## 4. Rechercher

### Trouver des fichiers (find)

```bash
# Trouver des fichiers par nom
find . -name "*.java"              # Tous les fichiers .java
find . -name "Application.java"    # Un fichier spécifique
find . -iname "*.java"             # Insensible à la casse

# Trouver des dossiers
find . -type d -name "target"      # Dossier nommé "target"
find . -type f                     # Seulement les fichiers
find . -type d                     # Seulement les dossiers

# Trouver par taille
find . -size +1M                   # Fichiers de plus d'1 Mo
find . -size -100k                 # Fichiers de moins de 100 Ko

# Trouver et exécuter une commande
find . -name "*.class" -delete     # Supprimer tous les .class
find . -name "*.log" -exec ls -lh {} \;  # Afficher les infos de chaque .log

# Combinaison
find . -name "*.java" -path "*/test/*"   # Fichiers Java dans les dossiers test
```

### Rechercher dans des fichiers (grep)

```bash
# Chercher un mot dans un fichier
grep "motDePass" fichier.java

# Chercher dans tous les fichiers d'un dossier (récursif)
grep -r "TODO" src/
grep -r "System.out.println" src/   # Trouver tous les println

# Options utiles de grep
grep -i "password" fichier.java     # Insensible à la casse
grep -n "password" fichier.java     # Afficher les numéros de ligne
grep -l "TODO" src/**/*.java        # Afficher uniquement les noms de fichiers
grep -v "import" fichier.java       # Lignes qui NE contiennent PAS "import"
grep -A 3 "public class" fichier.java  # 3 lignes après chaque correspondance
grep -B 2 "public class" fichier.java  # 2 lignes avant

# Combiner find et grep
grep -r "NullPointerException" logs/
grep -r "ERROR" logs/ | grep "2026-04-27"  # Erreurs d'aujourd'hui
```

---

## 5. Pipes et Redirections

### Redirections

```bash
# > : Rediriger la sortie vers un fichier (écrase)
ls -la > liste-fichiers.txt
echo "Log de démarrage" > app.log

# >> : Ajouter à la fin d'un fichier
echo "Nouvelle entrée de log" >> app.log
date >> app.log

# < : Utiliser un fichier comme entrée
sort < noms.txt
mysql -u root -p mabase < script.sql

# 2> : Rediriger les erreurs
ls dossier-inexistant 2> erreurs.txt
mvn test > sortie.txt 2> erreurs.txt

# &> : Rediriger sortie ET erreurs
./script.sh &> tout.log
```

### Pipes (|)

Un pipe envoie la **sortie d'une commande** comme **entrée de la suivante**.

```bash
# Lister les fichiers et filtrer par mot-clé
ls -la | grep "\.java"

# Compter les lignes contenant "ERROR" dans les logs
grep "ERROR" app.log | wc -l

# Voir les 10 plus gros fichiers
ls -lS | head -10

# Afficher les processus Java et trier par mémoire
ps aux | grep java | sort -k4 -rn

# Pipeline complet : trouver les TODO, les trier et les compter
grep -rn "TODO" src/ | sort | uniq -c | sort -rn | head -20

# Voir les ports utilisés par Java
netstat -tlnp 2>/dev/null | grep java
```

### Commandes utiles avec les pipes

```bash
# wc : compter lignes, mots, caractères
wc -l fichier.txt           # Nombre de lignes
wc -w fichier.txt           # Nombre de mots
cat app.log | grep ERROR | wc -l   # Nombre d'erreurs

# sort : trier
sort noms.txt               # Ordre alphabétique
sort -r noms.txt            # Ordre inverse
sort -n nombres.txt         # Ordre numérique
sort -k2 -t, fichier.csv   # Trier sur la 2ème colonne (séparateur ,)

# uniq : lignes uniques (fonctionne après sort)
sort noms.txt | uniq        # Supprimer les doublons
sort noms.txt | uniq -c     # Compter les occurrences

# cut : extraire des colonnes
cut -d',' -f1,3 fichier.csv     # Colonnes 1 et 3 d'un CSV
cut -d':' -f1 /etc/passwd       # Noms d'utilisateurs

# awk : traitement de texte avancé
awk '{print $1, $3}' fichier.txt    # Afficher colonnes 1 et 3
awk -F',' '{print $2}' data.csv     # Colonne 2 d'un CSV
```

---

## 6. Variables d'Environnement

```bash
# Afficher toutes les variables d'environnement
env
printenv

# Afficher une variable spécifique
echo $PATH
echo $HOME
echo $USER
echo $JAVA_HOME

# Définir une variable (locale à la session)
export MA_VARIABLE="ma valeur"
export PORT=8080
export SPRING_PROFILES_ACTIVE=dev

# Utiliser une variable
echo "Port : $PORT"
java -Dserver.port=$PORT -jar app.jar

# Rendre permanent (dans ~/.bashrc ou ~/.zshrc)
echo 'export JAVA_HOME=/usr/lib/jvm/java-17-openjdk' >> ~/.bashrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.bashrc
source ~/.bashrc    # Recharger le fichier de configuration

# Variables courantes en développement
export DATABASE_URL="jdbc:postgresql://localhost:5432/mabase"
export DATABASE_USER="admin"
export DATABASE_PASSWORD="secret"  # Ne jamais mettre dans le code !

# Afficher le PATH (liste des répertoires où chercher les exécutables)
echo $PATH
# /usr/local/bin:/usr/bin:/bin:/home/alice/.local/bin

# Ajouter un répertoire au PATH
export PATH="$HOME/.local/bin:$PATH"
```

---

## 7. Permissions de Fichiers

```bash
# Voir les permissions
ls -la
# -rwxr-xr-- 1 alice dev 2048 Apr 27 14:30 script.sh
#  ↑↑↑↑↑↑↑↑↑
#  └─ type (- = fichier, d = dossier, l = lien)
#    └─── propriétaire (rwx = read/write/execute)
#       └─── groupe (r-x = read/execute, pas write)
#          └─── autres (r-- = read seulement)

# chmod : modifier les permissions
chmod +x script.sh          # Rendre exécutable
chmod -x script.sh          # Supprimer l'exécution
chmod 644 fichier.txt       # rw-r--r-- (lecture pour tous, écriture propriétaire)
chmod 755 script.sh         # rwxr-xr-x (exécutable par tous)
chmod 700 secret.env        # rwx------ (accès propriétaire uniquement)

# Table des permissions numériques
# 4 = lecture (r), 2 = écriture (w), 1 = exécution (x)
# 7 = 4+2+1 = rwx, 6 = 4+2 = rw-, 5 = 4+1 = r-x, 4 = r--

chmod -R 755 dossier/       # Récursif sur tout un dossier
```

---

## 8. Gestion des Processus

```bash
# Voir les processus en cours
ps aux                          # Tous les processus
ps aux | grep java              # Filtrer les processus Java
ps aux | grep spring            # Filtrer les processus Spring

# htop / top : moniteur de processus interactif
htop   # Si installé (plus agréable que top)
top    # Interface interactive : q pour quitter

# Voir les ports utilisés
netstat -tlnp                   # Linux
ss -tlnp                        # Alternative moderne à netstat
lsof -i :8080                   # Ce qui utilise le port 8080

# Lancer un processus en arrière-plan
./script.sh &
mvn spring-boot:run &

# Voir les processus en arrière-plan
jobs

# Ramener un processus au premier plan
fg %1    # Le processus numéro 1

# Envoyer un signal à un processus
kill 12345           # Arrêt propre (SIGTERM)
kill -9 12345        # Arrêt forcé (SIGKILL)
pkill -f "spring"    # Tuer par nom

# Raccourcis clavier dans le terminal
# Ctrl+C : interrompre le processus en cours
# Ctrl+Z : mettre en pause (puis bg pour relancer en arrière-plan)
# Ctrl+D : fin d'entrée (ferme le shell)
```

---

## 9. Raccourcis de Productivité

```bash
# Navigation dans l'historique
history                          # Voir tout l'historique
history | grep maven             # Chercher dans l'historique
Ctrl+R                           # Recherche interactive dans l'historique

# Réutiliser des commandes
!!                               # Relancer la dernière commande
!mvn                             # Relancer la dernière commande commençant par "mvn"
!42                              # Relancer la commande numéro 42 de l'historique

# Raccourcis de navigation dans la ligne de commande
Ctrl+A                           # Aller au début de la ligne
Ctrl+E                           # Aller à la fin de la ligne
Ctrl+K                           # Supprimer jusqu'à la fin de la ligne
Ctrl+U                           # Supprimer toute la ligne
Ctrl+W                           # Supprimer le mot précédent
Alt+F / Alt+B                    # Avancer/reculer d'un mot

# Complétion automatique (Tab)
ls Mod<Tab>                      # Complète en "Module_00_Prerequisites/"
git che<Tab>                     # Complète en "checkout"
ls M<Tab><Tab>                   # Affiche toutes les possibilités

# Alias : raccourcis personnalisés
alias ll='ls -la'
alias gs='git status'
alias gp='git push'
alias ..='cd ..'
alias ...='cd ../..'

# Rendre les alias permanents dans ~/.bashrc
echo "alias ll='ls -la'" >> ~/.bashrc
source ~/.bashrc
```

---

## 10. Scripts Bash — Automatiser des Tâches

```bash
#!/bin/bash
# Shebang : indique l'interpréteur à utiliser

# Variables
NOM="Formation"
VERSION="1.0"
DATE=$(date +%Y-%m-%d)    # Capture la sortie d'une commande

echo "Démarrage de $NOM v$VERSION — $DATE"

# Condition
if [ -f "pom.xml" ]; then
    echo "Projet Maven détecté"
    mvn clean package -DskipTests
else
    echo "Pas de pom.xml trouvé"
    exit 1    # Quitter avec un code d'erreur
fi

# Boucle sur les fichiers
for fichier in src/**/*.java; do
    echo "Traitement : $fichier"
done

# Exécuter le script
chmod +x mon-script.sh
./mon-script.sh
```

---

## Récapitulatif des Commandes Clés

| Commande | Utilisation |
|----------|------------|
| `pwd` | Afficher le répertoire courant |
| `ls -la` | Lister les fichiers en détail |
| `cd chemin` | Changer de répertoire |
| `mkdir -p` | Créer des dossiers récursivement |
| `cp -r src dst` | Copier récursivement |
| `mv src dst` | Déplacer/renommer |
| `rm -rf dossier` | Supprimer récursivement (DANGER) |
| `cat / less` | Lire un fichier |
| `head/tail -f` | Premières/dernières lignes, suivi en temps réel |
| `grep -rn "mot" .` | Chercher du texte récursivement avec numéros de ligne |
| `find . -name "*.java"` | Trouver des fichiers |
| `cmd1 \| cmd2` | Pipe : sortie de cmd1 → entrée de cmd2 |
| `echo $VAR` | Afficher une variable d'environnement |
| `export VAR=val` | Définir une variable |
| `chmod +x script.sh` | Rendre exécutable |
| `kill -9 PID` | Tuer un processus |
| `Ctrl+R` | Recherche dans l'historique |

---

**Prochaine étape** : [Exercices pratiques](./exercices.md)
