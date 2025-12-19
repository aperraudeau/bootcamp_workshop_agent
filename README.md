# Bootcamp Workshop Agent

- Version française: [voir la section "FR"](#fr--version-française)
- English version: [see the section "EN"](#en--english-version)

## FR — Version française

## Démarrage

- Cloner le projet et créer votre branche ou télécharger le code et créer votre projet dans Github
- Il est nécessaire de travailler sur du code sous gestion de version git avec Github

## Ressources

Un fichier "product-requirements.md" est disponible dans le répertoire "docs/specifications" pour comprendre la solution
Des exemples de prompts sont disponibles dans le répertoire "docs/prompts"

## Objectifs

Principaux:

1. Créer un ou plusieurs agents custom
2. Utiliser vos agents custom pour réaliser des challenges

Secondaires:

3. Connecter des serveurs MCP pour booster vos agents
4. Déléguer une tâche à votre agent dans github.com à partir d'une issue

Vous pouvez choisir les challenges de votre choix.

## Challenges

### DEV : Implémenter les endpoints de statistiques dans le backend et frontend 

Endpoint dans le backend :

- `GET /api/stats/summary` - Get user statistics (JWT required)
- `GET /api/stats/ranking?page=1&limit=50` - Get global ranking

Les éléments sont à créer dans le frontend.
Des fichiers README.md sont dans chacun des projets pour décrire la solution.

### DEV : Sécuriser l'API et le frontend

### DEV : Implémenter des fonctionnalités dans la roadmap

La roadmap est disponible dans le fichier "product-requirements.md"

### OPS : Générer les pipelines de CI/CD pour Github Actions

Des informations concernant le déploiement en local et avec Azure CLI sont disponibles dans le répertoire infrastructure 

### OPS : Générer le code terraform correspondant à la solution

Des informations concernant le déploiement en local et avec Azure CLI sont disponibles dans le répertoire infrastructure 

### OPS : Sécuriser la solution pour une exposition publique et utiliser des private endpoint 

### OPS : Déployer la solution dans Azure

### DATA : Enrichir le modèle de données

Un nouveau besoin consiste à permettre à l'utilisateur de créer des projets.

On peut créer des tâches dans un projet.

L'utilisateur pour sélectionner une tâche lorsqu'il démarre une session de pomodoro.

### DATA : Créer un pipeline de data ingestion de Azure SQL vers Azure Data Lake Storage

### DATA : Ingérer les tables dans un catalogue Databricks

Vous pouvez déployer Azure Databricks Service dans Azure

### DATA : Génération de données massives pour environ 20k utilisateurs

### DATA : Créer un agent qui analyse les données

- sessions trop courtes
- sessions interrompues anormalement souvent
- utilisateurs inactifs depuis X jours
- focus time par jour/semaine
- heures les plus productives
- temps moyen de concentration
- répartition par type de tâches
- taux d’abandon

---

## EN — English Version

## Getting Started

- Clone the project and create your branch, or download the code and create your repository on GitHub.
- Work on code under Git version control with GitHub.

## Resources

A "product-requirements.md" file is available in the "docs/specifications" directory to understand the solution.
Prompt examples are available in the "docs/prompts" directory.

## Goals

Primary:

1. Create one or more custom agents
2. Use your custom agents to complete challenges

Secondary:

3. Connect MCP servers to boost your agents
4. Delegate a task to your agent in github.com from an issue

You can choose any challenges you like.

## Challenges

### DEV: Implement statistics endpoints in backend and frontend

Backend endpoints:

- `GET /api/stats/summary` - Get user statistics (JWT required)
- `GET /api/stats/ranking?page=1&limit=50` - Get global ranking

Frontend parts need to be created.
Each project includes README.md files describing the solution.

### DEV: Secure the API and frontend

### DEV: Implement features from the roadmap

The roadmap is available in the "product-requirements.md" file.

### OPS: Generate CI/CD pipelines for GitHub Actions

Information for local deployment and with Azure CLI is available in the "infrastructure" directory.

### OPS: Generate Terraform code for the solution

Information for local deployment and with Azure CLI is available in the "infrastructure" directory.

### OPS: Secure the solution for public exposure and use private endpoints

### OPS : Deploy the solution in Azure

### DATA: Enrich the data model

A new requirement allows users to create projects.

You can create tasks within a project.

The user can select a task when starting a pomodoro session.

### DATA: Build a data ingestion pipeline from Azure SQL to Azure Data Lake Storage

### DATA: Integrate tables in Databricks Catalaog

Vous can use Azure Databricks Service in Azure

### DATA: Generate massive data for around 20k users

### DATA: Create an agent that analyzes the data

- sessions too short
- sessions abnormally often interrupted
- inactive users for X days
- focus time per day/week
- most productive hours
- average concentration time
- breakdown by task type
- dropout rate