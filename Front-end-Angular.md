#**Code Front-end**
## Typescript
Le code du front-end est totalement codé en TypeScript comme le recommande Angular 2. Les fichiers .ts sont transcompilés avec TSC (inclut dans NPM) en fichiers JavaScript.

## Fichiers de configuration
* Front/package.json : utilisé par NPM pour la construction du projet
* Front/app/main.ts : pour bootstraper l'application
* Front/app/app.module.ts : importation, déclaration des modules de l'application
* Front/app/configuration.ts : déclare la configuration des webservices - en particulier, l'URL où le serveur d'extraction tourne

## Classe Article
* Front/app/article.ts : modèle de la classe Article

## Controller
* Front/app/app.component.ts : !! TODO: À dissocier de la vue !!

## Composants
* Front/app/app.component.ts : Liste des articles
* Front/app/article.detail.ts : Détails d'un article

## Services
* Front/app/article.service.ts : Implémentation des services d'appel à l'API
