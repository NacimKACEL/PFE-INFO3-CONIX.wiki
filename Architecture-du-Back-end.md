#**Code Back-end**
## Les packages Java
On utilise des packages pour mettre en place la structure du code. 
On les retrouve dans /src/main/java et sont au nombre de 4 :
  1. **_com.controllers_**: contient les différents contrôleurs REST.
  2. **_com.dao_**: contient les classes gérant l'accès à la base de données.
  3. **_com.models_**: contient les classes des JavaBeans, dont la classe Extractor qui est le noyau pour l'extraction d'articles.
  4. **_com.services_**: contient les classes fournisseurs de services pour l'application.


## Les fichiers de configuration de SpringMVC
On a recourt à deux fichiers de configuration principaux:

1. **_/src/main/webapp/WEB-INF/web.xml_**

     mappe une unique servlet **appServlet** utilisant la classe org.springframework.web.servlet.DispatcherServlet


2. **_/src/main/webapp/WEB-INF/root-context.xml_**

     fichier de configuration principale du DispatcherServlet

        * active le modèle de programmation par annotation.

        * définit les package à scanner pour les controlleurs, les modèles et les services.

        * mappe les urls sur les répertoires correspondant pour les ressources.

        * déclare et crée les Beans pour l'injection de dépendance.

        * crée la DataSource pour la JDBC. ( Informations sql à changer ici suivant votre configuration)

3. **_pom.xml_**

     fichier de déclaration de dépendances pour Maven

## Les ressources
       * entreprises.txt : contient la liste des entreprises du CAC40 avec leurs secteurs d'activités
       * positifs.txt : contient une liste de mots positifs (entre autre axé sur l'économie - contenu à améliorer)
       * negatifs.txt : contient une liste de mots négatifs (entre autre axé sur l'économie - contenu à améliorer)
       * stopList.txt : contient une liste de mots vides (déterminants, conjonctions) (contenu à améliorer)
       * posCorpus.csv : corpus (liste d'une vingtaine d'articles considérés comme positifs), ces articles ont été racinisés au préalable
       * negCorpus.csv : corpus (liste d'une vingtaine d'articles considérés comme négatifs), ces articles ont été racinisés au préalable
TODO : 
- ajouter une fonctionnalité afin d'alimenter cette base de connaissance et réduire le bruit (retirer le nom de l'entreprise automatiquement)
- utiliser une API si l'entreprise n'est pas dans la base
