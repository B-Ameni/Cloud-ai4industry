# Cloud AI4Industry — Environnement de développement Docker

## 1. Présentation du projet

Ce projet consiste à mettre en place un environnement de développement dédié à l'intelligence artificielle et au Machine Learning à l'aide de Docker et Docker Compose.

L'objectif est de fournir un environnement reproductible, modulaire et facile à déployer, permettant de développer, exécuter et suivre des expérimentations en intelligence artificielle.

L'environnement repose sur trois services Docker indépendants :
- **JupyterLab** : développement et exécution de notebooks Python.
- **TensorBoard** : visualisation des métriques et des logs d'entraînement.
- **Worker** : exécution indépendante de scripts et de traitements Python.

VS Code est utilisé comme éditeur local et se connecte au conteneur de développement grâce à l'extension Dev Containers.

## 2. Architecture du projet

### Architecture générale

```text
                    MACHINE HÔTE
                         |
                  VS Code (local)
                         |
                   Dev Containers
                         |
                 Docker Compose
                         |
          +--------------+--------------+
          |              |              |
          v              v              v
      +--------+    +------------+   +--------+
      |  DEV   |    | TENSORBOARD|   | WORKER |
      |        |    |            |   |        |
      |Jupyter |    | Visualisation   |Python  |
      | Python |    | des logs   |   | scripts|
      +--------+    +------------+   +--------+
          |              |              |
          +--------------+--------------+
                         |
                  Dossier partagé
                    ./code
```

Les trois services utilisent une image Docker commune construite à partir du Dockerfile principal.

Chaque service possède son propre conteneur, sa propre commande de démarrage et son propre rôle. Le dossier `./code` est monté dans les trois conteneurs afin de partager les notebooks, scripts et fichiers de résultats.

### 2.1 Service DEV — JupyterLab

**Rôle :** environnement principal de développement.

Ce service permet de :
- Créer et exécuter des notebooks Jupyter.
- Développer des applications Python.
- Préparer et analyser des jeux de données.
- Développer et tester des modèles de Machine Learning et Deep Learning.

**Port :** `8888`

Interface : http://localhost:8888

### 2.2 Service TensorBoard

**Rôle :** visualisation et suivi des expérimentations IA.

TensorBoard permet de suivre les performances des modèles pendant leur entraînement.

Il permet notamment de visualiser :
- La fonction de perte (Loss).
- Les métriques de validation.
- L'évolution de l'accuracy et de la MAE.
- Les histogrammes et distributions des paramètres du modèle.

Le service lit les fichiers de logs générés par les programmes Python dans le dossier `/workspace/runs`.

**Port :** `6006`

Interface : http://localhost:6006

### 2.3 Service Worker

**Rôle :** environnement d'exécution indépendant.

Le Worker permet d'exécuter des scripts Python et des traitements en dehors de la session interactive Jupyter.

Il peut notamment être utilisé pour :
- Exécuter des scripts d'entraînement.
- Lancer des traitements de données.
- Effectuer des expérimentations indépendantes des notebooks.

Le conteneur reste actif en arrière-plan et attend les commandes d'exécution.

Exemple :

```bash
docker compose exec worker python /workspace/train.py
```

## 3. Organisation des fichiers

```text
Cloud-ai4industry/
│
├── .devcontainer/
│   └── devcontainer.json
│
├── code/
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

| Fichier / dossier | Description |
|---|---|
| `Dockerfile` | Construction de l'image Docker commune |
| `docker-compose.yml` | Définition et orchestration des trois services |
| `requirements.txt` | Dépendances Python |
| `.devcontainer/` | Configuration de connexion de VS Code |
| `code/` | Code |

## 4. Prérequis

Avant de démarrer le projet, les outils suivants doivent être installés :

- Docker Engine
- Docker Compose v2
- Visual Studio Code
- Extension VS Code Dev Containers

Vérification des installations :

```bash
docker --version
docker compose version
```

## 5. Installation et démarrage

### 5.1 Récupération du projet

```bash
git clone https://github.com/B-Ameni/Cloud-ai4industry.git
cd Cloud-ai4industry
```

### 5.2 Construction et démarrage

```bash
docker compose up -d --build
```

Cette commande :
1. Construit l'image à partir du Dockerfile.
2. Crée les trois conteneurs.
3. Démarre les services en arrière-plan.

### 5.3 Vérification

```bash
docker compose ps
```

Pour consulter les logs :

```bash
docker compose logs -f dev
docker compose logs -f tensorboard
docker compose logs -f worker
```

## 6. Accès aux services

| Service | Adresse |
|---|---|
| JupyterLab | http://localhost:8888 |
| TensorBoard | http://localhost:6006 |

Le token Jupyter, s'il est activé, peut être récupéré avec :

```bash
docker compose logs dev
```

## 7. Utilisation de VS Code

Le projet utilise VS Code comme éditeur installé sur la machine hôte.

Pour se connecter à l'environnement Docker :

1. Installer l'extension Dev Containers.
2. Executer la commande code . qui va ouvrir VScode et lancer les conteneurs.
3. Accepter la proposition « Reopen in Container » ou « Do you want to open in container? ».
4. VS Code se connecte au service `dev`.

Le code développé dans le dossier partagé est accessible dans l'environnement Docker.


## 8. Test de TensorBoard

Pour tester le fonctionnement de TensorBoard, il suffit de générer des logs d'entraînement à partir d'un notebook ou d'un script Python.

TensorBoard les lit depuis le dossier partagé.

L'interface est accessible à l'adresse :

http://localhost:6006

## 9. Utilisation du Worker

Pour accéder au conteneur Worker :

```bash
docker compose exec worker bash
```

Pour exécuter un script Python :

```bash
python /workspace/src/train.py
```

Pour quitter le conteneur :

```bash
exit
```

## 10. Commandes Docker utiles

| Commande | Fonction |
|---|---|
| `docker compose up -d` | Démarrer les services |
| `docker compose up -d --build` | Reconstruire l'image et démarrer |
| `docker compose ps` | Afficher l'état des conteneurs |
| `docker compose logs -f` | Afficher les logs |
| `docker compose stop` | Arrêter les services |
| `docker compose start` | Redémarrer les services arrêtés |
| `docker compose down` | Arrêter et supprimer les conteneurs et le réseau |
| `docker compose exec worker bash` | Accéder au Worker |

## 11. Reproductibilité

L'utilisation de Docker et Docker Compose permet de standardiser l'environnement d'exécution.

Un nouvel utilisateur peut récupérer le dépôt, construire l'image et démarrer les services avec :

```bash
git clone https://github.com/B-Ameni/Cloud-ai4industry.git
cd Cloud-ai4industry
docker compose up -d --build
```

Les dépendances Python sont définies dans `requirements.txt` et installées lors de la construction de l'image.

Le code est conservé dans le dossier partagé `code/`, indépendamment du cycle de vie des conteneurs.

## 12. Conclusion

Cette architecture sépare les responsabilités entre trois services complémentaires :

- JupyterLab pour le développement interactif.
- TensorBoard pour le suivi des expérimentations.
- Worker pour l'exécution indépendante des scripts.

Cette séparation permet de disposer d'un environnement modulaire, évolutif et reproductible, adapté aux expérimentations en intelligence artificielle et au développement de projets Data Science.

