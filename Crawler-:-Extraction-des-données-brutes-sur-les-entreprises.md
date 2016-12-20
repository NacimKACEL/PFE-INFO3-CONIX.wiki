Classe Java : Extractor.java

## Etude des méthodes d'extraction et de l'utilisation

Nous avions d'abord envisagé d'utiliser l'API Google Search Engine : 
[https://developers.google.com/custom-search/](API Google)

Or, cette API a ses limites : `For CSE users, the API provides 100 search queries per day for free. If you need more, you may sign up for billing in the API Console. Additional requests cost  $5 per 1000 queries, up to 10k queries per day.`

Autrement dit, 100 requêtes gratuites par jour.

### Estimation de l'utilisation de l'outil

En supposant que les clients terminaux seront une **vingtaine** d'usagers, travaillant 5j/7 et effectuant en moyenne 10 recherches par jour (même entreprise ou non), on arrive déjà à devoir souscrire à une option payante.
C'est pourquoi nous avons recherché une solution alternative et sommes arrivés au Web Scraping.