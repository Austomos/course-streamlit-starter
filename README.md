# course-streamlit-starter
Starter code, templates, and resources to kickstart your Streamlit learning journey.

---

# Guide d’utilisation de `docker-compose.override.yml` 

Ce fichier est entièrement commenté. Décommente uniquement les lignes nécessaires.
Les numéros de ligne se réfèrent au fichier d’origine.



## Flux de travail par défaut (le plus courant)

Lancer l’application sans persistance.

Étapes :

1. Décommenter la ligne 8 (`services`)
2. Décommenter la ligne 9 (`app`)
3. Décommenter la ligne 11 (`command`)
4. Modifier la ligne 11 pour pointer vers ton application Streamlit

Aucune modification des bind mounts n’est nécessaire.



## Activer la persistance (code, données, stockage)

Monter des répertoires locaux dans le conteneur.

Étapes :

1. Décommenter les lignes 1–3 (bind mounts)
2. Décommenter au moins une des lignes 4–6 (éléments à persister)
3. Décommenter la ligne 10 (`<<: *bind-mount`) dans le(s) service(s) concerné(s)

Applicable à `app`, `notebooks`, ou les deux.



## Notebooks uniquement (cas particulier)

Monter uniquement le répertoire des notebooks.

Étapes :

1. Décommenter la ligne 12 (`notebooks`)
2. Décommenter la ligne 13 (`volumes`)
3. Décommenter la ligne 15 (chemin des notebooks)

Fonctionne sans bind mounts partagés.



## Notes

* La `command` (ligne 11) est le principal élément à modifier
* Les bind mounts sont optionnels, surtout utiles pour le développement et la persistance
