# Archive 1Village

## Introduction
Ce projet est un outil d'archivage automatisé pour le site web 1Village. Il est conçu pour capturer et sauvegarder (srapper) le contenu du site, y compris les pages HTML, les ressources (images, CSS, etc.) et la structure de navigation.
L'objectif principal est de créer des archives annuelles du site 1Village, permettant ainsi de préserver l'historique des activités et du contenu pour chaque année scolaire.

## Technologies utilisées
* Node.js (version 20.11.1)
* TypeScript
* Puppeteer (pour l'automatisation du navigateur)
* AWS SDK (pour le déploiement sur S3)
* Yarn (comme gestionnaire de paquets)

## Structure du projet
Le projet est organisé en plusieurs fichiers TypeScript :

* app.ts : Point d'entrée de l'application
* archive.ts : Logique principale d'archivage
* aws.ts : Gestion du déploiement sur AWS S3
* css.ts : Traitement des fichiers CSS
* deploy.ts : Script de déploiement
* generateIndex.ts : Génération de la page d'index
* html.ts : Traitement des fichiers HTML
* logger.ts : Utilitaire de logging
* login.ts : Gestion de l'authentification
* ressources.ts : Gestion des ressources (images, etc.)
* scroll.ts : Utilitaire pour le défilement automatique des pages
* sleep.ts : Utilitaire pour les pauses dans l'exécution
* village.ts : Logique spécifique à la sélection des villages

## Fonctionnalités principales

* Authentification automatisée : Le script se connecte automatiquement au site 1Village.
* Navigation et capture : Parcourt pour chaque Village la pages d'accueil, les 3 phases et toutes les activités. Mais ne gère pas les parties : portails admin, création de contenu, gestion de comptes, etc...
* Génération d'index : Crée une page d'index pour faciliter la navigation dans l'archive.
* Déploiement sur AWS S3 : Permet de déployer l'archive générée sur un bucket S3.

## Configuration et utilisation
Il y a deux manière d'utiliser le projet : 
* localement  
* github action

## Localement
### Prérequis

* Node.js (version 20.11.1 ou supérieure)
* Yarn

### Installation

Clonez le repository :
`Copygit clone https://github.com/parlemonde/archive1V`

Installez les dépendances :
`Copyyarn install`


### Configuration
Créez un fichier .env à la racine du projet avec les variables suivantes :
`URL_TO_ARCHIVE=<url_du_site_1village>`
`ADMIN_USERNAME=<votre_nom_utilisateur>`
`ADMIN_PASSWORD=<votre_mot_de_passe>`
`AWS_ACCESS_KEY_ID=<votre_clé_aws>`
`AWS_SECRET_ACCESS_KEY=<votre_clé_secrète_aws>`
`S3_BUCKET_NAME=<nom_de_votre_bucket_s3>`
`YEAR=<année_à_archiver>`

### Exécution
Pour lancer l'archivage :
`yarn start`
Pour déployer l'archive sur S3 :
`yarn deploy`

Workflow GitHub Actions
Le projet utilise GitHub Actions pour automatiser le processus d'archivage et de déploiement. Le workflow est déclenché lors de la création d'un tag et effectue les étapes suivantes :



