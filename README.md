# Streamlit Course Starter Repository

Ce dépôt de démarrage pour le lab fournit un environnement contrôlé afin de 
simplifier votre travail et votre progression tout au long du lab.

La structure de l’arborescence est la suivante :

```
.
├── README.md
├── docker-compose.override.yml
├── docker-compose.yml
├── docs
│   └── advanced-usage-compose-override.md
└── project
    ├── code
    ├── data
    ├── notebooks
    └── storage
```

> **Note :**
>
> Si vous êtes familier avec Docker, un rapide coup d’œil à `docker-compose.yml` 
> et `docker-compose.override.yml` vous donnera toutes les informations nécessaires 
> concernant `project/`.
>
> Si vous ne connaissez pas Docker, ne vous inquiétez pas pour `project/`. 
> Ce sont des répertoires vides qui pourront être utilisés plus tard pour la sauvegarde 
> ou l’interaction directe avec les conteneurs (ce sont des points de montage), 
> notamment si l’on souhaite utiliser des bind mounts. Le mécanisme de persistance 
> par défaut repose sur des volumes nommés.

## Stack technique

Ce lab repose sur la stack suivante :

- MySQL 8  
- PostgreSQL 18  
- Python 3.13  

Des conteneurs personnalisés ont été préparés afin d’abstraire les aspects techniques 
liés à Docker, aux SGBD, à Git, à l’environnement Linux ainsi qu’aux dépendances Python.

L’objectif est de simplifier l’expérience utilisateur afin que vous puissiez vous 
concentrer sur le code sans vous soucier de la configuration.

## Utilisation

1. Lancer la stack Docker :

   ```bash
   docker compose up -d
   ```   

* Cela démarre tous les conteneurs nécessaires en arrière-plan.

2. Accéder aux services :

   * JupyterLab : [http://localhost:8888/](http://localhost:8888/)

   * Application Streamlit : [http://localhost:8501/](http://localhost:8501/)

   * Depuis votre machine (host) :

     * MySQL : `localhost:3306`
     * PostgreSQL : `localhost:5432`

   * Depuis les conteneurs `app` ou `notebook` :

     * MySQL : `mysql:3306`
     * PostgreSQL : `postgres:5432`

3. Pendant le lab :

   * Vous interagirez uniquement avec le conteneur `app`.
   * Au fur et à mesure des différentes versions de l’application, il sera nécessaire
     de mettre à jour la commande de lancement Streamlit et de redémarrer le conteneur.
   * Par défaut, le service `app` exécute l’application de démonstration Streamlit.

   Pour exécuter une application spécifique :

   * Mettre à jour la commande du service `app` dans `docker-compose.override.yml`.

   * Mettre à jour le conteneur :

     ```bash
     docker compose up app
     ```

     ou :

     ```bash
     docker compose up
     ```

     si d’autres services ont été modifiés.

   * Pour une configuration avancée de `docker-compose.override.yml`, voir :
     `docs/advanced-usage-compose-override.md`

4. Pendant le lab, vous travaillerez principalement depuis l’environnement
   JupyterLab (service `notebook`).

   Pour accéder aux ressources du lab :

   * Ouvrez un terminal **depuis l’interface JupyterLab (dans votre navigateur)**, puis allez dans :

     ```bash
     cd /project/code/
     ```

   * Cloner le dépôt du lab :

     ```bash
     clone-lab
     ```

   * Aller dans le répertoire du lab :

     ```bash
     cd ./lab/
     ```

   * Charger un exercice (exemple) :

     ```bash
     load ex-M01E01
     ```

   * Aller dans le dossier de l’exercice :

     ```bash
     cd M01E01
     ```

   * Réaliser l’exercice.

   * Une fois terminé, un code vous sera fourni pour charger la solution :

     ```bash
     load sol-xxxxx
     ```

   * Passer à l’exercice suivant :

     ```bash
     cd ..
     ```

     ou :

     ```bash
     cd /project/code/lab
     ```

   * Charger l’exercice suivant et répéter.


