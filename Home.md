# Archive 1Village

## Introduction
Ce projet est un outil d'archivage automatisé pour le site web 1Village. Il est conçu pour capturer et sauvegarder (srapper) le contenu du site, y compris les pages HTML, les ressources (images, CSS, etc.) et la structure de navigation.
L'objectif principal est de créer des archives annuelles du site 1Village, permettant ainsi de préserver l'historique des activités et du contenu pour chaque année scolaire.

L'archivage est réalisé par des scripts Typescript et la libraire Puppeteer. Cette librairie simule un utilisateur qui se rend sur le site 1Village via son navigateur pour ensuite télécharger le contenu du site. 
Une fois l'archivage d'une année scolaire réalisé les données sont stockées sur AWS S3.
Chaque année archivée est accessible depuis le site 1Village dans le `portail admin`, menu `Gérer`, `Paramétrer 1Village` puis `Archiver`. Un lien est disponible pour accéder à l'archive d'une année déjà archivée.

Exemple d'archive pour l'année 2023-2024 de l'environnement de Staging : `https://1v-staging.parlemonde.org/api/archives/2023-2024` 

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
* Navigation et capture : Parcourt pour chaque Village la page d'accueil, les 3 phases et toutes les activités. Mais ne gère pas les parties : portails admin, création de contenu, gestion de comptes, etc...
* Génération d'index : Crée une page d'index pour faciliter la navigation dans l'archive.
* Déploiement sur AWS S3 : Permet de déployer l'archive générée sur un bucket S3.

## Configuration et utilisation
Il y a deux manières d'utiliser le projet : 
* **Localement**, sur une machine Windows ou Mac.
* **Github action**, depuis le dépôt `archive1V`.

## GitHub Actions

Le projet utilise GitHub Actions pour automatiser le processus d'archivage et de déploiement.

### Paramètres

Avant de déclencher une nouvelle exécution de la GitHub Action, il faut vérifier les paramètres :

Dans le menu `Setttings`, `Secrets and variables` puis `Action`

Dans l'onglet `Secrets`: paramètres secrets, on ne peut pas consulter la valeur actuelle du paramètre pour des raisons de sécurité, seulement la mettre à jour avec une nouvelle valeur. Une fois créés, ces paramètres ne nécessitent que rarement des évolutions.

```
ADMIN_USERNAME=<votre_nom_utilisateur>
ADMIN_PASSWORD=<votre_mot_de_passe>
AWS_ACCESS_KEY_ID=<votre_clé_aws>
AWS_SECRET_ACCESS_KEY=<votre_clé_secrète_aws>
```

Dans l'onglet `Variables`: paramètres accessibles à tout le monde, permettent de configurer les variables d'environnement utilisées par la Github Action.

```
URL_TO_ARCHIVE=<url_du_site_1village>
S3_BUCKET_NAME=<nom_de_votre_bucket_s3>
YEAR=<année_à_archiver>
```

Exemple pour l'environnement de staging : 

```
URL_TO_ARCHIVE=https://1v-staging.parlemonde.org
S3_BUCKET_NAME=1village-staging
YEAR=2023-2024
```

### Execution 

Pour lancer l'execution de l'archivage d'une nouvelle année : dans le menu `Actions`, ensuite dans le menu lateral choisir le workflow `Archive` puis cliquer sur le bouton `Run workflow` puis à nouveau sur le bouton `Run workflow` afin de le déclencher pour la branche `main`.

Pour vérifier que le run c'est bien déroulé, on peut consulter les logs de l'exécution dans le menu `Actions`, ensuite dans le menu latéral choisir le workflow `Archive` puis cliquer sur l'exécution la plus récente. Ensuite dans l'onglet `Jobs` sélectionner `archive`.
Les logs complets sont alors disponible mais les parties les plus intéressantes sont :

* `Run yarn start` détaille l'archivage village par village, phase par phase et liste toutes les activités.
* `Run yarn deploy` détaille l'envoi sur S3 des données archivées.

## Localement
### Prérequis 

* Node.js (version 20.11.1 ou supérieure)
* Yarn

### Installation

Clonez le repository :
`git clone https://github.com/parlemonde/archive1V`

Installez les dépendances :
`yarn install`

### Configuration
Créez un fichier .env à la racine du projet avec les variables suivantes :

```
URL_TO_ARCHIVE=<url_du_site_1village>
ADMIN_USERNAME=<votre_nom_utilisateur>
ADMIN_PASSWORD=<votre_mot_de_passe>
AWS_ACCESS_KEY_ID=<votre_clé_aws>
AWS_SECRET_ACCESS_KEY=<votre_clé_secrète_aws>
S3_BUCKET_NAME=<nom_de_votre_bucket_s3>
YEAR=<année_à_archiver>
```

Exemple pour l'environnement de staging : 

```
URL_TO_ARCHIVE=https://1v-staging.parlemonde.org
ADMIN_USERNAME=PLMO1_admin
ADMIN_PASSWORD=<xxx>
S3_ACCESS_KEY=<xxx>
S3_SECRET_KEY=<xxx>
S3_BUCKET_NAME=1village-staging
YEAR=2023-2024
```

### Exécution
Pour lancer l'archivage :
`yarn start`

Pour déployer l'archive sur S3 :
`yarn deploy`



