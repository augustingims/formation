# Module 12 — DevOps : Docker, Jenkins, CI/CD, SonarQube

## Objectifs pédagogiques

À l'issue de ce module, l'apprenant sera capable de :

- Comprendre les concepts fondamentaux de Docker et la différence avec les machines virtuelles
- Rédiger des Dockerfiles optimisés pour Spring Boot et Angular
- Orchestrer plusieurs services avec Docker Compose
- Mettre en place un pipeline CI/CD complet avec Jenkins
- Analyser la qualité du code avec SonarQube et configurer des Quality Gates
- Concevoir un pipeline de déploiement multi-environnements
- Appliquer les concepts de Blue/Green deployment et de rollback

---

## 1. Docker — Fondamentaux

### 1.1 Conteneur vs Machine Virtuelle

```
┌─────────────────────────────┐      ┌─────────────────────────────┐
│        Machine Virtuelle     │      │         Docker              │
├──────────┬───────────────────┤      ├──────────┬──────────────────┤
│  App A   │  App B           │      │  App A   │  App B          │
├──────────┴───────────────────┤      ├──────────┴──────────────────┤
│  Guest OS (Ubuntu)           │      │  Docker Engine              │
├─────────────────────────────┤      ├─────────────────────────────┤
│  Hypervisor (VMware, VBox)   │      │  Host OS (Linux/Windows)    │
├─────────────────────────────┤      ├─────────────────────────────┤
│  Infrastructure physique     │      │  Infrastructure physique     │
└─────────────────────────────┘      └─────────────────────────────┘
  Poids : plusieurs GB                Poids : quelques MB
  Démarrage : minutes                 Démarrage : secondes
  Isolation : niveau OS               Isolation : processus
```

| Critère | Machine Virtuelle | Conteneur Docker |
|---------|-------------------|-----------------|
| Isolation | Complète (OS séparé) | Partage du kernel hôte |
| Taille | Plusieurs GB | Quelques MB à quelques centaines MB |
| Démarrage | 30 sec à plusieurs min | < 5 secondes |
| Portabilité | Limitée | Excellente ("Build once, run anywhere") |
| Overhead | Élevé | Faible |
| Cas d'usage | Isolation maximale | Microservices, CI/CD |

### 1.2 Concepts clés Docker

**Image Docker** : Template immuable contenant le code, les dépendances et la configuration. Construite depuis un `Dockerfile`. Stockée dans un registry.

**Container** : Instance en cours d'exécution d'une image. Isolé du système hôte. Éphémère par défaut (les données sont perdues à l'arrêt).

**Registry** : Dépôt d'images. Docker Hub (public), GitHub Container Registry, GitLab Registry (privé).

**Volume** : Mécanisme de persistance des données hors du cycle de vie d'un conteneur.

**Network** : Réseau virtuel permettant la communication entre conteneurs.

**Layer** : Chaque instruction du Dockerfile crée un layer (couche). Docker réutilise les layers en cache → builds rapides.

### 1.3 Installation Docker Desktop

```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg lsb-release
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Ajouter votre utilisateur au groupe docker (évite sudo)
sudo usermod -aG docker $USER
newgrp docker

# Vérifier l'installation
docker --version
docker compose version
```

---

## 2. Dockerfile — Écriture et optimisation

### 2.1 Instructions Dockerfile expliquées

```dockerfile
# FROM — Image de base (layer 0, le plus important)
# Toujours utiliser une version précise, jamais "latest" en production
FROM eclipse-temurin:17-jdk-alpine

# LABEL — Métadonnées de l'image
LABEL maintainer="equipe@example.com"
LABEL version="1.0"
LABEL description="Backend TaskManager Pro"

# ARG — Variable disponible UNIQUEMENT pendant le build
# Non accessible dans le conteneur en runtime
ARG APP_VERSION=1.0.0
ARG JAR_FILE=target/*.jar

# ENV — Variable d'environnement disponible dans le conteneur
# Accessible depuis les processus qui tournent dans le conteneur
ENV SPRING_PROFILES_ACTIVE=production
ENV JAVA_OPTS="-Xms256m -Xmx512m"
ENV APP_PORT=8080

# WORKDIR — Définit le répertoire de travail
# Crée le répertoire s'il n'existe pas
# Toutes les commandes suivantes s'exécutent depuis ce répertoire
WORKDIR /app

# COPY — Copier des fichiers depuis le contexte de build vers l'image
# COPY <source-locale> <destination-image>
COPY ${JAR_FILE} app.jar

# ADD — Similaire à COPY mais peut :
#   - Décompresser les archives .tar
#   - Télécharger des URLs (déconseillé, préférer COPY + RUN curl)
# Préférer COPY dans la plupart des cas
ADD src/ /app/src/

# RUN — Exécuter une commande lors du BUILD de l'image
# Crée un nouveau layer
# Enchaîner les commandes avec && pour réduire le nombre de layers
RUN apt-get update && \
    apt-get install -y --no-install-recommends curl && \
    rm -rf /var/lib/apt/lists/*

# EXPOSE — Documenter le port exposé par le conteneur
# N'ouvre PAS réellement le port (c'est fait avec -p au docker run)
# C'est de la documentation
EXPOSE ${APP_PORT}

# VOLUME — Déclare un point de montage pour les données persistantes
VOLUME /app/logs
VOLUME /app/uploads

# USER — Définir l'utilisateur qui exécute les processus
# BONNE PRATIQUE : ne jamais tourner en root
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# ENTRYPOINT — Commande principale du conteneur
# Toujours exécutée, difficile à surcharger
# Format EXEC (recommandé) vs format SHELL
ENTRYPOINT ["java", "-jar", "/app/app.jar"]

# CMD — Arguments par défaut pour ENTRYPOINT
# Peut être surchargé au docker run
# Si ENTRYPOINT est défini, CMD fournit les arguments
CMD ["--spring.profiles.active=production"]

# Avec seulement CMD (sans ENTRYPOINT) :
# CMD ["java", "-jar", "/app/app.jar"]
```

### 2.2 Impact des layers sur le cache

```dockerfile
# ❌ Mauvaise pratique : un seul COPY invalide tout le cache
FROM eclipse-temurin:17-jdk-alpine
COPY . /app
RUN mvn package

# ✅ Bonne pratique : copier les dépendances séparément
FROM eclipse-temurin:17-jdk-alpine
WORKDIR /app
# 1. Copier seulement pom.xml → invalidé seulement si pom.xml change
COPY pom.xml .
# 2. Télécharger les dépendances (layer mis en cache si pom.xml inchangé)
RUN mvn dependency:go-offline -q
# 3. Copier le code source → invalidé à chaque modification du code
COPY src ./src
# 4. Build (utilise le cache Maven du layer précédent)
RUN mvn package -DskipTests
```

### 2.3 Multi-stage build — Spring Boot optimisé

```dockerfile
# ═══════════════════════════════════════════════════
# STAGE 1 : Build (image lourde avec JDK + Maven)
# ═══════════════════════════════════════════════════
FROM maven:3.9-eclipse-temurin-17 AS builder

WORKDIR /app

# Copier pom.xml en premier → optimisation du cache Maven
COPY pom.xml .
COPY .mvn .mvn
COPY mvnw .

# Télécharger toutes les dépendances sans compiler
# Ce layer est mis en cache tant que pom.xml ne change pas
RUN mvn dependency:go-offline -q

# Copier le code source
COPY src ./src

# Compiler et packager (sans tests pour la CI : tests déjà passés)
RUN mvn package -DskipTests --no-transfer-progress

# ═══════════════════════════════════════════════════
# STAGE 2 : Runtime (image légère JRE uniquement)
# ═══════════════════════════════════════════════════
FROM eclipse-temurin:17-jre-alpine AS runtime

# Créer un utilisateur non-root pour la sécurité
RUN addgroup -S spring && adduser -S spring -G spring

WORKDIR /app

# Copier UNIQUEMENT le JAR depuis le stage de build
# L'image finale ne contient pas Maven, les sources, ni les dépendances de build
COPY --from=builder /app/target/*.jar app.jar

# Changer le propriétaire du fichier
RUN chown spring:spring app.jar

USER spring

# Variables d'environnement configurables
ENV JAVA_OPTS=""
ENV SPRING_PROFILES_ACTIVE="production"

EXPOSE 8080

# Health check Docker natif
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["sh", "-c", "java ${JAVA_OPTS} -jar /app/app.jar"]
```

Comparaison des tailles :
- Image avec JDK complet : ~500 MB
- Image avec JRE Alpine (multi-stage) : ~180 MB

### 2.4 Dockerfile Angular optimisé

```dockerfile
# ═══════════════════════════════════════════════════
# STAGE 1 : Build Angular
# ═══════════════════════════════════════════════════
FROM node:20-alpine AS angular-builder

WORKDIR /app

# Copier package.json et package-lock.json AVANT le code
# → npm ci est mis en cache tant que ces fichiers ne changent pas
COPY package.json package-lock.json ./

# Installer les dépendances avec npm ci (plus strict que npm install)
# --legacy-peer-deps si des conflits de peerDependencies existent
RUN npm ci

# Copier le reste du code source Angular
COPY . .

# Build de production : optimisations, tree-shaking, minification
RUN npm run build -- --configuration=production

# ═══════════════════════════════════════════════════
# STAGE 2 : Serveur Nginx (image ultra légère)
# ═══════════════════════════════════════════════════
FROM nginx:1.25-alpine AS production

# Supprimer la configuration Nginx par défaut
RUN rm -rf /usr/share/nginx/html/*

# Copier les fichiers Angular buildés
COPY --from=angular-builder /app/dist/mon-app/browser /usr/share/nginx/html

# Copier une configuration Nginx personnalisée
COPY nginx.conf /etc/nginx/nginx.conf

EXPOSE 80

# Nginx démarre en foreground (nécessaire pour Docker)
CMD ["nginx", "-g", "daemon off;"]
```

**Configuration Nginx pour Angular (SPA routing) :**

```nginx
# nginx.conf
events {
    worker_connections 1024;
}

http {
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Compression gzip
    gzip on;
    gzip_vary on;
    gzip_types text/plain text/css application/json application/javascript text/xml;

    server {
        listen 80;
        server_name localhost;
        root /usr/share/nginx/html;
        index index.html;

        # Gestion du routing Angular (SPA)
        # Toutes les routes inconnues renvoient vers index.html
        location / {
            try_files $uri $uri/ /index.html;
        }

        # Cache des assets statiques
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff2)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }

        # Proxy vers le backend Spring Boot
        location /api/ {
            proxy_pass http://backend:8080/api/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        }
    }
}
```

---

## 3. Commandes Docker essentielles

### 3.1 Gestion des images

```bash
# Construire une image depuis le Dockerfile du répertoire courant
docker build -t taskmanager-backend:1.0.0 .

# Construire avec un Dockerfile spécifique
docker build -f Dockerfile.prod -t taskmanager-backend:prod .

# Construire avec des arguments
docker build --build-arg APP_VERSION=1.0.0 -t taskmanager-backend:1.0.0 .

# Lister les images locales
docker images
docker image ls

# Supprimer une image
docker rmi taskmanager-backend:1.0.0

# Supprimer les images non utilisées (dangling)
docker image prune

# Supprimer tout ce qui n'est pas utilisé
docker system prune -f

# Télécharger une image depuis Docker Hub
docker pull postgres:16-alpine

# Pousser une image vers un registry
docker tag taskmanager-backend:1.0.0 registry.gitlab.com/groupe/projet/backend:1.0.0
docker push registry.gitlab.com/groupe/projet/backend:1.0.0

# Inspecter une image (layers, metadata)
docker inspect taskmanager-backend:1.0.0

# Voir les layers d'une image
docker history taskmanager-backend:1.0.0
```

### 3.2 Gestion des conteneurs

```bash
# Démarrer un conteneur
docker run -d \                          # -d : détaché (arrière-plan)
  -p 8080:8080 \                         # -p host:container port mapping
  -p 8443:8443 \
  --name backend \                       # Nom du conteneur
  --restart unless-stopped \             # Politique de redémarrage
  -e SPRING_PROFILES_ACTIVE=dev \        # -e : variable d'environnement
  -v /data/logs:/app/logs \              # -v : volume bind mount
  --network taskmanager-net \            # Réseau Docker
  taskmanager-backend:1.0.0             # Image:tag

# Lister les conteneurs en cours d'exécution
docker ps
docker container ls

# Lister TOUS les conteneurs (y compris arrêtés)
docker ps -a

# Voir les logs d'un conteneur
docker logs backend
docker logs -f backend          # -f : follow (temps réel)
docker logs --tail 100 backend  # Dernières 100 lignes

# Exécuter une commande dans un conteneur en cours
docker exec -it backend bash    # Shell interactif
docker exec -it backend sh      # Pour les images Alpine (pas bash)
docker exec backend env         # Voir les variables d'environnement

# Arrêter, démarrer, redémarrer
docker stop backend
docker start backend
docker restart backend

# Supprimer un conteneur
docker rm backend               # Le conteneur doit être arrêté
docker rm -f backend            # Forcer (arrête et supprime)

# Statistiques en temps réel
docker stats
docker stats backend

# Inspecter un conteneur
docker inspect backend

# Copier des fichiers vers/depuis un conteneur
docker cp backend:/app/logs/app.log ./logs/
docker cp ./config.yml backend:/app/config.yml
```

### 3.3 Réseaux Docker

```bash
# Lister les réseaux
docker network ls
# bridge (défaut), host, none

# Créer un réseau personnalisé
docker network create taskmanager-net
docker network create --driver bridge --subnet 172.20.0.0/16 taskmanager-net

# Connecter un conteneur à un réseau
docker network connect taskmanager-net backend

# Inspecter un réseau
docker network inspect taskmanager-net

# Supprimer un réseau
docker network rm taskmanager-net
```

### 3.4 Volumes Docker

```bash
# Créer un volume nommé
docker volume create postgres-data

# Lister les volumes
docker volume ls

# Inspecter un volume
docker volume inspect postgres-data

# Utiliser un volume dans un conteneur
docker run -d \
  -v postgres-data:/var/lib/postgresql/data \
  --name postgres \
  postgres:16-alpine

# Types de montages :
# 1. Volume nommé : -v nom-volume:/chemin/conteneur    (géré par Docker)
# 2. Bind mount :   -v /chemin/hôte:/chemin/conteneur  (dossier hôte)
# 3. tmpfs :        --tmpfs /chemin/conteneur           (en mémoire, temporaire)

# Supprimer les volumes non utilisés
docker volume prune
```

---

## 4. Docker Compose — Orchestration multi-conteneurs

### 4.1 Structure de `docker-compose.yml`

```yaml
# docker-compose.yml — Application complète TaskManager Pro
version: '3.9'  # Version de la syntaxe Docker Compose

# ─── Volumes persistants ──────────────────────────────────────────
volumes:
  postgres-data:
    driver: local
  sonarqube-data:
    driver: local
  sonarqube-extensions:
    driver: local
  maven-cache:
    driver: local

# ─── Réseaux ──────────────────────────────────────────────────────
networks:
  app-network:
    driver: bridge
  db-network:
    driver: bridge
    internal: true  # Réseau interne, non accessible depuis l'extérieur

# ─── Services ─────────────────────────────────────────────────────
services:

  # ── Base de données PostgreSQL ──────────────────────────────────
  postgres:
    image: postgres:16-alpine
    container_name: taskmanager-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME:-taskmanager}
      POSTGRES_USER: ${DB_USER:-taskmanager}
      POSTGRES_PASSWORD: ${DB_PASSWORD:?DB_PASSWORD est requis}
    volumes:
      - postgres-data:/var/lib/postgresql/data
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    ports:
      - "5432:5432"  # Exposer en dev pour pgAdmin local
    networks:
      - db-network
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-taskmanager}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s

  # ── Backend Spring Boot ─────────────────────────────────────────
  backend:
    build:
      context: ./backend         # Chemin vers le Dockerfile
      dockerfile: Dockerfile
      args:
        APP_VERSION: ${APP_VERSION:-1.0.0}
    image: taskmanager/backend:${APP_VERSION:-latest}
    container_name: taskmanager-backend
    restart: unless-stopped
    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILE:-production}
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/${DB_NAME:-taskmanager}
      SPRING_DATASOURCE_USERNAME: ${DB_USER:-taskmanager}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
      JAVA_OPTS: "-Xms256m -Xmx512m -XX:+UseG1GC"
      JWT_SECRET: ${JWT_SECRET:?JWT_SECRET est requis}
    ports:
      - "8080:8080"
    depends_on:
      postgres:
        condition: service_healthy  # Attendre que PostgreSQL soit prêt
    networks:
      - app-network
      - db-network
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    volumes:
      - ./logs/backend:/app/logs
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # ── Frontend Angular (avec Nginx) ───────────────────────────────
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      target: production
    image: taskmanager/frontend:${APP_VERSION:-latest}
    container_name: taskmanager-frontend
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      backend:
        condition: service_healthy
    networks:
      - app-network
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
      - ./logs/nginx:/var/log/nginx

  # ── PgAdmin (optionnel, dev uniquement) ─────────────────────────
  pgadmin:
    image: dpage/pgadmin4:latest
    container_name: taskmanager-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@taskmanager.com
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_PASSWORD:-admin}
    ports:
      - "5050:80"
    networks:
      - db-network
    profiles:
      - dev   # Démarré seulement avec: docker compose --profile dev up
```

### 4.2 Fichier `.env`

```bash
# .env — Variables d'environnement pour docker-compose
# NE JAMAIS COMMITTER CE FICHIER

# Application
APP_VERSION=1.0.0
SPRING_PROFILE=production

# Base de données
DB_NAME=taskmanager
DB_USER=taskmanager
DB_PASSWORD=MotDePasseSecurise123!

# Sécurité
JWT_SECRET=MonSecretJWTTresLongEtComplexePourLaProduction

# PgAdmin
PGADMIN_PASSWORD=adminpwd
```

```bash
# .env.example — Template à committer
APP_VERSION=1.0.0
SPRING_PROFILE=production
DB_NAME=taskmanager
DB_USER=taskmanager
DB_PASSWORD=CHANGE_ME
JWT_SECRET=CHANGE_ME_MIN_32_CHARS
```

### 4.3 Override files

```yaml
# docker-compose.override.yml — Surcharge pour le développement local
# Automatiquement chargé par docker-compose up

services:
  backend:
    build:
      context: ./backend
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DEVTOOLS_RESTART_ENABLED: "true"
    volumes:
      - ./backend/target:/app/target:ro  # Hot reload en dev
    ports:
      - "5005:5005"  # Port de debug Java

  postgres:
    ports:
      - "5432:5432"  # Exposer PostgreSQL en dev

  frontend:
    # En dev, utiliser le serveur ng serve plutôt que Nginx
    build:
      context: ./frontend
      target: development
    command: npm run start
    ports:
      - "4200:4200"
    volumes:
      - ./frontend/src:/app/src  # Live reload Angular
```

### 4.4 Commandes Docker Compose

```bash
# Démarrer tous les services (en arrière-plan)
docker compose up -d

# Démarrer avec rebuild forcé
docker compose up -d --build

# Démarrer un service spécifique
docker compose up -d postgres backend

# Avec un profil
docker compose --profile dev up -d

# Voir les logs de tous les services
docker compose logs -f

# Logs d'un service spécifique
docker compose logs -f backend

# Voir le statut des services
docker compose ps

# Arrêter sans supprimer
docker compose stop

# Arrêter et supprimer les conteneurs
docker compose down

# Arrêter, supprimer conteneurs ET volumes (ATTENTION : perte de données)
docker compose down -v

# Exécuter une commande dans un service
docker compose exec backend bash
docker compose exec postgres psql -U taskmanager

# Redémarrer un service
docker compose restart backend

# Scale un service (plusieurs instances)
docker compose up -d --scale backend=3

# Valider la syntaxe du fichier
docker compose config
```

---

## 5. Jenkins — Pipeline CI/CD

### 5.1 Installation Jenkins avec Docker

```bash
# Créer un réseau Jenkins
docker network create jenkins

# Créer un volume pour les données Jenkins
docker volume create jenkins-data

# Démarrer Jenkins
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  --network jenkins \
  -p 8090:8080 \
  -p 50000:50000 \
  -v jenkins-data:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \  # Pour exécuter Docker depuis Jenkins
  jenkins/jenkins:lts-jdk17

# Récupérer le mot de passe initial
docker exec jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

### 5.2 Plugins essentiels à installer

Après la première connexion (http://localhost:8090) :
- **Git** : Intégration Git
- **Pipeline** : Déclarative Pipeline (inclus)
- **Blue Ocean** : Interface pipeline moderne
- **Maven Integration** : Build Maven
- **Docker Pipeline** : Utilisation de Docker dans les pipelines
- **SonarQube Scanner** : Analyse de code
- **Credentials Binding** : Gestion sécurisée des secrets
- **Timestamper** : Horodatage des logs
- **Build Timeout** : Limite de durée des builds

### 5.3 Structure du Jenkinsfile déclaratif

```groovy
pipeline {

    // ── Agent ─────────────────────────────────────────────────────
    agent any   // Utiliser n'importe quel agent disponible

    // Ou : agent spécifique Docker
    // agent { docker { image 'maven:3.9-eclipse-temurin-17' } }

    // ── Options ───────────────────────────────────────────────────
    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
        disableConcurrentBuilds()
    }

    // ── Outils configurés dans Jenkins ────────────────────────────
    tools {
        maven 'Maven-3.9'       // Nom configuré dans Jenkins > Tools
        jdk 'JDK-17'
        nodejs 'NodeJS-20'
    }

    // ── Variables d'environnement ──────────────────────────────────
    environment {
        APP_NAME = 'taskmanager'
        DOCKER_REGISTRY = 'registry.gitlab.com/groupe/projet'
        SONAR_HOST_URL = 'http://sonarqube:9000'
        // Référence à un credential Jenkins (Username/Password ou Secret)
        DOCKER_CREDENTIALS = credentials('docker-registry-credentials')
        SONAR_TOKEN = credentials('sonarqube-token')
    }

    // ── Paramètres de build ────────────────────────────────────────
    parameters {
        choice(name: 'DEPLOY_ENV', choices: ['dev', 'staging', 'none'], description: 'Environnement de déploiement')
        booleanParam(name: 'SKIP_TESTS', defaultValue: false, description: 'Passer les tests')
        string(name: 'APP_VERSION', defaultValue: '1.0.0', description: 'Version de l\'application')
    }

    // ── Stages ────────────────────────────────────────────────────
    stages {

        stage('Checkout') {
            steps {
                echo "Récupération du code source..."
                checkout scm
                script {
                    env.GIT_COMMIT_SHORT = sh(returnStdout: true, script: "git rev-parse --short HEAD").trim()
                    env.GIT_BRANCH_NAME = env.BRANCH_NAME ?: sh(returnStdout: true, script: "git rev-parse --abbrev-ref HEAD").trim()
                    echo "Branch: ${env.GIT_BRANCH_NAME}, Commit: ${env.GIT_COMMIT_SHORT}"
                }
            }
        }

        stage('Tests Backend') {
            when {
                not { expression { params.SKIP_TESTS } }
            }
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-17'
                    args '-v maven-cache:/root/.m2'
                }
            }
            steps {
                dir('backend') {
                    sh 'mvn test --no-transfer-progress'
                }
            }
            post {
                always {
                    junit 'backend/target/surefire-reports/TEST-*.xml'
                    publishHTML([
                        allowMissing: true,
                        alwaysLinkToLastBuild: false,
                        keepAll: true,
                        reportDir: 'backend/target/site/jacoco',
                        reportFiles: 'index.html',
                        reportName: 'Rapport de couverture JaCoCo'
                    ])
                }
            }
        }

        stage('Build Backend') {
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-17'
                    args '-v maven-cache:/root/.m2'
                }
            }
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests --no-transfer-progress'
                }
                archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
            }
        }

        stage('Analyse SonarQube') {
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-17'
                    args '-v maven-cache:/root/.m2'
                }
            }
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube-Server') {
                        sh """
                            mvn sonar:sonar \
                              -Dsonar.projectKey=${APP_NAME}-backend \
                              -Dsonar.projectName="${APP_NAME} Backend" \
                              -Dsonar.projectVersion=${params.APP_VERSION} \
                              --no-transfer-progress
                        """
                    }
                }
            }
        }

        stage('Quality Gate') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Tests Frontend') {
            when {
                not { expression { params.SKIP_TESTS } }
            }
            agent {
                docker {
                    image 'node:20-alpine'
                    args '--shm-size=2g'  // Chrome headless nécessite de la mémoire partagée
                }
            }
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run test -- --watch=false --browsers=ChromeHeadless --no-progress'
                }
            }
            post {
                always {
                    junit 'frontend/coverage/junit.xml'
                }
            }
        }

        stage('Build Frontend') {
            agent {
                docker { image 'node:20-alpine' }
            }
            steps {
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run build -- --configuration=production'
                }
            }
            post {
                success {
                    archiveArtifacts artifacts: 'frontend/dist/**/*', fingerprint: true
                }
            }
        }

        stage('Docker Build & Push') {
            when {
                anyOf {
                    branch 'main'
                    tag pattern: "v\\d+\\.\\d+\\.\\d+", comparator: "REGEXP"
                }
            }
            steps {
                script {
                    def imageTag = "${params.APP_VERSION}-${env.GIT_COMMIT_SHORT}"

                    docker.withRegistry("https://${DOCKER_REGISTRY}", 'docker-registry-credentials') {

                        // Build et push backend
                        def backendImage = docker.build(
                            "${DOCKER_REGISTRY}/${APP_NAME}-backend:${imageTag}",
                            "./backend"
                        )
                        backendImage.push()
                        backendImage.push('latest')

                        // Build et push frontend
                        def frontendImage = docker.build(
                            "${DOCKER_REGISTRY}/${APP_NAME}-frontend:${imageTag}",
                            "./frontend"
                        )
                        frontendImage.push()
                        frontendImage.push('latest')
                    }
                }
            }
        }

        stage('Déploiement') {
            when {
                expression { params.DEPLOY_ENV != 'none' }
            }
            steps {
                script {
                    def deployHost = params.DEPLOY_ENV == 'staging' ?
                        env.STAGING_HOST : env.DEV_HOST

                    sshagent(['ssh-deploy-key']) {
                        sh """
                            ssh -o StrictHostKeyChecking=no deploy@${deployHost} '
                                cd /opt/${APP_NAME}
                                export APP_VERSION=${params.APP_VERSION}-${env.GIT_COMMIT_SHORT}
                                docker compose pull
                                docker compose up -d --remove-orphans
                                docker system prune -f
                            '
                        """
                    }
                }
            }
        }
    }

    // ── Post-actions ──────────────────────────────────────────────
    post {
        always {
            echo "Pipeline terminé. Statut: ${currentBuild.result}"
            cleanWs()  // Nettoyer le workspace
        }
        success {
            echo "✓ Build réussi !"
            // slackSend color: 'good', message: "✓ ${APP_NAME} build #${BUILD_NUMBER} réussi"
        }
        failure {
            echo "✗ Build échoué"
            // mail to: 'equipe@example.com',
            //      subject: "ÉCHEC build ${APP_NAME} #${BUILD_NUMBER}",
            //      body: "Le build a échoué. Voir: ${BUILD_URL}"
        }
        unstable {
            echo "⚠ Build instable (tests échoués)"
        }
    }
}
```

### 5.4 Webhooks — Déclenchement automatique

**Configuration GitLab → Jenkins :**

1. Dans Jenkins :
   - Installer le plugin "GitLab"
   - Configurer le job : Build Triggers > "Build when a change is pushed to GitLab"
   - Copier l'URL du webhook : `http://jenkins:8090/project/taskmanager`

2. Dans GitLab :
   - Settings > Webhooks > Add new webhook
   - URL : `http://jenkins:8090/project/taskmanager`
   - Secret Token : (token généré dans Jenkins)
   - Trigger : Push events, Merge request events
   - SSL verification : selon votre configuration

### 5.5 Gestion des credentials

```groovy
// Utilisation dans un Jenkinsfile

// Username/Password
withCredentials([usernamePassword(
    credentialsId: 'docker-registry-credentials',
    usernameVariable: 'REGISTRY_USER',
    passwordVariable: 'REGISTRY_PASSWORD'
)]) {
    sh "docker login -u ${REGISTRY_USER} -p ${REGISTRY_PASSWORD} registry.gitlab.com"
}

// Secret text
withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
    sh "mvn sonar:sonar -Dsonar.login=${SONAR_TOKEN}"
}

// Clé SSH
sshagent(['ssh-deploy-key']) {
    sh 'ssh deploy@server "cd /app && docker compose up -d"'
}

// Fichier secret (ex: keystore, certificat)
withCredentials([file(credentialsId: 'app-keystore', variable: 'KEYSTORE_FILE')]) {
    sh "cp ${KEYSTORE_FILE} backend/src/main/resources/keystore.p12"
}
```

---

## 6. SonarQube — Qualité du code

### 6.1 Concepts fondamentaux

| Métrique | Description | Seuil recommandé |
|----------|-------------|-----------------|
| **Coverage** | % de code couvert par les tests | > 80% |
| **Duplications** | % de code dupliqué | < 3% |
| **Code Smells** | Problèmes de maintenabilité | 0 bloquants |
| **Bugs** | Erreurs de logique potentielles | 0 |
| **Vulnerabilities** | Failles de sécurité | 0 |
| **Security Hotspots** | Code à revoir pour la sécurité | Tous reviewés |
| **Technical Debt** | Temps estimé pour corriger | Ratio < 5% |
| **Maintainability Rating** | A à E (A = meilleur) | A |
| **Reliability Rating** | A à E | A |
| **Security Rating** | A à E | A |

### 6.2 Installation SonarQube avec Docker

```bash
# Prérequis système (Elasticsearch)
sysctl -w vm.max_map_count=524288
sysctl -w fs.file-max=131072

# docker-compose pour SonarQube
cat > docker-compose.sonar.yml << 'EOF'
version: '3.9'

services:
  sonarqube:
    image: sonarqube:10-community
    container_name: sonarqube
    restart: unless-stopped
    environment:
      SONAR_JDBC_URL: jdbc:postgresql://sonar-postgres:5432/sonarqube
      SONAR_JDBC_USERNAME: sonar
      SONAR_JDBC_PASSWORD: sonarpassword
    ports:
      - "9000:9000"
    volumes:
      - sonarqube-data:/opt/sonarqube/data
      - sonarqube-extensions:/opt/sonarqube/extensions
      - sonarqube-logs:/opt/sonarqube/logs
    depends_on:
      sonar-postgres:
        condition: service_healthy
    ulimits:
      nofile:
        soft: 65536
        hard: 65536

  sonar-postgres:
    image: postgres:16-alpine
    container_name: sonar-postgres
    environment:
      POSTGRES_DB: sonarqube
      POSTGRES_USER: sonar
      POSTGRES_PASSWORD: sonarpassword
    volumes:
      - sonar-postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U sonar"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  sonarqube-data:
  sonarqube-extensions:
  sonarqube-logs:
  sonar-postgres-data:
EOF

docker compose -f docker-compose.sonar.yml up -d
# Accès : http://localhost:9000 (admin/admin par défaut)
```

### 6.3 Configuration Maven pour SonarQube

```xml
<!-- pom.xml -->
<properties>
    <sonar.projectKey>taskmanager-backend</sonar.projectKey>
    <sonar.projectName>TaskManager Backend</sonar.projectName>
    <sonar.host.url>http://sonarqube:9000</sonar.host.url>
    <sonar.language>java</sonar.language>
    <sonar.sources>src/main/java</sonar.sources>
    <sonar.tests>src/test/java</sonar.tests>
    <sonar.java.binaries>target/classes</sonar.java.binaries>
    <sonar.coverage.jacoco.xmlReportPaths>
        target/site/jacoco/jacoco.xml
    </sonar.coverage.jacoco.xmlReportPaths>
    <sonar.exclusions>
        **/config/**,
        **/dto/**,
        **/entity/**,
        **/*Application.java
    </sonar.exclusions>
</properties>

<build>
    <plugins>
        <!-- JaCoCo pour la couverture de code -->
        <plugin>
            <groupId>org.jacoco</groupId>
            <artifactId>jacoco-maven-plugin</artifactId>
            <version>0.8.11</version>
            <executions>
                <execution>
                    <goals>
                        <goal>prepare-agent</goal>
                    </goals>
                </execution>
                <execution>
                    <id>report</id>
                    <phase>test</phase>
                    <goals>
                        <goal>report</goal>
                    </goals>
                </execution>
            </executions>
        </plugin>
    </plugins>
</build>
```

### 6.4 `sonar-project.properties`

```properties
# sonar-project.properties (pour les projets sans Maven/Gradle)
sonar.projectKey=taskmanager
sonar.projectName=TaskManager Pro
sonar.projectVersion=1.0.0

# Sources
sonar.sources=backend/src/main/java,frontend/src
sonar.tests=backend/src/test/java,frontend/src

# Exclusions (ne pas analyser)
sonar.exclusions=\
  **/node_modules/**,\
  **/dist/**,\
  **/target/**,\
  **/*.spec.ts,\
  **/generated/**

# Couverture
sonar.java.coveragePlugin=jacoco
sonar.coverage.jacoco.xmlReportPaths=backend/target/site/jacoco/jacoco.xml

# TypeScript
sonar.typescript.lcov.reportPaths=frontend/coverage/lcov.info
```

### 6.5 Quality Gates

Une Quality Gate est un ensemble de conditions que le code doit satisfaire pour être considéré comme "prêt pour la production".

**Quality Gate par défaut (Sonar Way) :**

```
Conditions sur le nouveau code :
  ✓ Coverage >= 80%
  ✓ Duplicated Lines <= 3%
  ✓ Maintainability Rating = A
  ✓ Reliability Rating = A
  ✓ Security Rating = A
  ✓ Security Hotspots Reviewed = 100%
```

**Configurer une Quality Gate personnalisée :**

1. Administration > Quality Gates > Create
2. Ajouter des conditions :
   - `Coverage on New Code` is less than `80`
   - `Bugs` is greater than `0`
   - `Vulnerabilities` is greater than `0`
3. Associer au projet : Project Settings > Quality Gate

### 6.6 Intégration dans Jenkins

```groovy
// Dans le Jenkinsfile
stage('SonarQube Analysis') {
    steps {
        withSonarQubeEnv('SonarQube-Server') {
            // withSonarQubeEnv injecte automatiquement SONAR_HOST_URL et SONAR_AUTH_TOKEN
            sh 'mvn sonar:sonar -Dsonar.projectVersion=${APP_VERSION}'
        }
    }
}

stage('Quality Gate') {
    steps {
        // Attendre le résultat de l'analyse (SonarQube analyse de manière asynchrone)
        timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
            // abortPipeline: true → le build échoue si la Quality Gate ne passe pas
        }
    }
}
```

Configuration dans Jenkins :
- Manage Jenkins > System > SonarQube servers
- Nom : `SonarQube-Server`
- URL : `http://sonarqube:9000`
- Token : (créé dans SonarQube > My Account > Security > Generate Token)

### 6.7 SAST — Détection de vulnérabilités

SonarQube détecte automatiquement plusieurs catégories de vulnérabilités :

```java
// ❌ SQL Injection détectée par SonarQube
public User findUser(String username) {
    String query = "SELECT * FROM users WHERE username = '" + username + "'";
    return entityManager.createNativeQuery(query, User.class).getSingleResult();
}

// ✅ Correction avec paramètres liés
public User findUser(String username) {
    return entityManager.createQuery(
        "SELECT u FROM User u WHERE u.username = :username", User.class)
        .setParameter("username", username)
        .getSingleResult();
}
```

```java
// ❌ Mot de passe en dur (Hard-coded credentials)
String password = "MonMotDePasse123";

// ✅ Utiliser les variables d'environnement
String password = System.getenv("DB_PASSWORD");
```

---

## 7. Pipeline CI/CD complet — Schéma et stratégies

### 7.1 Schéma du pipeline complet

```
Code Push / MR
      │
      ▼
┌─────────────────────────────────────────────────────────────────┐
│                        PIPELINE CI/CD                           │
│                                                                 │
│  ┌──────────┐  ┌────────────┐  ┌──────────┐  ┌─────────────┐  │
│  │ 1.Build  │→ │ 2.Tests    │→ │ 3.Quality│→ │ 4.Package   │  │
│  │ Compile  │  │ Unit/Integ │  │ SonarQube│  │ Docker Build│  │
│  └──────────┘  └────────────┘  └──────────┘  └─────────────┘  │
│                                                       │         │
│                                              ┌────────▼──────┐ │
│                                              │ 5.Push Image  │ │
│                                              │ Registry      │ │
│                                              └────────┬──────┘ │
└───────────────────────────────────────────────────────┼────────┘
                                                        │
                    ┌───────────────────────────────────┤
                    │                                   │
                    ▼                                   ▼
            ┌──────────────┐                   ┌──────────────┐
            │ 6.Deploy DEV │                   │ 6.Deploy STG │
            │ (auto sur    │                   │ (auto sur    │
            │  develop)    │                   │  main)       │
            └──────────────┘                   └──────┬───────┘
                                                      │
                                              Approbation manuelle
                                                      │
                                                      ▼
                                              ┌──────────────┐
                                              │ 7.Deploy PROD│
                                              │ (manuel)     │
                                              └──────────────┘
```

### 7.2 Environnements

| Environnement | Branche | Déclenchement | Données |
|---------------|---------|---------------|---------|
| **DEV** | `develop` | Automatique | Données de test |
| **STAGING** | `main` | Automatique | Copie production masquée |
| **PRODUCTION** | Tag `v*` | Manuel (approbation) | Données réelles |

### 7.3 Blue/Green Deployment

Le déploiement Blue/Green permet de déployer sans interruption de service :

```
        ┌─────────────┐
        │ Load Balancer│
        └──────┬──────┘
               │ 100% trafic
               ▼
        ┌─────────────┐         ┌─────────────┐
        │  BLUE (v1)  │         │  GREEN (v2) │  (idle)
        │  ACTIVE     │         │  En attente │
        └─────────────┘         └─────────────┘

Étapes du déploiement :
1. Déployer v2 sur GREEN (pendant que BLUE sert le trafic)
2. Tester GREEN (smoke tests, health checks)
3. Basculer le Load Balancer vers GREEN : 100% trafic → GREEN
4. BLUE devient idle (disponible pour rollback immédiat)
5. Après validation : BLUE devient le prochain GREEN
```

```bash
# Exemple avec Docker Compose (simplifié)
# Démarrer le service green
APP_COLOR=green docker compose up -d backend

# Vérifier la santé
docker compose exec backend-green wget -qO- http://localhost:8080/actuator/health

# Basculer le proxy (nginx upstream)
sed -i 's/backend-blue/backend-green/g' nginx/nginx.conf
docker compose exec nginx nginx -s reload

# Arrêter le blue
docker compose stop backend-blue
```

### 7.4 Stratégie de rollback

```bash
# Option 1 : Rollback Docker (revenir à la version précédente)
# Le tag de l'image précédente est connu (ex: 1.0.0-abc123)
export APP_VERSION=1.0.0-abc123
docker compose up -d backend frontend

# Option 2 : Rollback Git
git revert HEAD           # Créer un commit qui annule le dernier
git push origin main      # Déclenche le pipeline → redéploiement automatique

# Option 3 : Rollback Blue/Green (le plus rapide)
# Basculer immédiatement le LB vers l'environnement Blue (ancienne version)
```

### 7.5 Health checks et readiness probes

**Spring Boot Actuator :**

```xml
<!-- pom.xml -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
# application.yml
management:
  endpoints:
    web:
      exposure:
        include: health,info,metrics,prometheus
  endpoint:
    health:
      show-details: always
      probes:
        enabled: true  # Active /actuator/health/liveness et /actuator/health/readiness
  health:
    livenessState:
      enabled: true
    readinessState:
      enabled: true
```

```yaml
# docker-compose.yml healthcheck
healthcheck:
  test: ["CMD", "wget", "-qO-", "http://localhost:8080/actuator/health/readiness"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 60s
```

---

## 8. Récapitulatif des commandes essentielles

```bash
# Docker
docker build -t app:tag .           # Construire une image
docker run -d -p 8080:8080 app:tag  # Démarrer un conteneur
docker ps                           # Lister les conteneurs
docker logs -f container            # Voir les logs
docker exec -it container bash      # Shell dans le conteneur
docker system prune -f              # Nettoyer

# Docker Compose
docker compose up -d                # Démarrer
docker compose down                 # Arrêter et supprimer
docker compose logs -f service      # Logs
docker compose exec service bash    # Shell
docker compose ps                   # Statut

# SonarQube (Maven)
mvn sonar:sonar \
  -Dsonar.host.url=http://localhost:9000 \
  -Dsonar.login=<token>

# Jenkins CLI
java -jar jenkins-cli.jar -s http://localhost:8090 build taskmanager-pipeline
```
