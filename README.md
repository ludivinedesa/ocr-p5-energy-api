---
title: OCR P5 Energy API
colorFrom: green
colorTo: purple
sdk: docker
pinned: false
---

# OCR P5 Energy API

Projet OpenClassrooms P5 — **Déployez un modèle de Machine Learning**.

Cette application expose, via une API FastAPI, un modèle de régression capable d’estimer la consommation énergétique annuelle d’un bâtiment non résidentiel de Seattle à partir de ses caractéristiques.

Le projet couvre l’ensemble de la chaîne d’industrialisation d’un modèle de machine learning :

- sérialisation et chargement du modèle ;
- validation des données avec Pydantic ;
- API FastAPI documentée avec Swagger/OpenAPI ;
- authentification par clé API ;
- persistance et traçabilité dans PostgreSQL ;
- tests unitaires, fonctionnels et d’intégration ;
- contrôle qualité avec Flake8 ;
- conteneurisation avec Docker ;
- pipeline CI/CD avec GitHub Actions ;
- déploiement sur Hugging Face Spaces.

## Liens

- API : `https://ldesa-ocr-p5-energy-api.hf.space/`
- Swagger/OpenAPI : `https://ldesa-ocr-p5-energy-api.hf.space/docs`
- Dépôt GitHub : `https://github.com/ludivinedesa/ocr-p5-energy-api`

## Architecture

```text
Client
  |
  v
FastAPI
  |
  +--> Validation Pydantic
  |
  +--> Pipeline scikit-learn
  |      |
  |      +--> Prétraitements
  |      +--> RandomForestRegressor
  |
  +--> Réponse JSON
  |
  +--> Journalisation PostgreSQL optionnelle
         |
         +--> prediction_requests
         +--> prediction_results
         +--> model_versions
```

Principaux composants :

```text
app/
├── main.py                     # Routes FastAPI
├── schemas.py                  # Schémas Pydantic
├── model_service.py            # Chargement et inférence du modèle
├── sample_service.py           # Exemple d’entrée aléatoire
├── database.py                 # Connexion PostgreSQL
├── prediction_repository.py    # Journalisation des requêtes/résultats
└── artifacts/
    ├── model_pipeline.joblib
    ├── model_metadata.json
    └── sample_inputs.json

scripts/
├── create_tables.sql
├── seed_model_versions.sql
├── load_buildings.py
├── generate_sample_inputs.py
└── retrain_model_compatibility.py

tests/
├── conftest.py
├── test_api.py
├── test_prediction_logging.py
└── test_database_integration.py
```

## Modèle de machine learning

Le modèle provient du Projet 3 OpenClassrooms sur la consommation énergétique des bâtiments de Seattle.

### Caractéristiques principales

- problème : régression ;
- cible : `SiteEnergyUse(kBtu)` ;
- algorithme : `RandomForestRegressor` ;
- nombre de lignes d’entraînement : 1 649 ;
- nombre de variables d’entrée : 17 ;
- transformation de la cible : `log1p` ;
- transformation inverse après prédiction : `expm1` ;
- version de scikit-learn utilisée pour l’artefact : `1.5.2`.

Le pipeline inclut les prétraitements numériques et catégoriels, puis le modèle de régression. L’artefact a été reconstruit avec scikit-learn 1.5.2 afin d’être compatible avec l’environnement de l’API.

### Performances

Résultats de validation croisée hors-échantillon :

| Métrique | Valeur |
|---|---:|
| MAE OOF | 4 305 223,10 kBtu |
| MAE OOF | 1,261736 GWh |
| R² OOF dans l’espace logarithmique | 0,69356 |

La réponse de l’API contient également une priorité d’audit simplifiée, destinée à illustrer une exploitation métier de la prédiction dans le cadre du POC.

## API FastAPI

### Endpoints

| Méthode | Endpoint | Accès | Description |
|---|---|---|---|
| GET | `/` | Public | Informations générales |
| GET | `/health` | Public | Vérification de disponibilité |
| GET | `/model-info` | Public | Métadonnées du modèle |
| GET | `/sample-input` | Public | Exemple valide aléatoire |
| POST | `/predict` | Public | Prédiction énergétique |

La documentation interactive est disponible sur `/docs`.

### Accès à l’API

Les endpoints, y compris `POST /predict`, sont volontairement publics afin de faciliter la démonstration du modèle.

La sécurité du déploiement repose sur le secret `HF_TOKEN`, stocké dans GitHub Secrets et utilisé uniquement par GitHub Actions pour publier le projet sur Hugging Face. Ce token n’est jamais transmis aux utilisateurs de l’API.

### Exemple complet

Récupérer un exemple :

```bash
curl -s \
  "https://ldesa-ocr-p5-energy-api.hf.space/sample-input" \
  > /tmp/sample_input.json
```

Envoyer la prédiction :

```bash
curl -s -X POST \
  "https://ldesa-ocr-p5-energy-api.hf.space/predict" \
  -H "Content-Type: application/json" \
  --data-binary @/tmp/sample_input.json \
  | python3 -m json.tool
```

Exemple de réponse :

```json
{
  "predicted_site_energy_use_kbtu": 1574535.22,
  "predicted_site_energy_use_gwh": 0.4615,
  "audit_priority": "priorité normale",
  "model_type": "RandomForestRegressor",
  "model_version": "local-v0.1.0"
}
```

Les valeurs numériques changent selon le bâtiment fourni.

## Installation locale

### Prérequis

- Python 3.10 recommandé ;
- Git ;
- Docker et Docker Compose pour PostgreSQL ;
- un environnement virtuel Python.

### Cloner et installer

```bash
git clone https://github.com/ludivinedesa/ocr-p5-energy-api.git
cd ocr-p5-energy-api

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
pip install -r requirements-dev.txt
```

### Variables d’environnement

Créer le fichier local :

```bash
cp .env.example .env
```

Variables attendues :

```env
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=ocr_p5_energy
POSTGRES_USER=ocr_p5_user
POSTGRES_PASSWORD=change_me
DATABASE_LOGGING_ENABLED=false
```

Le fichier `.env` est ignoré par Git. Il ne doit jamais être envoyé dans le dépôt.

### Lancer l’API sans PostgreSQL

Avec `DATABASE_LOGGING_ENABLED=false` :

```bash
python -m uvicorn app.main:app \
  --reload \
  --host 127.0.0.1 \
  --port 8000
```

Documentation locale :

```text
http://127.0.0.1:8000/docs
```

## PostgreSQL

### Schéma

La base contient quatre tables principales :

| Table | Rôle |
|---|---|
| `buildings` | Bâtiments issus du dataset Seattle |
| `model_versions` | Versions, chemins et métriques du modèle |
| `prediction_requests` | Entrées reçues, statut et erreurs |
| `prediction_results` | Prédictions, unité, priorité et version du modèle |

Relations principales :

- une requête de prédiction peut avoir un résultat ;
- un résultat référence une version du modèle ;
- la suppression d’une requête supprime automatiquement son résultat associé ;
- les contraintes SQL contrôlent les statuts autorisés et l’intégrité référentielle.

Des index sont définis sur les identifiants et dates utiles afin de faciliter les recherches.

### Démarrer PostgreSQL

```bash
docker compose up -d db
docker compose ps
```

Créer ou mettre à jour le schéma :

```bash
docker compose exec -T db sh -lc \
  'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' \
  < scripts/create_tables.sql
```

Enregistrer la version du modèle :

```bash
docker compose exec -T db sh -lc \
  'psql -v ON_ERROR_STOP=1 -U "$POSTGRES_USER" -d "$POSTGRES_DB"' \
  < scripts/seed_model_versions.sql
```

Charger les 3 376 bâtiments :

```bash
python scripts/load_buildings.py
```

Le chargement est conçu pour pouvoir être relancé sans dupliquer les données.

### Activer la journalisation

Dans `.env` :

```env
DATABASE_LOGGING_ENABLED=true
```

Puis redémarrer l’API.

Le flux devient :

```text
POST /predict
  -> prediction_requests
  -> modèle ML
  -> prediction_results
  -> model_versions
```

En cas d’erreur lors de la prédiction, la requête est marquée avec le statut d’échec et le message correspondant.

## Docker Compose

La pile locale complète se lance avec :

```bash
docker compose up --build
```

Services :

- API exposée sur `http://localhost:8000` ;
- PostgreSQL exposé sur `localhost:5432`.

Le port interne du conteneur API est `7860`, mappé vers le port `8000` du Mac.

Dans Docker Compose, l’API utilise `POSTGRES_HOST=db`, car `db` est le nom réseau du service PostgreSQL.

Un healthcheck empêche l’API de démarrer avant que PostgreSQL accepte les connexions.

Arrêt :

```bash
docker compose down
```

Les données PostgreSQL persistent dans le volume `postgres_data`.

## Tests

### Tests unitaires et fonctionnels

Commande standard :

```bash
pytest tests -v \
  --cov=app \
  --cov-report=term-missing \
  --cov-report=xml:logs/coverage.xml \
  --cov-report=html:htmlcov
```

Résultat validé :

```text
11 passed
5 skipped
```

Les cinq tests ignorés correspondent aux tests d’intégration PostgreSQL, désactivés par défaut afin que la suite standard ne dépende pas de Docker.

### Tests d’intégration PostgreSQL

Une base isolée `ocr_p5_energy_test` est utilisée afin de ne jamais modifier la base principale.

Commande :

```bash
RUN_DB_INTEGRATION_TESTS=true \
POSTGRES_TEST_DB=ocr_p5_energy_test \
pytest tests/test_database_integration.py -v
```

Contrôles effectués :

- présence des quatre tables ;
- insertion réelle d’une requête et de son résultat ;
- rejet d’un statut invalide ;
- rejet d’une clé étrangère inexistante ;
- suppression en cascade.

Résultat validé :

```text
5 passed
```

### Validation complète

Avec PostgreSQL actif et la base de test initialisée :

```bash
RUN_DB_INTEGRATION_TESTS=true \
POSTGRES_TEST_DB=ocr_p5_energy_test \
pytest tests -v \
  --cov=app \
  --cov-report=term-missing \
  --cov-report=xml:logs/coverage.xml \
  --cov-report=html:htmlcov
```

Résultat validé :

```text
16 passed
```

Rapports générés :

- terminal : lignes non couvertes ;
- XML : `logs/coverage.xml` ;
- HTML : `htmlcov/index.html`.

Ouvrir le rapport HTML sur macOS :

```bash
open htmlcov/index.html
```

### Qualité du code

```bash
flake8 app scripts tests
```

Le contrôle Flake8 est validé sans erreur.

## CI/CD GitHub Actions

Le workflow se trouve dans :

```text
.github/workflows/ci-cd.yml
```

### Intégration continue

À chaque push ou Pull Request vers `main`, GitHub Actions :

1. récupère le dépôt ;
2. installe Python 3.10 ;
3. installe les dépendances ;
4. démarre un service PostgreSQL 16 temporaire ;
5. initialise les tables ;
6. insère la version du modèle ;
7. exécute Flake8 sur `app`, `scripts` et `tests` ;
8. exécute les 14 tests ;
9. génère les rapports XML et HTML de couverture ;
10. publie les rapports comme artefacts du workflow.

Les identifiants PostgreSQL utilisés dans la CI sont temporaires et limités au job.

### Déploiement continu

Après succès de la CI, un push sur `main` déclenche le déploiement automatique vers Hugging Face Spaces.

Le workflow utilise le secret GitHub :

```text
HF_TOKEN
```

Le secret `HF_TOKEN` est utilisé uniquement par GitHub Actions pour authentifier le déploiement vers Hugging Face. Il n’est jamais transmis aux utilisateurs de l’API.

## Environnements

### Développement local

- API lancée avec Uvicorn ;
- `.env` local ;
- PostgreSQL facultatif ;
- journalisation activable avec `DATABASE_LOGGING_ENABLED`.

### Test

- la base `ocr_p5_energy_test` est isolée ;
- les tests peuvent détruire et recréer leurs données sans toucher au développement ;
- GitHub Actions utilise un conteneur PostgreSQL temporaire.

### Production

- conteneur Docker sur Hugging Face Spaces ;
- API publique sans clé utilisateur ;
- `HF_TOKEN` stocké dans GitHub Secrets et utilisé uniquement pour le déploiement ;
- journalisation PostgreSQL désactivée avec `DATABASE_LOGGING_ENABLED=false` ;
- aucune base PostgreSQL distante n’est nécessaire, car l’interaction avec la base est réalisée localement conformément aux consignes du projet.

## Sécurité et gestion des accès

Mesures appliquées :

- API de démonstration volontairement publique ;
- `HF_TOKEN` conservé dans GitHub Secrets pour sécuriser le déploiement ;
- mot de passe PostgreSQL fourni par variable d’environnement locale ;
- `.env` ignoré par Git ;
- aucune valeur secrète réelle dans `.env.example` ;
- validation stricte des entrées avec Pydantic ;
- contraintes, clés étrangères et transactions PostgreSQL ;
- séparation entre base principale et base de test ;
- déploiement conditionné au succès des tests et du lint.

Le POC n’implémente pas de comptes utilisateurs ni de mots de passe. Le hachage de mots de passe n’est donc pas applicable. L’API reste publique afin de faciliter la démonstration du modèle. Dans une application réelle nécessitant un contrôle d’accès, une évolution possible serait une authentification OAuth2/JWT avec gestion des rôles.

## Besoins analytiques

Les données journalisées peuvent alimenter un tableau de bord de suivi avec notamment :

- nombre de prédictions par jour ou par période ;
- taux de succès et taux d’erreur ;
- temps de traitement moyen, si cette métrique est ajoutée ;
- consommation énergétique moyenne et médiane prédite ;
- répartition des priorités d’audit ;
- bâtiments les plus énergivores ;
- répartition par type de bâtiment et quartier ;
- fréquence d’utilisation des différentes versions du modèle ;
- suivi des erreurs de validation et de connexion ;
- comparaison future entre prédictions et valeurs réellement observées.

Ces indicateurs permettraient à la fois de suivre l’usage technique de l’API, d’identifier les bâtiments prioritaires pour un audit et de surveiller la performance du modèle dans le temps.

## Limites et améliorations possibles

- l’API de démonstration est publique et ne comporte pas de limitation de débit ;
- la base PostgreSQL et la journalisation sont utilisées localement ;
- le déploiement Hugging Face exécute le modèle sans journalisation en base ;
- la priorité d’audit est une règle simplifiée de POC ;
- aucun tableau de bord n’est encore développé ;
- un suivi de dérive du modèle pourrait être ajouté ;
- la comparaison prédiction/réalité nécessiterait de nouvelles données observées ;
- des migrations versionnées, par exemple avec Alembic, amélioreraient la gestion du schéma.

## Versionnement Git

Le développement utilise :

- une branche principale `main` ;
- des branches dédiées aux fonctionnalités et corrections ;
- des Pull Requests avec validation CI ;
- un tag de version final prévu après le merge de la version livrable
- la version livrable est identifiée par le tag `v1.1.0`./
```
