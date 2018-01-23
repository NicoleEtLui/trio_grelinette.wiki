# Rapport Défense technique de TFE - Martin Petit
## Un service informatisé pour une petite entreprise : *Le Trio de la Grelinette*

### Lien et repository
* https://github.com/NicoleEtLui/trio_grelinette

### Le Trio de la Grelinette
Jeune SASPJ située à Mont-Saint-Guibert, *le Trio*, incarné par François et Sébastien, produit une large gamme de légumes suivant les saisons avec pour objectif premier le respect de l'environnement et la recherche de qualité et de naturel dans ce qu'il produit.<br>
Il est possible de commander des légumes sur internet 2 fois par semaine : le mercredi où les commandes sont livrées à un point  de dépôt sur Louvain-La-Neuve et le vendredi où la commande est disponible directement sur le champ à Beaurieux.
Désireux d'en faire un projet plus large que la vente de légumes, le Trio s'est allié avec d'autres producteurs locaux (pain, bière, ...) en proposant leurs produits à la vente mais il désire aussi aborder une démarche plus sociale en étant ouvert et demandeur d'une part au bénévolat, au stage et à la réinsertion sociale (avec des personnes handicapées par exemple) et d'autre part en voulant propager la culture et les valeurs qui sont les leurs.

 >*"Ce qui nous tient le plus à cœur, expliquent François & Sébastien, c’est la « Vie » sous toutes ses formes: de la biodiversité de notre site de culture à la santé des mangeurs, en passant par la vitalité de nos légumes, les rapports conviviaux producteurs-consommateurs, et notre propre bien-être professionnel... Du coups nous avons choisi de baser notre modèle sur la dynamisation de la vie du sol, qui est la base même de tout ce système! C’est une collaboration harmonieuse et fructueuse entre l’Hommes et la Nature; On ne se situe pas dans une logique d'exploitation de la terre "* 
 Phrase tirée de la description de leur projet sur [Facebook]((https://www.facebook.com/pg/TrioGrelinette/about/?ref=page_internal))<br>

#### Processus métier actuel

* Un mail est envoyé deux fois par semaine (juste avant les deux jours de récoltes respectifs) à environ 400 personnes faisant partie de la « mailing list ». Ce mail contient le lien vers un "Google Form" permettant au client de commander ses légumes, ainsi que le lien vers une "Google Sheet" en lecture seule qu'il peut consulter une fois la commande réalisée afin de s'assurer que sa commande est passée. Le client peut commander jusqu'à 10h le jour de la récolte (mercredi et vendredi). 
* Sur le champ, les récoltes sont faites entre 9h et 12h le mercredi et le vendredi en fonction des commandes qui se trouvent sur la "Google Sheet" partagée.
* Le mercredi les commandes sont livrées à un point de dépôt sur Louvain-La-Neuve (le magasin Oxfam) où le client peut aller chercher sa commande et récupérer un ticket qui lui indique combien il doit payer par virement. Le vendredi la commande est à aller chercher "sur le champ" à Beaurieux. Le paiement se fait alors en cash ou, sur demande du client, par virement.
* Il est aussi possible de ne pas faire de commande et d'aller acheter des légumes le vendredi directement sur place,  et faire son choix en fonction des stocks restants. 
* Il est possible de venir aider bénévolement le Trio sur le terrain pour réaliser certains travaux.
* Le Trio est en réflexion par rapport à cette façon de fonctionner et désire expérimenter un système de forfait à prix personnalisés afin de faciliter la gestion des commandes et de leur garantir un revenu plus stable en début d'année. Une réunion avec les clients se tiendra le 27 janvier 2018. Plus d'informations sont disponibles sur l'évènement [Facebook](https://www.facebook.com/events/153561091961144/).

#### Problématiques

* La production de légumes est dépendante de facteurs externes parfois capricieux (la météo) et la production est "instable" dans le sens où elle varie avec les saisons (on ne fait pas tout pousser, n'importe quand) ce qui rend l'offre et la demande elle aussi relativement instable. De plus, il est nécessaire de faire 2 jours de ventes par semaine pour pouvoir écouler la production qui risque de trop (maturer) d’arriver trop vite à maturation et ainsi garantir la fraicheur du produit. <br>
Ces deux contraintes **obligent à avoir une gestion de stock hyper dynamique et souple**, ce qui est pour l'instant géré en changeant 2 fois par semaine les produits disponibles dans le "Google Form" envoyé aux consommateurs.

* La liste des newsletters est gérée avec une simple liste de contact dans Gmail. Ceci empêche d'envoyer certaines choses à toute cette liste en même temps (le formulaire est envoyé sous forme de liens), car cela passerait pour du spam. **La gestion de ceux qui veulent rester dans cette liste et qui veulent la quitter est très fastidieuse car cela se fait au cas par cas, par demande active du client et à travers l'interface de Gmail.**<br>
À terme, ils aimeraient pouvoir gérer facilement un mail "automatisé" et régulier qui rappellerait aux gens de commander chaque semaine et trouver un moyen facile et efficace pour envoyer des mails plus élaborés et plus ponctuels à leurs clients.

* La plupart des outils qu'ils utilisent doivent **être utilisables facilement et efficacement sur mobile** notamment dû au fait qu'ils sont souvent sur les champs ou en itinérance.

* Au niveau paiement, c'est assez lourd pour l'instant pour le Trio d'aller **vérifier à chaque fois tous les virements** pour s’assurer que tout le monde a payé. De plus, le prix du panier n'est déterminé qu'à la récolte. Le prix de certains légumes dépend en effet parfois du poids (ex: potiron).

* Le seul point d'ancrage en ligne du Trio se trouve pour l'instant sur Facebook. Cela ne colle pas à leur philosophie, ils aimeraient devenir **indépendants des grosses structures comme Google et Facebook.**

* La gestion des bénévoles voulant venir aider au champs se fait aussi sur base d'une « mailing list ». Nos gestionnaires  voudraient simplifier et clarifier le processus pour qu'il soit **plus facile de voir comment les aider et les contacter ** 
* Le Trio a aussi comme philosophie d'éduquer/sensibiliser autour de leur projet. Pour ça il aimerait **proposer et partager du contenu** en lien avec leur activités.
    * actus du projet
    * articles sur l'agriculture
    * recettes
    * ...

#### Solutions
##### Besoins fonctionnels
Ces besoins sont dérivés directement des problématiques exprimées juste avant. 

* Une présence en ligne indépendante pour exposer du contenu et héberger un outil de commande pour les utilisateurs. Qu'ils soient réguliers ou occasionnels.

* Un outil "mobile first" de gestion des stocks pour le Trio.

* Un moyen de gérer les mails/newsletters efficacement et dans le respect du client

##### Cadres et références 

Pour aborder ce travail, il y a plusieurs axes que nous voudrions intégrer dans la conception et la réalisation du projet. Ceux-ci ont été bien accueilli par le Trio, ils rejoignent leur philosophie : 

* **l'éco-conception** : Sensibilisé à cela de par notre cours de "Déontologie et RSE" donné par Madame Hecquet et intéressé par la protection de l'environnement en général, nous aimerions penser et réaliser ce projet autour de l'écoconception en ayant comme référence principale le livre de Frédéric Bordage : "Eco-conception web : les 115 bonnes pratiques". Toutes ne sont pas applicables telles quelles pour tous les projets (certaines par exemple concernent des technologies en particulier), l'idée est d'en faire une sélection principale et dynamique (susceptible d'évoluer) comme "cadre" à suivre pour le projet. 
* **l'accessibilité web** : A nouveau, c'est un concept qui nous a été présenté dans le cadre du cours de Madame Hecquet, auquel nous aimerions accordés de l’importance. Celui-ci rentre parfaitement dans la philosophie du Trio qui souhaite minimiser les barrières entre les gens et toucher le plus de monde possible. Le cadre à respecter pour cette partie sera composé notamment des recommandations du site www.anysurfer.be (dont nous avons pu recevoir des intervenants en classe) ainsi que des recommandations du [WAI](https://www.w3.org/WAI/) (Web Accessibility Initiative), initiative du W3C rassemblant des exemples et bonnes pratiques en la matière.
*  **le RGPD** : La dernière contrainte/référence à envisager pour ce projet concerne l’aspect légal  concernant les activités d’une entreprise en ligne. Nous pensions (le Trio et moi), qu'il serait intéressant de travailler sous la contrainte du RGPD qui entrera en vigueur à partir du 25 mai 2018. En effet nous serons amenés à collecter et effectuer des traitements sur des données à caractère personnel, sujet du RGPD. Comme référence, nous utiliserons principalement les  documents fournis lors de la formation reçues à l'EPHEC sur le sujet par Monsieur Gobert, juriste. 

##### Besoins informatiques
*Un url où le service de commande pourra être disponible. 
    * *triogrelinette.be* est encore disponible.
* Un hébergement web 
    * Européen, pour garantir la législation européenne sur les données privées.
    * Le plus proche possible, pour limiter l'empreinte environnementale du site en réduisant le trajet des données.
    * De type PaaS. L'idée est de pouvoir se concentrer sur le software sans devoir maintenir le hardware en cas de panne. La contrepartie est la baisse de contrôle sur certaines fonctionnalités du serveur (mise en cache, ...).
    * ex : Clever-cloud (France), Combell (Hollande), Ovh (France).
* Un site web.
    * Les technologies utilisées pour le « backend » dépendront notamment de la solution d'hébergement, j'aimerais cependant travailler en Nodejs si possible.
    * Pour le frontend  j’aimerais apprendre à utiliser la librairie React.
* Une base de données pour gérer le stock des légumes et les utilisateurs inscrits.
    * La technologie utilisée dépendra elle aussi de la solution d'hébergement trouvée, préférence pour PostgreSQL ou, dans une autre approche, NoSQL qu’il serait intéressant de découvrir. 
* Une application « mobile first » afin de manipuler la DB et gérer le stock de légumes.
    * Nous pensons développer une web app mobile (Progressive Web App) dans un premier temps et voir par la suite si une application native (Android) se justifie.

#### Rétroplanning
Nous voudrions  travailler sous forme de sprint régulier (2 semaines), afin d'éviter de devoir prévoir des choses à trop longs termes de façon irréalistes pour qu'à la fin de chaque sprint, un retour soit fait et des ajustements soit pris sur des éléments concrets. Nous imaginions, si possible rencontrer mon client toutes les deux semaines. Nous pensions également (aussi) ménager des espaces pour rencontrer l'utilisateur final et lui présenter le produit afin de bénéficier de ses retours.
Ce planning est présenté à titre indicatif et pourra subir des changements au cours du quadrimestre en fonction de l'avancée du projet ou des priorisations du client.

**JANVIER**
* **24** : *Défense technique* 
* **27** : Rencontre client

**FEVRIER**
* **4** : Décision finale Solution d'hébergement 
* **17** : 
    * Site disponible en ligne
    * Base de données prête à l'emploi
    * Base de données modifiable via une interface fonctionnelle
* **18** : Rencontre client

**MARS**
* **3** : 
    * Fonctionnalité de commande implémentée
    * Interface commande esthétisée (UI/UX)
* **4** : Rencontre client + prévoir un retour utilisateur
* **6** : *Rencontre avec le rapporteur* 
* **17** :
    *  Inscription à la newsletter fonctionnelle
    *  Solution gestion des mails et newsletter
    *  Ecran pour gestion stock et gestion commande sur l'app mobile
* **18** : Rencontre client
* **24** : *mail d'avancement au rapporteur*
* **31** : 
    * Gestion stock et commande fonctionnelle sur l'app mobile 
    * Espace tampon pour éventuel retard

**AVRIL**
* **1** : Rencontre client + deuxième retour utilisateur si besoin
* **14** : 
    * app mobile "esthétisée" (UI/UX)
    * Solution de gestion de paiements proposée
* **24**: *Remise document 2*
* **28** : 
    * Gestion de paiement implémentée en fonction des solutions choisies
    * Solution d'ajout de contenu statique proposée
* **29** : Rencontre client

**MAI**
* **12** : Ajout de contenu implémenté en fonction des solutions choisies
* **13** : Rencontre client finale (envisager le futur, ce qui a été, pas été, ...)
* **24** : Rapport écrit terminé + partie pratique finie 
* **-> 30** : Relectures
* **31** : Impressions finales

**JUIN**
* **5** : *Dépôt TFE*
* **18** : *Défense TFE*
