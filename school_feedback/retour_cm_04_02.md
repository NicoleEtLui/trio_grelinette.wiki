## Rapport d'avencement TFE - Avril 2018 - Martin Petit

### Client

Le dernier retour client s'est déroulé le 02 avril :
* validation finale de l'url "triogrelinette.com", le domaine peut être réservé
* demande de la part du client d'avoir dès que possible sur cette url un lien vers la structure déjà existante (le google doc pour faire les commandes) afin d'amorcer le changement auprès des utilisateurs.
* Décision par rapport au problème du prix inconnu en fin de commande. Les légumes sont stockés avec une valeur d'unité (par pièce, par 200gr, par botte, ...) et un prix est stocké par unité de ce légume. L'utilisateur sait ainsi le prix de ce qu'il achète. Maintenant le prix de la commande finale ne sera pas toujours déterminable si le client achète un légume dont le prix dépend de son poids, le total de la commande sera donc connu par le client au moment ou il vient la récupérer.

### Techniques

#### DB
* La structure est en place pour accueillir de vraies données, qui seront fournies bientôt par le client sous forme d'un fichier excel.
* L'objectif est de nettoyer et d'optimiser les scripts pour pouvoir placer une version stable en production dès que possible, une réflexion doit être faite sur chaque champ de la base de donné afin de le typer de manière la plus optimisée possible (économie de place).

#### Backend
* La structure de l'API REST est définie et des appels sur la base de données sont possibles afin d'en récupérer les data sous formes d'objets JSON.
* les appels à la base de données sont faits via des requêtes paramétrées et donc sécurisés contre l'injection SQL
* pour l'instant seulement quelques fonctions basiques sont implémentées, l'objectif est de les construire au fur et à mesure dès qu'un besoin se fait sentir afin de ne pas développer d'appel qui ne nous serait pas utile par la suite.
* Dès que cela sera possible, nous voudrions déployer une version stable de l'API en production afin de la tester le plus vite possible et rajouter par la suite des features stable au fur et à mesure afin de faciliter l'intégration et la faire le plus continu possible.

#### Frontend
* Le setup de développement est en place :
  * Webpack : qui permet de facilité de développement en permettant notamment de "splitter" son code et de le "bundler" tous les fichiers nécessaires en un seul fichier js destiné à la production, mais offre aussi un serveur de développent en local.
  * Babel: qui permet de travailler avec de l'ES6 et du JSX en le rendant compatible pour les anciennes versions de javascript à la compilation.
  * React: mon application frontend qui tourne et qui renvoie pour l'instant "hello world". Elle va accueillir les données fetchées grâce à l'API backend.


### Conclusion
Tout se met en place et commence à prendre forme. Même si cela peut paraitre un peu "vide" et simpliste encore, c'est une volonté de ma part de vouloir faire fonctionner en priorité tout le stack ensemble (et dès que possible tester une version de ce stack minimale en production) afin d'avancer à coup de petites features et en étant sure que tout foncitonne ensemble. Même si je suis content des avancées faites (surtout au niveau défrichement et compréhension des différentes technologies en jeu), tout prend beaucoup plus de temps que prévu et on se retrouve parfois à utiliser 3 heures pour débugger deux lignes ou simplement se rendre compte que deux versions ne sont pas compatibles ou que la doc n'est plus bonne ... Il va falloir mettre les bouchées doubles dans les semaines qui viennent afin, notamment, de pouvoir se concentrer sur l'accessibilité qui sera (et cela se confirme plus je fais des recherches la dessus) un gros morceau.