# Mini-Projet DevOps — Industrialisation d'un Annuaire de Contacts (Docker & GitHub Actions)

**Université Oran 1 - Ahmed Ben Bella**  
**FSEA - Département Informatique | M1 SI — Matière DevOps**  
**Année universitaire : 2026–2027**

---

## 1. Membres de l'équipe

* **CHAIBDRA Djawed** (`@djawedch`)
* **LAIDI Mohammed** (`@LaidiMohammed`)
* **DAIRA Islem** (`@dairaislem06-netizen`)

---

## 2. Lien vers le dépôt GitHub

* **Dépôt GitHub :** [https://github.com/LaidiMohammed/DevOps_Project_2026-2027](https://github.com/LaidiMohammed/DevOps_Project_2026-2027)
* **Image Docker (GHCR) :** `ghcr.io/laidimohammed/devops_project_2026-2027:latest`

---

## 3. Présentation du projet et architecture CI/CD

Ce projet consiste à industrialiser le cycle de vie d'une application web développée en **Python (Flask)** permettant de gérer un annuaire de contacts (`id`, `nom`, `prenom`, `telephone`, `email`) avec persistance des données dans un fichier `contacts.csv`.

À chaque `push` sur la branche principale `main`, le pipeline **GitHub Actions** (`.github/workflows/ci-cd.yml`) exécute automatiquement trois étapes séquentielles :

1. **Build :** Construction de l'image Docker de l'application et publication (`push`) sur **GitHub Container Registry (GHCR)** avec les tags `:latest` et `:${{ github.sha }}`.
2. **Test :** Installation des dépendances Python (`requirements.txt`) et exécution de la suite de tests automatisés avec `pytest -v`.
3. **Deploy :** Récupération (`pull`) de l'image depuis GHCR, création d'un répertoire persistant pour `contacts.csv`, lancement du conteneur `annuaire-contacts` sur le port `5000` avec montage de volume (`-v`), et vérification automatique de la disponibilité de l'application via `curl http://localhost:5000/`.

---

## 4. Captures d'écran du Pipeline CI/CD et du Registre GHCR

### 4.1 Vue d'ensemble du Pipeline CI/CD (Build, Test, Deploy en vert)
![Vue d'ensemble du Pipeline CI/CD](screenshots/01-ci-cd-pipeline-overview.png)

### 4.2 Étape Build & Push vers GitHub Container Registry (GHCR)
![Détails du job Build](screenshots/02-job-build-push-ghcr.png)

![Résumé Docker Build et tags GHCR](screenshots/03-docker-build-summary.png)

### 4.3 Étape Test (Exécution de Pytest)
![Détails du job Test](screenshots/04-job-test-pytest.png)

### 4.4 Étape Deploy (Conteneur avec volume persistant & Health Check port 5000)
![Détails du job Deploy](screenshots/05-job-deploy-verify.png)

### 4.5 Image publiée dans GitHub Container Registry (GHCR)
![Package publié sur GHCR](screenshots/06-ghcr-published-package.png)

---

## 5. Difficultés rencontrées et solutions apportées

### Difficulté 1 : Restrictions de push sur la branche `main` pour les collaborateurs
* **Problème rencontré :** Après avoir été invité en tant que collaborateur sur le dépôt `LaidiMohammed/DevOps_Project_2026-2027`, les règles de protection de branche bloquaient le `push` direct vers la branche `main`, empêchant le déclenchement du pipeline CI/CD.
* **Solution apportée :** Le propriétaire du dépôt (`LaidiMohammed`) a désactivé les restrictions de push sur la branche `main` dans les paramètres du dépôt (**Settings → Branches**), permettant à tous les membres de l'équipe de pousser leurs commits et de déclencher le workflow automatiquement.

---

### Difficulté 2 : Échec de la première version du pipeline CI/CD (Buildx, noms en majuscules, montage de volume et visibilité GHCR)
* **Problème rencontré :** La première version du fichier `.github/workflows/ci-cd.yml` présentait plusieurs problèmes lors de l'exécution :
  1. **Configuration Buildx / Pull :** L'ajout manuel de `docker/setup-buildx-action@v3` et la résolution de la variable d'environnement `IMAGE_NAME` avant sa conversion en minuscules provoquaient des erreurs lors du `build` et du `docker pull`.
  2. **Persistance du fichier `contacts.csv` :** Monter directement un fichier unique (`-v ".../contacts.csv:/app/contacts.csv"`) sans passer par un répertoire dédié ni la variable d'environnement `CSV_FILE` posait des problèmes de synchronisation et d'initialisation du fichier CSV dans le conteneur.
  3. **Visibilité du package GHCR :** Le package généré sur GHCR étant privé par défaut sous le compte du propriétaire, les collaborateurs ne pouvaient pas le consulter directement dans l'onglet **Packages**.
* **Solution apportée :**
  1. **Normalisation propre de l'image :** Calcul explicite du nom de l'image en minuscules dans chaque job (`build` et `deploy`) via `tr '[:upper:]' '[:lower:]'` et simplification de l'étape `docker/build-push-action@v6`.
  2. **Montage d'un répertoire persistant :** Création d'un dossier dédié (`$DATA_DIR`) monté sur `/app/data` avec passage explicite de `-e CSV_FILE=/app/data/contacts.csv` au démarrage du conteneur.
  3. **Activation de la visibilité du package :** Le propriétaire du dépôt a rendu le package `devops_project_2026-2027` public et lié au dépôt dans **Package settings**, permettant à toute l'équipe (et à l'enseignante) de vérifier la publication de l'image.

---

## 6. Exécution locale avec Docker

Pour tester l'application localement avec persistance des données dans le fichier `contacts.csv` :

### Sur Linux / macOS (Bash)

```
# 1. Construire l'image Docker localement
docker build -t devops-project-image:local .

# 2. Lancer le conteneur en montant le fichier contacts.csv en volume
docker run -d --name devops-project-container -p 5000:5000 \
  -v ~/DevOps-Project/contacts.csv:/app/contacts.csv \
  devops-project-image:local

# 3. Accéder à l'application sur http://localhost:5000

# 4. Arrêter et supprimer le conteneur
docker stop devops-project-container
docker rm devops-project-container
```

### Sur Windows (PowerShell)

```
# 1. Construire l'image Docker localement
docker build -t devops-project-image:local .

# 2. Lancer le conteneur en montant le fichier contacts.csv en volume
docker run -d --name devops-project-container -p 5000:5000 -v "${PWD}\contacts.csv:/app/contacts.csv" devops-project-image:local

# 3. Accéder à l'application sur http://localhost:5000

# 4. Arrêter et supprimer le conteneur
docker stop devops-project-container
docker rm devops-project-container
```
### Avec Docker Compose

```
# Construire et lancer le conteneur en arrière-plan
docker compose up -d --build

# Arrêter et supprimer le conteneur
docker compose down
```
