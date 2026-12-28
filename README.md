# TP DevOps : Déploiement et préparation des artifacts avec plusieurs dépôts GitHub

**EMSI Tanger · 5DDSIT · Module DevOps · Pr. KOUISSI Mohamed**
Réalisé par : **Meryem Ait** · Docker Hub : `meryemaitt` · GitHub : `meryem-aittim`

---

## 1. Objectifs

- Construire les artifacts (JAR Maven)
- Créer les images Docker
- Synchroniser les pipelines (Jenkins)
- Déployer l'ensemble de manière cohérente (Docker Compose)

## 2. Architecture : un pipeline par dépôt + registry Docker Hub

```mermaid
flowchart LR
    A[frontend-repo] -->|Jenkins: build + push| H[(Docker Hub)]
    B[backend-repo] -->|Jenkins: mvn verify + build + push| H
    H -->|docker compose pull| C[infra-deploy-repo]
    C -->|docker compose up -d| D[frontend :8081 / backend :8082 / postgres]
```

| Dépôt | Contenu | Image produite |
|---|---|---|
| [backend-repo](https://github.com/meryem-aittim/backend-repo) | Projet Maven (Java), `Dockerfile` multi-stage, `Jenkinsfile` | `meryemaitt/backend` |
| [frontend-repo](https://github.com/meryem-aittim/frontend-repo) | Page HTML + Nginx (reverse-proxy `/api`), `Dockerfile`, `Jenkinsfile` | `meryemaitt/frontend` |
| [infra-deploy-repo](https://github.com/meryem-aittim/infra-deploy-repo) | `docker-compose.yml`, `Jenkinsfile` (pull + `docker compose up -d`) | — |

## 3. Pré-requis

- Compte Docker Hub `meryemaitt` + repositories `backend` et `frontend`
- Access Token Docker Hub enregistré dans Jenkins (credential ID : `dockerhub-creds`)
- Jenkins (conteneur) avec accès au socket Docker :
  ```bash
  docker run -d --name jenkins -u root -p 8080:8080 -p 50000:50000 \
    -v jenkins_home:/var/jenkins_home \
    -v /var/run/docker.sock:/var/run/docker.sock myjenkins
  ```

## 4. Dockerfile (backend Maven, multi-stage)

```dockerfile
# Stage 1 : Build Maven
FROM maven:3.9.6-eclipse-temurin-8 AS build
WORKDIR /app
COPY maven/pom.xml .
RUN mvn -B dependency:go-offline
COPY maven/src ./src
RUN mvn clean verify

# Stage 2 : Runtime
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
RUN useradd -ms /bin/bash appuser
USER appuser
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## 5. Pipeline Jenkins (Build + Push)

Étapes du `Jenkinsfile` backend / frontend :

1. **Build & Security Scan** – compilation Maven + tests (`mvn clean verify`)
2. **Build Docker Image** – `docker build -t meryemaitt/backend:<branche>-<commit> .`
3. **Login Docker Hub** – `withCredentials(dockerhub-creds)` + `docker login --password-stdin`
4. **Push Docker Image** – push du tag versionné + tag `latest` sur `main`/`release`
5. **Trigger Deployment** – `build job: 'infra-deploy'` (synchronisation des pipelines)
6. **post** – nettoyage du workspace (`deleteDir()`)

Le tag est versionné automatiquement : `main-<12 premiers caractères du commit>` (ex. `meryemaitt/backend:main-c27104049e5f`).

## 6. Déploiement (infra-deploy-repo)

```yaml
services:
  frontend:
    image: meryemaitt/frontend:latest
    container_name: frontend
    ports: ["8081:80"]
    depends_on: [backend]
  backend:
    image: meryemaitt/backend:latest
    container_name: backend
    ports: ["8082:8080"]
    depends_on: [db]
  db:
    image: postgres:15-alpine
    container_name: postgres-db
```

Le `Jenkinsfile` d'infra exécute : `docker login` → `docker compose pull` → `docker compose up -d --remove-orphans` → `docker compose ps`.

---

## 7. Résultats (captures d'écran)

### 7.1 Pipeline frontend – SUCCESS
![frontend-pipeline](screenshots/01-frontend-pipeline.png)

### 7.2 Pipeline backend – Build Maven + Docker
![backend-pipeline](screenshots/02-backend-pipeline.png)

### 7.3 Pipeline backend – Push vers Docker Hub
![backend-push](screenshots/03-backend-push.png)

### 7.4 Pipeline infra-deploy – Déploiement global
![infra-deploy](screenshots/04-infra-deploy.png)

### 7.5 Tableau de bord Jenkins – les 3 pipelines au vert
![jenkins-dashboard](screenshots/05-jenkins-dashboard.png)

### 7.6 Application déployée (http://localhost:8081) – Backend CONNECTÉ (UP)
![application](screenshots/06-application.png)

### 7.7 Conteneurs en cours d'exécution (`docker ps`)
```text
NAMES         IMAGE                        STATUS              PORTS
postgres-db   postgres:15-alpine           Up About a minute   5432/tcp
frontend      meryemaitt/frontend:latest   Up 4 minutes        0.0.0.0:8081->80/tcp
backend       meryemaitt/backend:latest    Up 4 minutes        0.0.0.0:8082->8080/tcp
jenkins       myjenkins                    Up About an hour    0.0.0.0:8080->8080/tcp
```

### 7.8 Images versionnées (`docker images meryemaitt/*`)
```text
IMAGE                                   ID             DISK USAGE
meryemaitt/backend:latest               3b1b5ee204be   427MB
meryemaitt/backend:main-c27104049e5f    3b1b5ee204be   427MB
meryemaitt/frontend:latest              53e65badfba4   73.6MB
meryemaitt/frontend:main-a7c4c8d272de   53e65badfba4   73.6MB
```

---

## 8. Problèmes rencontrés et solutions

| Problème | Cause | Solution |
|---|---|---|
| `failed to connect to the docker API at unix:///var/run/docker.sock` | Socket Docker non monté dans le conteneur Jenkins | Relancer Jenkins avec `-v /var/run/docker.sock:/var/run/docker.sock` |
| `fatal: not in a git directory` | Workspace Jenkins corrompu | Suppression du workspace + `git config --global --add safe.directory '*'` |
| `docker push` bloqué / `use of closed network connection` | Grosses couches d'image coupées par le proxy Docker Desktop | Image de base partagée (`eclipse-temurin:17-jre`) déjà présente sur Docker Hub + JAR léger |
| Conflit de port 8080 | Jenkins utilise déjà 8080 | Backend exposé sur `8082` |
| `exec format error` sur postgres | Image corrompue (disque plein) | Passage à `postgres:15-alpine` |

## 9. Conclusion

Chaque dépôt possède son propre pipeline qui produit une image Docker versionnée publiée sur Docker Hub. Le dépôt `infra-deploy-repo` récupère les dernières images (`latest`) et déploie toute la stack de manière cohérente avec `docker compose up -d`.
