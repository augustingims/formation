# Module 12 — Projet DevOps : Pipeline CI/CD complet

## Contexte du projet

Vous allez industrialiser le projet **TaskManager Pro** (Spring Boot + Angular) en mettant en place :

1. La containerisation complète avec Docker (multi-stage builds)
2. Un environnement complet avec Docker Compose (backend + frontend + PostgreSQL + Nginx)
3. Un pipeline Jenkins complet avec tous les stages
4. L'analyse de qualité SonarQube intégrée au pipeline
5. Le déploiement automatique sur un environnement staging

---

## Objectifs

- Rédiger des Dockerfiles optimisés (multi-stage, sécurité, performance)
- Orchestrer l'application complète avec Docker Compose
- Écrire un Jenkinsfile déclaratif complet et documenté
- Intégrer SonarQube avec Quality Gate bloquante
- Automatiser le déploiement via SSH

---

## Structure du projet

```
taskmanager-pro/
├── backend/
│   ├── src/
│   │   ├── main/java/com/taskmanager/
│   │   └── test/java/com/taskmanager/
│   ├── Dockerfile
│   ├── pom.xml
│   └── sonar-project.properties
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   └── package.json
├── docker/
│   └── jenkins/
│       └── Dockerfile.jenkins
├── scripts/
│   ├── init.sql
│   ├── deploy.sh
│   └── health-check.sh
├── .env.example
├── .gitignore
├── docker-compose.yml
├── docker-compose.override.yml
├── docker-compose.prod.yml
└── Jenkinsfile
```

---

## Partie 1 : Dockerfiles

### 1.1 Dockerfile Backend Spring Boot

**Fichier : `backend/Dockerfile`**

```dockerfile
# ════════════════════════════════════════════════════════════════════
# STAGE 1 : Build Maven
# Image de base lourde (JDK + Maven) utilisée uniquement pour compiler
# ════════════════════════════════════════════════════════════════════
FROM maven:3.9-eclipse-temurin-17 AS builder

# Définir le répertoire de travail dans le conteneur de build
WORKDIR /build

# ── Optimisation du cache Maven ───────────────────────────────────
# Copier pom.xml en premier. Ce layer est mis en cache et
# réutilisé tant que pom.xml ne change pas.
# → Les dépendances Maven ne sont re-téléchargées que si pom.xml change.
COPY pom.xml .

# Pré-télécharger toutes les dépendances sans compiler
# Le flag -q supprime la verbosité de Maven
RUN mvn dependency:go-offline -q

# ── Compilation ───────────────────────────────────────────────────
# Copier le code source APRÈS les dépendances
# → Ce layer est invalidé à chaque modification du code source,
#    mais le layer des dépendances reste en cache.
COPY src ./src

# Compiler et créer le JAR
# -DskipTests : les tests sont exécutés séparément dans le pipeline
# --no-transfer-progress : réduire la verbosité des logs Maven
RUN mvn package -DskipTests --no-transfer-progress

# ════════════════════════════════════════════════════════════════════
# STAGE 2 : Runtime
# Image finale légère avec JRE uniquement (pas de JDK, pas de Maven)
# L'image finale ne contient aucun outil de build → sécurité renforcée
# ════════════════════════════════════════════════════════════════════
FROM eclipse-temurin:17-jre-alpine AS runtime

# ── Sécurité : utilisateur non-root ───────────────────────────────
# Ne jamais faire tourner une application en root dans un conteneur
# Créer un groupe et un utilisateur système dédiés
RUN addgroup -S appgroup && \
    adduser -S appuser -G appgroup && \
    mkdir -p /app/logs && \
    chown -R appuser:appgroup /app

# Définir le répertoire de travail de l'application
WORKDIR /app

# ── Copie du JAR depuis le stage de build ─────────────────────────
# COPY --from=builder : copier depuis un autre stage
# Seul le JAR final est copié → image finale légère
COPY --from=builder /build/target/*.jar app.jar
RUN chown appuser:appgroup app.jar

# ── Basculer vers l'utilisateur non-root ──────────────────────────
USER appuser

# ── Variables d'environnement configurables ───────────────────────
# Ces valeurs peuvent être surchargées au docker run ou dans docker-compose.yml
ENV SPRING_PROFILES_ACTIVE="production"
ENV JAVA_OPTS="-Xms256m -Xmx512m -XX:+UseG1GC -XX:MaxGCPauseMillis=200"
ENV SERVER_PORT=8080

# ── Port exposé ───────────────────────────────────────────────────
# Documentation du port (ne pas oublier le -p au docker run)
EXPOSE ${SERVER_PORT}

# ── Volume pour les logs ──────────────────────────────────────────
# Les logs sont persistés en dehors du conteneur
VOLUME /app/logs

# ── Health check Docker natif ─────────────────────────────────────
# Docker vérifie automatiquement la santé du conteneur
# --interval : fréquence des vérifications
# --timeout : délai maximum pour la réponse
# --start-period : délai avant la première vérification (démarrage de Spring Boot)
# --retries : nombre d'échecs avant de marquer unhealthy
HEALTHCHECK --interval=30s --timeout=10s --start-period=60s --retries=3 \
  CMD wget -qO- http://localhost:${SERVER_PORT}/actuator/health/readiness || exit 1

# ── Point d'entrée ────────────────────────────────────────────────
# Format exec (tableau) recommandé pour recevoir les signaux correctement
# JAVA_OPTS est interprété par le shell (nécessite sh -c)
ENTRYPOINT ["sh", "-c", "java ${JAVA_OPTS} -jar /app/app.jar"]
```

### 1.2 Dockerfile Frontend Angular

**Fichier : `frontend/Dockerfile`**

```dockerfile
# ════════════════════════════════════════════════════════════════════
# STAGE 1 : Builder Angular
# ════════════════════════════════════════════════════════════════════
FROM node:20-alpine AS angular-builder

# Installer les dépendances système nécessaires pour certains packages npm
RUN apk add --no-cache python3 make g++

WORKDIR /app

# ── Optimisation du cache npm ─────────────────────────────────────
# Copier package.json ET package-lock.json avant le code source
# npm ci utilise package-lock.json pour des installations reproducibles
# Ce layer est mis en cache tant que ces fichiers ne changent pas
COPY package.json package-lock.json ./

# npm ci : installation propre depuis package-lock.json
# Plus strict et plus rapide que npm install en CI/CD
RUN npm ci

# ── Build Angular ─────────────────────────────────────────────────
# Copier tout le reste du code Angular
COPY . .

# Build de production :
# --configuration=production : active les optimisations
#   → Minification du code JavaScript
#   → Tree-shaking (suppression du code non utilisé)
#   → Compilation AOT (Ahead-of-Time)
#   → Hash des fichiers pour le cache-busting
RUN npm run build -- --configuration=production

# ════════════════════════════════════════════════════════════════════
# STAGE 2 : Serveur Nginx (production)
# Image finale ultra-légère pour servir les fichiers statiques
# ════════════════════════════════════════════════════════════════════
FROM nginx:1.25-alpine AS production

# Supprimer la page par défaut de Nginx
RUN rm -rf /usr/share/nginx/html/*

# Copier les fichiers Angular compilés depuis le stage builder
# Adapter "mon-app" au nom de votre projet Angular (outputPath dans angular.json)
COPY --from=angular-builder /app/dist/taskmanager-frontend/browser /usr/share/nginx/html

# Copier la configuration Nginx personnalisée
COPY nginx.conf /etc/nginx/nginx.conf

# Nginx écoute sur le port 80
EXPOSE 80

# Health check : vérifier que Nginx répond
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
  CMD wget -qO- http://localhost:80/ || exit 1

# Démarrer Nginx en foreground (obligatoire pour Docker)
CMD ["nginx", "-g", "daemon off;"]

# ════════════════════════════════════════════════════════════════════
# STAGE alternatif : Développement
# ════════════════════════════════════════════════════════════════════
FROM node:20-alpine AS development

WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .

# Exposer le port du serveur de développement Angular
EXPOSE 4200

# Démarrer le serveur de développement avec hot reload
# --host 0.0.0.0 : accessible depuis l'extérieur du conteneur
CMD ["npm", "run", "start", "--", "--host", "0.0.0.0", "--poll", "2000"]
```

**Fichier : `frontend/nginx.conf`**

```nginx
# nginx.conf — Configuration Nginx pour Angular SPA
events {
    worker_connections 1024;
}

http {
    # Types MIME
    include /etc/nginx/mime.types;
    default_type application/octet-stream;

    # Logs formatés
    log_format main '$remote_addr - $remote_user [$time_local] "$request" '
                    '$status $body_bytes_sent "$http_referer" '
                    '"$http_user_agent" "$http_x_forwarded_for"';
    access_log /var/log/nginx/access.log main;
    error_log /var/log/nginx/error.log warn;

    # Optimisations
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_timeout 65;

    # Compression Gzip
    gzip on;
    gzip_vary on;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/javascript
        application/javascript
        application/json
        application/xml
        image/svg+xml;

    # Headers de sécurité
    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "no-referrer-when-downgrade" always;

    server {
        listen 80;
        server_name _;
        root /usr/share/nginx/html;
        index index.html;

        # ── Routing Angular (SPA) ────────────────────────────────
        # Toute URL inconnue est renvoyée vers index.html
        # Angular gère lui-même le routing côté client
        location / {
            try_files $uri $uri/ /index.html;
        }

        # ── Cache des assets statiques ───────────────────────────
        # Les fichiers avec hash (ex: main.abc123.js) ne changent jamais
        # → Cache agressif d'1 an
        location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }

        # ── Pas de cache pour index.html ─────────────────────────
        # index.html doit toujours être à jour (contient les liens vers les assets hachés)
        location = /index.html {
            add_header Cache-Control "no-store, no-cache, must-revalidate";
            expires 0;
        }

        # ── Proxy vers le backend Spring Boot ────────────────────
        # Les requêtes /api/* sont redirigées vers le backend
        # Le nom "backend" est le nom du service Docker Compose
        location /api/ {
            proxy_pass http://backend:8080/api/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_cache_bypass $http_upgrade;

            # Timeouts
            proxy_connect_timeout 30s;
            proxy_send_timeout 30s;
            proxy_read_timeout 30s;
        }

        # ── Health check endpoint ────────────────────────────────
        location /health {
            access_log off;
            return 200 "healthy\n";
            add_header Content-Type text/plain;
        }
    }
}
```

---

## Partie 2 : Docker Compose complet

**Fichier : `docker-compose.yml`**

```yaml
# docker-compose.yml — Orchestration complète TaskManager Pro
# Version de la syntaxe Compose
version: '3.9'

# ═══════════════════════════════════════════════════════════════════
# VOLUMES — Persistance des données
# Les volumes nommés sont gérés par Docker et survivent aux redémarrages
# ═══════════════════════════════════════════════════════════════════
volumes:
  # Données PostgreSQL — NE JAMAIS SUPPRIMER en production
  postgres-data:
    driver: local
    driver_opts:
      type: none
      o: bind
      device: ./data/postgres   # Optionnel: bind mount pour accès direct

  # Cache Maven (accélère les builds Jenkins)
  maven-cache:
    driver: local

# ═══════════════════════════════════════════════════════════════════
# NETWORKS — Isolation réseau
# ═══════════════════════════════════════════════════════════════════
networks:
  # Réseau frontal : frontend ↔ backend
  frontend-network:
    driver: bridge

  # Réseau base de données : backend ↔ PostgreSQL uniquement
  # internal: true → pas d'accès Internet depuis ce réseau
  backend-network:
    driver: bridge
    internal: true

# ═══════════════════════════════════════════════════════════════════
# SERVICES
# ═══════════════════════════════════════════════════════════════════
services:

  # ── PostgreSQL ─────────────────────────────────────────────────
  postgres:
    image: postgres:16-alpine         # Version précise, pas "latest"
    container_name: taskmanager-db
    restart: unless-stopped           # Redémarrer sauf si arrêt manuel
    environment:
      POSTGRES_DB: ${DB_NAME:-taskmanager}          # Nom de la base
      POSTGRES_USER: ${DB_USER:-taskmanager}        # Utilisateur
      POSTGRES_PASSWORD: ${DB_PASSWORD:?Erreur: DB_PASSWORD requis}  # Mot de passe (obligatoire)
      POSTGRES_INITDB_ARGS: "--encoding=UTF8 --locale=fr_FR.UTF-8"
      TZ: Europe/Paris
    volumes:
      # Persistance des données PostgreSQL
      - postgres-data:/var/lib/postgresql/data
      # Script d'initialisation (exécuté une seule fois à la création)
      - ./scripts/init.sql:/docker-entrypoint-initdb.d/01_init.sql:ro
    networks:
      - backend-network
    healthcheck:
      # Vérifier que PostgreSQL accepte les connexions
      test: ["CMD-SHELL", "pg_isready -U ${DB_USER:-taskmanager} -d ${DB_NAME:-taskmanager}"]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 30s
    # En production, ne PAS exposer le port 5432 sur l'hôte
    # En développement uniquement :
    # ports:
    #   - "5432:5432"

  # ── Backend Spring Boot ────────────────────────────────────────
  backend:
    build:
      context: ./backend             # Répertoire contenant le Dockerfile
      dockerfile: Dockerfile
      target: runtime                # Utiliser le stage "runtime" du multi-stage
      args:
        APP_VERSION: ${APP_VERSION:-1.0.0}
    image: taskmanager/backend:${APP_VERSION:-latest}
    container_name: taskmanager-backend
    restart: unless-stopped
    environment:
      # Profil Spring Boot
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILE:-production}
      # URL de connexion PostgreSQL (utiliser le nom du service Docker comme hôte)
      SPRING_DATASOURCE_URL: jdbc:postgresql://postgres:5432/${DB_NAME:-taskmanager}
      SPRING_DATASOURCE_USERNAME: ${DB_USER:-taskmanager}
      SPRING_DATASOURCE_PASSWORD: ${DB_PASSWORD}
      # Configuration JVM
      JAVA_OPTS: "-Xms256m -Xmx512m -XX:+UseG1GC"
      # Sécurité
      JWT_SECRET: ${JWT_SECRET:?Erreur: JWT_SECRET requis}
      JWT_EXPIRATION: ${JWT_EXPIRATION:-86400000}
      # Configuration Spring Boot Actuator
      MANAGEMENT_ENDPOINTS_WEB_EXPOSURE_INCLUDE: "health,info,metrics"
      # Timezone
      TZ: Europe/Paris
    ports:
      - "${BACKEND_PORT:-8080}:8080"
    depends_on:
      postgres:
        condition: service_healthy   # Attendre PostgreSQL sain
    networks:
      - frontend-network
      - backend-network
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8080/actuator/health/readiness"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 90s              # Spring Boot peut prendre du temps à démarrer
    volumes:
      - ./logs/backend:/app/logs     # Logs persistés sur l'hôte
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "5"

  # ── Frontend Angular + Nginx ───────────────────────────────────
  frontend:
    build:
      context: ./frontend
      dockerfile: Dockerfile
      target: production             # Stage de production (Nginx)
    image: taskmanager/frontend:${APP_VERSION:-latest}
    container_name: taskmanager-frontend
    restart: unless-stopped
    ports:
      - "${FRONTEND_PORT:-80}:80"
    depends_on:
      backend:
        condition: service_healthy   # Attendre que le backend soit prêt
    networks:
      - frontend-network
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./logs/nginx:/var/log/nginx
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:80/health"]
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 15s
    logging:
      driver: "json-file"
      options:
        max-size: "5m"
        max-file: "3"

  # ── PgAdmin (développement uniquement) ────────────────────────
  pgadmin:
    image: dpage/pgadmin4:8
    container_name: taskmanager-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: ${PGADMIN_EMAIL:-admin@taskmanager.com}
      PGADMIN_DEFAULT_PASSWORD: ${PGADMIN_PASSWORD:-admin}
      PGADMIN_CONFIG_SERVER_MODE: "False"
    ports:
      - "5050:80"
    networks:
      - backend-network
    depends_on:
      - postgres
    profiles:
      - tools                        # docker compose --profile tools up -d
```

**Fichier : `docker-compose.override.yml`** (développement local)

```yaml
# docker-compose.override.yml
# Chargé automatiquement par docker-compose up en développement local

version: '3.9'

services:
  postgres:
    ports:
      - "5432:5432"    # Exposer PostgreSQL pour les outils locaux (DBeaver, pgAdmin)

  backend:
    build:
      target: builder  # Utiliser le stage de build pour le développement
    environment:
      SPRING_PROFILES_ACTIVE: dev
      SPRING_DEVTOOLS_RESTART_ENABLED: "true"
      LOGGING_LEVEL_COM_TASKMANAGER: DEBUG
    ports:
      - "5005:5005"    # Port de debug Java (Remote Debug)
    # Surcharger la commande pour activer le debug JVM
    command: ["sh", "-c", "java -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005 ${JAVA_OPTS} -jar /app/app.jar"]

  frontend:
    build:
      target: development   # Utiliser le stage de développement (ng serve)
    command: ["npm", "run", "start", "--", "--host", "0.0.0.0"]
    ports:
      - "4200:4200"    # Port du serveur de développement Angular
    volumes:
      - ./frontend/src:/app/src:delegated   # Live reload du code source
```

**Fichier : `docker-compose.prod.yml`** (production)

```yaml
# docker-compose.prod.yml — Configuration de production
# Utilisation : docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

version: '3.9'

services:
  backend:
    deploy:
      replicas: 2           # Haute disponibilité
      restart_policy:
        condition: on-failure
        max_attempts: 3
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M

  frontend:
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: '0.5'
          memory: 256M
```

---

## Partie 3 : Jenkinsfile complet

**Fichier : `Jenkinsfile`**

```groovy
// ════════════════════════════════════════════════════════════════════
// Jenkinsfile — Pipeline CI/CD TaskManager Pro
// Syntaxe : Declarative Pipeline
// ════════════════════════════════════════════════════════════════════

pipeline {

    // ── Agent ─────────────────────────────────────────────────────
    // Utiliser n'importe quel agent Jenkins disponible
    // Les stages individuels peuvent surcharger avec leur propre agent Docker
    agent any

    // ── Options globales ──────────────────────────────────────────
    options {
        // Ne garder que les 10 dernières exécutions
        buildDiscarder(logRotator(numToKeepStr: '10', artifactNumToKeepStr: '5'))
        // Timeout global : annuler le build si > 60 minutes
        timeout(time: 60, unit: 'MINUTES')
        // Horodater chaque ligne de log
        timestamps()
        // Ne pas exécuter deux builds en parallèle pour la même branche
        disableConcurrentBuilds()
        // Coloriser les logs Jenkins (plugin AnsiColor)
        ansiColor('xterm')
    }

    // ── Variables d'environnement globales ────────────────────────
    environment {
        // Nom de l'application
        APP_NAME = 'taskmanager'
        // Registry Docker (adapter selon votre environnement)
        DOCKER_REGISTRY = 'registry.gitlab.com/mon-groupe/taskmanager'
        // URL SonarQube
        SONAR_HOST_URL = 'http://sonarqube:9000'
        // Version de l'application (depuis le tag Git ou paramètre)
        APP_VERSION = "${params.APP_VERSION ?: env.GIT_TAG_NAME ?: '1.0.0-SNAPSHOT'}"
        // Référence aux credentials Jenkins (configurés dans Jenkins > Credentials)
        // La variable DOCKER_CREDS_USR et DOCKER_CREDS_PSW sont automatiquement créées
        DOCKER_CREDS = credentials('docker-registry-credentials')
        // Token SonarQube
        SONAR_TOKEN = credentials('sonarqube-token')
        // Clé SSH pour le déploiement
        SSH_KEY = credentials('ssh-deploy-key')
    }

    // ── Paramètres de build (déclenchement manuel) ────────────────
    parameters {
        // Choix de l'environnement de déploiement
        choice(
            name: 'DEPLOY_ENV',
            choices: ['none', 'dev', 'staging'],
            description: 'Environnement cible pour le déploiement'
        )
        // Passer les tests (pour les déploiements d'urgence)
        booleanParam(
            name: 'SKIP_TESTS',
            defaultValue: false,
            description: 'Ignorer les tests (déconseillé)'
        )
        // Version manuelle
        string(
            name: 'APP_VERSION',
            defaultValue: '',
            description: 'Version de l\'application (ex: 1.2.0). Vide = auto depuis Git tag'
        )
    }

    // ════════════════════════════════════════════════════════════════
    // STAGES
    // ════════════════════════════════════════════════════════════════
    stages {

        // ── Stage 1 : Checkout ────────────────────────────────────
        stage('Checkout') {
            steps {
                echo "=== Récupération du code source ==="
                // checkout scm utilise la configuration du job Jenkins
                checkout scm

                script {
                    // Extraire les informations Git pour les utiliser dans le pipeline
                    env.GIT_COMMIT_SHORT = sh(
                        returnStdout: true,
                        script: "git rev-parse --short HEAD"
                    ).trim()

                    env.GIT_BRANCH_NAME = env.BRANCH_NAME ?:
                        sh(returnStdout: true, script: "git rev-parse --abbrev-ref HEAD").trim()

                    env.BUILD_TAG = "${APP_VERSION}-${env.GIT_COMMIT_SHORT}"

                    echo "Branche     : ${env.GIT_BRANCH_NAME}"
                    echo "Commit      : ${env.GIT_COMMIT_SHORT}"
                    echo "Tag de build: ${env.BUILD_TAG}"
                }
            }
        }

        // ── Stage 2 : Tests Backend ───────────────────────────────
        stage('Tests Backend') {
            // Ne pas exécuter si SKIP_TESTS est coché
            when {
                not { expression { params.SKIP_TESTS } }
            }
            // Utiliser un agent Docker Maven pour ne pas polluer l'agent principal
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-17'
                    // Monter le cache Maven local pour éviter de re-télécharger à chaque build
                    args '-v maven-cache:/root/.m2 --network host'
                    // Réutiliser l'agent (pas de nouveau conteneur à chaque étape)
                    reuseNode true
                }
            }
            steps {
                echo "=== Exécution des tests backend ==="
                dir('backend') {
                    // Exécuter les tests avec rapport de couverture JaCoCo
                    sh '''
                        mvn test \
                          --no-transfer-progress \
                          -Djacoco.destFile=target/jacoco.exec
                    '''
                }
            }
            post {
                // Toujours publier les résultats, même en cas d'échec
                always {
                    // Rapport JUnit pour Jenkins
                    junit(
                        testResults: 'backend/target/surefire-reports/TEST-*.xml',
                        allowEmptyResults: false
                    )
                    // Rapport de couverture JaCoCo
                    jacoco(
                        execPattern: 'backend/target/jacoco.exec',
                        classPattern: 'backend/target/classes',
                        sourcePattern: 'backend/src/main/java',
                        exclusionPattern: '**/entity/**, **/dto/**, **/config/**'
                    )
                }
                failure {
                    echo "Les tests backend ont échoué. Consulter les rapports ci-dessus."
                }
            }
        }

        // ── Stage 3 : Build Backend ───────────────────────────────
        stage('Build Backend') {
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-17'
                    args '-v maven-cache:/root/.m2 --network host'
                    reuseNode true
                }
            }
            steps {
                echo "=== Build du JAR Spring Boot ==="
                dir('backend') {
                    sh '''
                        mvn package \
                          -DskipTests \
                          --no-transfer-progress \
                          -Dapp.version=${APP_VERSION}
                    '''
                }
                // Archiver le JAR pour référence
                archiveArtifacts(
                    artifacts: 'backend/target/*.jar',
                    fingerprint: true,
                    onlyIfSuccessful: true
                )
            }
        }

        // ── Stage 4 : Analyse SonarQube ───────────────────────────
        stage('Analyse SonarQube') {
            // Exécuter uniquement sur les branches principales
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                    branch pattern: 'release/.*', comparator: 'REGEXP'
                }
            }
            agent {
                docker {
                    image 'maven:3.9-eclipse-temurin-17'
                    args '-v maven-cache:/root/.m2 --network host'
                    reuseNode true
                }
            }
            steps {
                echo "=== Analyse de qualité SonarQube ==="
                dir('backend') {
                    // withSonarQubeEnv injecte SONAR_HOST_URL et SONAR_AUTH_TOKEN
                    withSonarQubeEnv('SonarQube-Server') {
                        sh """
                            mvn sonar:sonar \
                              -Dsonar.projectKey=${APP_NAME}-backend \
                              -Dsonar.projectName="${APP_NAME} Backend" \
                              -Dsonar.projectVersion=${APP_VERSION} \
                              -Dsonar.branch.name=${env.GIT_BRANCH_NAME} \
                              --no-transfer-progress
                        """
                    }
                }
            }
        }

        // ── Stage 5 : Quality Gate SonarQube ─────────────────────
        stage('Quality Gate') {
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                }
            }
            steps {
                echo "=== Vérification de la Quality Gate ==="
                // Attendre le résultat de l'analyse SonarQube (asynchrone)
                timeout(time: 10, unit: 'MINUTES') {
                    // abortPipeline: true → le build ÉCHOUE si la Quality Gate est KO
                    // Cela bloque le déploiement de code de mauvaise qualité
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        // ── Stage 6 : Tests Frontend ──────────────────────────────
        stage('Tests Frontend') {
            when {
                not { expression { params.SKIP_TESTS } }
            }
            agent {
                docker {
                    image 'node:20-alpine'
                    // Chrome Headless nécessite de la mémoire partagée
                    args '--shm-size=2g --network host'
                    reuseNode true
                }
            }
            steps {
                echo "=== Exécution des tests Angular ==="
                dir('frontend') {
                    sh 'npm ci'
                    sh '''
                        npm run test -- \
                          --watch=false \
                          --browsers=ChromeHeadless \
                          --code-coverage \
                          --no-progress
                    '''
                }
            }
            post {
                always {
                    junit 'frontend/coverage/junit.xml'
                    // Publier le rapport de couverture LCOV (plugin Coverage)
                    publishHTML([
                        reportDir: 'frontend/coverage/taskmanager-frontend',
                        reportFiles: 'index.html',
                        reportName: 'Couverture Angular',
                        keepAll: true,
                        allowMissing: true
                    ])
                }
            }
        }

        // ── Stage 7 : Build Frontend ──────────────────────────────
        stage('Build Frontend') {
            agent {
                docker {
                    image 'node:20-alpine'
                    args '--network host'
                    reuseNode true
                }
            }
            steps {
                echo "=== Build Angular de production ==="
                dir('frontend') {
                    sh 'npm ci'
                    sh 'npm run build -- --configuration=production'
                }
                archiveArtifacts(
                    artifacts: 'frontend/dist/**/*',
                    fingerprint: true,
                    onlyIfSuccessful: true
                )
            }
        }

        // ── Stage 8 : Docker Build & Push ─────────────────────────
        stage('Docker Build & Push') {
            // Ne construire les images Docker que pour les branches principales ou les tags
            when {
                anyOf {
                    branch 'main'
                    branch 'develop'
                    tag pattern: "v\\d+\\.\\d+\\.\\d+", comparator: "REGEXP"
                }
            }
            steps {
                echo "=== Construction et publication des images Docker ==="
                script {
                    // Se connecter au registry
                    sh "echo ${DOCKER_CREDS_PSW} | docker login ${DOCKER_REGISTRY} -u ${DOCKER_CREDS_USR} --password-stdin"

                    // Construire et pousser l'image backend
                    sh """
                        docker build \
                          --target runtime \
                          --build-arg APP_VERSION=${BUILD_TAG} \
                          -t ${DOCKER_REGISTRY}/backend:${BUILD_TAG} \
                          -t ${DOCKER_REGISTRY}/backend:latest \
                          ./backend
                    """
                    sh "docker push ${DOCKER_REGISTRY}/backend:${BUILD_TAG}"
                    sh "docker push ${DOCKER_REGISTRY}/backend:latest"

                    // Construire et pousser l'image frontend
                    sh """
                        docker build \
                          --target production \
                          -t ${DOCKER_REGISTRY}/frontend:${BUILD_TAG} \
                          -t ${DOCKER_REGISTRY}/frontend:latest \
                          ./frontend
                    """
                    sh "docker push ${DOCKER_REGISTRY}/frontend:${BUILD_TAG}"
                    sh "docker push ${DOCKER_REGISTRY}/frontend:latest"

                    // Nettoyer les images locales (économiser l'espace disque Jenkins)
                    sh "docker image prune -f"
                }
            }
        }

        // ── Stage 9 : Déploiement ─────────────────────────────────
        stage('Déploiement') {
            when {
                // Déployer uniquement si un environnement est sélectionné
                expression { params.DEPLOY_ENV != 'none' }
            }
            steps {
                echo "=== Déploiement sur ${params.DEPLOY_ENV} ==="
                script {
                    // Choisir le bon hôte selon l'environnement
                    def deployHost = (params.DEPLOY_ENV == 'staging') ?
                        env.STAGING_HOST : env.DEV_HOST

                    def deployPath = "/opt/${APP_NAME}"

                    // Déploiement via SSH
                    sshagent(['ssh-deploy-key']) {
                        sh """
                            ssh -o StrictHostKeyChecking=no \
                                deploy@${deployHost} \
                                '
                                  set -e
                                  echo "=== Déploiement de ${BUILD_TAG} sur ${params.DEPLOY_ENV} ==="
                                  cd ${deployPath}

                                  # Mettre à jour la version dans .env
                                  sed -i "s/APP_VERSION=.*/APP_VERSION=${BUILD_TAG}/" .env

                                  # Télécharger les nouvelles images
                                  docker compose pull backend frontend

                                  # Démarrer les nouveaux conteneurs (rolling update)
                                  docker compose up -d --remove-orphans backend frontend

                                  # Nettoyer les anciennes images
                                  docker system prune -f

                                  echo "=== Déploiement terminé ==="
                                '
                        """

                        // Attendre que l'application soit prête
                        sh """
                            sleep 30
                            curl -f http://${deployHost}/health || \
                              (echo "Health check échoué !" && exit 1)
                        """
                    }
                }
            }
        }

    } // fin stages

    // ════════════════════════════════════════════════════════════════
    // POST — Actions après le pipeline
    // ════════════════════════════════════════════════════════════════
    post {
        // Toujours exécuté, peu importe le résultat
        always {
            echo "=== Fin du pipeline. Statut : ${currentBuild.currentResult} ==="
            // Nettoyer le workspace pour libérer l'espace disque
            cleanWs()
        }

        // Exécuté uniquement si le build a réussi
        success {
            echo "Build réussi !"
            // Notification Slack (optionnel)
            // slackSend(
            //     channel: '#ci-cd',
            //     color: 'good',
            //     message: "✓ *${APP_NAME}* build `${BUILD_TAG}` réussi sur `${env.GIT_BRANCH_NAME}`\n<${BUILD_URL}|Voir le build>"
            // )
        }

        // Exécuté uniquement si le build a échoué
        failure {
            echo "Build échoué !"
            // Notification par email
            // mail(
            //     to: 'equipe@example.com',
            //     subject: "ÉCHEC CI/CD : ${APP_NAME} #${BUILD_NUMBER}",
            //     body: """
            //         Le pipeline CI/CD a échoué.
            //         Branche : ${env.GIT_BRANCH_NAME}
            //         Commit  : ${env.GIT_COMMIT_SHORT}
            //         Voir les détails : ${BUILD_URL}
            //     """
            // )
        }

        // Exécuté si le statut a changé (succès → échec ou échec → succès)
        changed {
            echo "Le statut du build a changé : ${currentBuild.previousBuild?.result} → ${currentBuild.currentResult}"
        }
    }
}
```

---

## Partie 4 : Configuration SonarQube

**Fichier : `backend/sonar-project.properties`**

```properties
# sonar-project.properties — Configuration SonarQube
# Ce fichier est utilisé quand on lance l'analyse sans Maven

# Identification du projet
sonar.projectKey=taskmanager-backend
sonar.projectName=TaskManager Pro - Backend
sonar.projectVersion=1.0.0

# Sources Java
sonar.sources=src/main/java
sonar.tests=src/test/java
sonar.java.source=17
sonar.java.target=17

# Fichiers compilés (nécessaire pour l'analyse des bytecodes)
sonar.java.binaries=target/classes
sonar.java.test.binaries=target/test-classes

# Rapport de couverture JaCoCo
sonar.coverage.jacoco.xmlReportPaths=target/site/jacoco/jacoco.xml

# Exclusions : fichiers non pertinents pour l'analyse de qualité
sonar.exclusions=\
  **/generated/**,\
  **/entity/**,\
  **/dto/**,\
  **/config/**,\
  **/*Application.java,\
  **/migration/**

# Exclusions des tests de couverture (ne pas analyser les fichiers de test eux-mêmes)
sonar.coverage.exclusions=\
  **/entity/**,\
  **/dto/**,\
  **/config/**,\
  **/*Application.java

# Encodage
sonar.sourceEncoding=UTF-8
```

---

## Partie 5 : Scripts utilitaires

**Fichier : `scripts/deploy.sh`**

```bash
#!/bin/bash
# deploy.sh — Script de déploiement sur serveur cible
# Usage : ./deploy.sh <environment> <version>
# Exemple : ./deploy.sh staging 1.2.0-abc1234

set -euo pipefail  # Arrêter en cas d'erreur, variable non définie, ou pipeline échoué

ENVIRONMENT=${1:-staging}
VERSION=${2:-latest}
APP_DIR="/opt/taskmanager"

echo "=== Déploiement de TaskManager v${VERSION} sur ${ENVIRONMENT} ==="

# Vérifier que le répertoire existe
if [ ! -d "$APP_DIR" ]; then
    echo "Erreur : répertoire $APP_DIR introuvable"
    exit 1
fi

cd "$APP_DIR"

# Backup de la version actuelle
echo "--- Sauvegarde de la version actuelle..."
cp .env ".env.backup.$(date +%Y%m%d%H%M%S)"

# Mettre à jour la version
echo "--- Mise à jour de la version à ${VERSION}..."
sed -i "s/APP_VERSION=.*/APP_VERSION=${VERSION}/" .env

# Télécharger les nouvelles images
echo "--- Téléchargement des images Docker..."
docker compose pull backend frontend

# Déploiement rolling update
echo "--- Démarrage des nouveaux conteneurs..."
docker compose up -d --no-deps --remove-orphans backend frontend

# Attendre le démarrage
echo "--- Attente du démarrage (60s)..."
sleep 60

# Health check
echo "--- Vérification de la santé de l'application..."
if curl -sf http://localhost:8080/actuator/health > /dev/null; then
    echo "✓ Backend opérationnel"
else
    echo "✗ Backend non disponible - Rollback en cours..."
    cp .env.backup.* .env
    docker compose up -d --no-deps backend frontend
    exit 1
fi

if curl -sf http://localhost:80/health > /dev/null; then
    echo "✓ Frontend opérationnel"
else
    echo "✗ Frontend non disponible"
    exit 1
fi

# Nettoyage
echo "--- Nettoyage des anciennes images..."
docker system prune -f

echo "=== Déploiement de v${VERSION} terminé avec succès ==="
```

**Fichier : `scripts/init.sql`**

```sql
-- init.sql — Script d'initialisation PostgreSQL
-- Exécuté automatiquement lors du premier démarrage du conteneur PostgreSQL

-- Créer l'extension pour les UUIDs si nécessaire
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Créer un schéma applicatif
CREATE SCHEMA IF NOT EXISTS taskmanager;

-- Configurer le search_path
ALTER DATABASE taskmanager SET search_path TO taskmanager, public;

-- Note : les tables sont créées par Spring Boot / Flyway au démarrage
```

---

## Partie 6 : Exercices pratiques

### Exercice 1 — Dockeriser l'application

1. Créer le `Dockerfile` multi-stage pour le backend Spring Boot
2. Vérifier les optimisations de cache (modifier le code source sans toucher `pom.xml` → le layer des dépendances doit rester en cache)
3. Mesurer la taille de l'image finale avec `docker images`
4. Tester le healthcheck : `docker inspect --format='{{json .State.Health}}' taskmanager-backend`

```bash
# Séquence de test
docker build -t taskmanager/backend:test ./backend
docker run -d -p 8080:8080 --name test-backend taskmanager/backend:test
docker logs -f test-backend
# Attendre le démarrage puis :
curl http://localhost:8080/actuator/health
docker stop test-backend && docker rm test-backend
```

### Exercice 2 — Docker Compose

1. Compléter le `docker-compose.yml` avec tous les services
2. Démarrer l'environnement complet : `docker compose up -d`
3. Vérifier que tous les services sont sains : `docker compose ps`
4. Tester la communication backend ↔ base de données
5. Consulter les logs : `docker compose logs -f backend`

```bash
# Test complet
docker compose up -d
docker compose ps
docker compose logs backend | grep "Started"
curl http://localhost:8080/api/tasks
curl http://localhost:80
docker compose down
```

### Exercice 3 — Jenkinsfile

1. Analyser le Jenkinsfile fourni et identifier chaque stage
2. Configurer Jenkins localement (Docker) avec les plugins requis
3. Créer un job Pipeline et le connecter au dépôt Git
4. Déclencher un build et analyser chaque stage dans Blue Ocean
5. Provoquer un échec de tests et observer l'arrêt du pipeline

### Exercice 4 — SonarQube

1. Démarrer SonarQube : `docker compose -f docker-compose.sonar.yml up -d`
2. Lancer une analyse : `mvn sonar:sonar -Dsonar.token=<token>`
3. Explorer le tableau de bord SonarQube
4. Créer une Quality Gate personnalisée (coverage > 70%)
5. Écrire volontairement du code sale et observer les remontées

---

## Critères d'évaluation

| Critère | Points |
|---------|--------|
| Dockerfile backend : multi-stage, non-root, healthcheck | 20 |
| Dockerfile frontend : multi-stage, Nginx configuré | 15 |
| docker-compose.yml : tous services, healthchecks, networks | 25 |
| Jenkinsfile : tous les stages, gestion post, credentials | 25 |
| SonarQube : analyse intégrée, Quality Gate configurée | 10 |
| Script de déploiement avec rollback | 5 |
| **Total** | **100** |

---

## Ressources

- Docker Documentation : https://docs.docker.com
- Docker Compose Reference : https://docs.docker.com/compose/
- Jenkins Pipeline : https://www.jenkins.io/doc/book/pipeline/
- SonarQube Documentation : https://docs.sonarqube.org
- Spring Boot Docker : https://spring.io/guides/topicals/spring-boot-docker/
- Best Practices Dockerfile : https://docs.docker.com/develop/develop-images/dockerfile_best-practices/
