#**Webservices**

## Configuration

* Pour le moment, l'accès au serveur se fait (selon la configuration) à l'adresse: http://localhost:8080

* L'application sous Eclipse se retrouve mappée à l'adresse : SpringMavenHibernate/  

## Services

* **/extract/firmName**: renvoie au format string le tableau d'articles concernant la société _firmName_ parsé comme un JSON avec GSON. -- Pour debugger, inactif actuellement

* **/extract/utf8/firmName**: renvoie au format byte[] le tableau d'articles concernant la société _firmName_ parsé comme un JSON avec GSON.

* **/extract/firmName/id**: renvoie au format string l'article de numéro _id_ concernant la société _firmName_ parsé comme un JSON avec GSON. -- Pour debugger, inactif actuellement

* **/updatedb**: afin de mettre à jour la base de données (mettre en cache les articles sur les entreprises du CAC 40, l'opération prend 4 minutes environ)
