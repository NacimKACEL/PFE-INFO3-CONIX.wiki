***
- Le 01/03/17 : 
Niveau de gravité : moyenne, élevée

Fréquence d'apparition : faible (Apparition sur Linux uniquement à ce jour)

Cause : BoilerPipe - problème d'extraction , caractères mal encodés. Cela dépend également de la version de mysql et du système d'exploitation (car bug non reproductible sur Windows)

Solution envisageable : réessayer ultérieurement, essayer de capturer l'erreur

Etat : non traité pour le moment

Update du 02/03/17 : problème patché à moitié
-> Niveau de gravité : faible
-> L'insertion ne se fait tout simplement pas dans la BDD, mais il faut tenter de résoudre ce problème d'encodage

***
