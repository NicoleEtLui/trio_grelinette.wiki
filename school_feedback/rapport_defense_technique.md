# Rapport Défense technique de TFE - Martin Petit
## Un service informatisé pour une petite entreprise : *Le trio de la grelinette*

### Lien et repository
* https://github.com/NicoleEtLui/trio_grelinette

### Le trio de la grelinette
Jeune SASPJ située à Mont-Saint-Guibert, *le trio*, incarné par François et Sébastien, produit une large gamme de légumes suivant les saisons avec pour objectif premier le respect de l'envirronement et la recherche de qualité et de naturel dans ce qu'il produit.<br>
Il est possible de commander des légumes sur internet 2 fois par semaine : le mercredi où les commandes sont livrées à un point  de dépot sur Louvain-La-Neuve et le vendredi ou la commande est disponible directement sur le champ à Beaurieux.
Désireux d'en faire un projet plus large que la vente de légumes, le trio s'est allié avec d'autres producteurs locaux (pain, bière, ...) en proposant leurs produits à la vente mais il désire aussi aborder une démarche plus sociale en n'étant ouvert et demandeur d'une part au bénévolat, au stage et à la réinsertion sociale (avec des personnes handicapées par exemple) et d'autre part en voulant propager la culture et les valeurs qui sont les leurs.

 >*"Ce qui nous tient le plus à coeur, expliquent François & Sébastien, c’est la Vie sous toutes ses formes: de la biodiversité de notre site de culture à la santé des mangeurs, en passant par la vitalité de nos légumes, les rapports conviviaux producteurs-consommateurs, et notre propre bien-être professionnel... du coups, nous avons choisi de baser notre modèle sur la dynamisation de la vie du sol, qui est la base même de tout ce système! C’est une collaboration harmonieuse et fructueuse entre Hommes et Nature; On ne se situe pas dans une logique d'exploitation de la terre "* 
 Phrase tirée de la description de leur projet sur [Facebook]((https://www.facebook.com/pg/TrioGrelinette/about/?ref=page_internal))<br>

#### Procéssus métier actuel

* Un mail est envoyé deux fois par semaines (juste avant les deux jours de récoltes respectifs) à environ 400 personnes faisant partie de la mailing list. Ce mail contient le lien vers un "Google form" permettant au client de commander ses légumes, ainsi que le lien vers une "Google Sheet" en lecture seule qu'il peut consulter une fois la commande réalisée afin de s'assurer que sa commande est passée. Le client peut commander jusqu'à 10h le jour de la récolte (mercredi et vendredi). 
* Sur le champ, les récoltes sont faites entre 9h et 12h le mercredi et le vendredi en fonction des commandes qui se trouve sur la "Google Sheet" partagée.
* Le mercredi les commandes sont livrées à un point de dépot sur Louvain-La-Neuve (le magasin Oxfam) ou le client peut aller chercher sa commande et récupérer un ticket qui lui indique combien il doit payer par virement. Le vendredi la commande est à aller chercher "sur le champ" à beaurieux. Le paiement se fait alors en cash ou, sur demande du client, par virement par après.
* Il est aussi possible de ne pas faire de commande et d'aller acheter des légumes le vendredi en fonction des stocks restants. 
* Il est possible de venir aider bénévolement le trio sur le champ pour réaliser certains travaux.
* Le trio est en réflexion par rapport à ce processus métier et désire expérimenter un systéme de forfait à prix personnalisés afin de faciliter la gestion des commandes et de leur garantir un revenu plus stable en début d'année. Une réunion avec les clients se tiendra le 27 janvier 2018, plus d'informations sont disponible sur l'évènement [facebook](https://www.facebook.com/events/153561091961144/).

#### Problématiques

* La production de légumes est dépendante de facteurs externes parfois capricieux (le temps atmosphérique) et la production est "instable" dans le sens où elle est dépendante des saisons (on ne fait pas pousser tout, n'importe quand)ce qui rend l'offre et la demande relativement instable. De plus, il est nécessaire de faire 2 jours de ventes par semaine pour pouvoir écouler la production qui risque de trop maturer et ainsi garantir la fraicheur du produit. <br>
Ces deux contraintes **obligent à avoir une gestion de stock hyper dynamique et souple**, ce qui est pour l'instant gérer en changeant 2 fois par semaine les produits disponibles dans le "Google form" envoyé.

* La liste des newsletter est géré avec une simple liste de contact dans Gmail. Ceci empêche d'envoyer certaines choses à toutes cette listes en même temps (le formulaire est envoyé sous forme de liens), car cela passerait pour du spam. **La gestion de qui veut rester dans cette liste et qui veut en partir est très fastidieuse car cela ce fait au cas par cas par demande active du client et à travers l'interface de gmail.**<br>
A terme, ils aimeraient pouvoir gérer facilement un mail "automatisé" et régulier qui rappelerait aux gens de commander chaque semaine et un moyen facile et efficace pour envoyer des mails plus élaborés et plus ponctuels à leurs clients.

* la plupart des outils qu'ils utilisent doivent **être utilisable facilement et efficacement sur mobile** notamment du au fait qu'ils sont souvent sur le champ ou en itinérance.

* au niveau paiement, c'est assez lourd pour l'instant pour le trio d'aller **vérifier à chaque fois tous les virements** pour être sur que tout le monde a payer. Le problème est aussi que le prix du panier n'est déterminé qu'à la récolte à cause de certains légumes dont le prix dépend du poids (ex: potiron).

* Le seul point d'ancrage en ligne du trio se trouve pour l'instant sur Facebook, cela ne colle pas à leur philosophie, ils aimeraient devenir **indépendant de grosses structures comme Google et Facebook.**

* La gestion des bénévoles voulant venir aider au champ se fait aussi sur base d'une mailing list et ils voudraient simplifier et clarifier le processus pour qu'il soit **plus facile de voir sur quoi il est possible de venir aider et comment les contacter** (ceci tant pour les bénévoles que pour les tiers qui voudraient s'engager avec eux). 

* Le trio a aussi comme philosophie d'éduquer/sensibiliser autour de leur projet, pour ça il aimerait **proposer et partager du contenu** en lien avec leur activités.
    * actus du projet
    * articles sur l'agriculture
    * recettes
    * ...

#### Solutions
##### Besoins fonctionnels
Ces besoins sont dérivés directement des problématiques exprimées juste avant. 

* une présence en ligne indépendante pour exposer du contenu et héberger un outil de commande pour les utilisateurs, qu'ils soient réguliers ou occasionels.

* un outil "mobile first" de gestion des stocks pour le trio.

* un moyen de gérer les mails/newsletters efficacement et dans le respect du client

##### Cadres et références 

Pour aborder ce travail, il y a plusieurs axes que je voulais intégrer dans la conception et la réalisation du projet qui ont été bin accueillies par le trio, rejoignant leur philosophie : 

* **l'éco-conception** : sensibilisé à cela de par notre cours de "Déontologie et RSE" donné par Me Hecquet et interessé par la protection de l'environnement en général, j'aimerais penser et réaliser ce projet autour de l'écoconception en ayant comme réfrence principale le livre de Frédéric Birdage : "Eco-conception web : les 115 bonnes pratiques". Toutes ne sont pas appliquables telles quelles pour tous les projets (certaines par exemple concernent des technologies en particulier), l'idée est d'en faire une sélection principale et dynamique (susceptible d'évoluer) comme "cadre" à suivre pour le projet, sélection disponible sur le [wiki](https://github.com/NicoleEtLui/trio_grelinette/wiki/bonnes_pratiques) github du projet.
* **l'accessibilité web** : à nouveau c'est un concept qui nous a été présenter dans le cadre du cours de Me Hecquet et auquel j'ai tout de suite adhérer. Cela rentre parfaitement dans la philosophie du trio qui souhaite minimiser les barrières entre les gens et toucher le plus de monde possibles. Le cadre à respecter pour cette partie seront les recommandations du site www.anysurfer.be ( dont nous avons pu recevoir des intervenants en classe) et ainsi que les recommandations du [WAI](https://www.w3.org/WAI/) (Web Accessibility Initiative), initiative du W3C rassemblant des exemples et bonnes pratiques.
*  **le RGPD** : comme dernière contrainte/référence avec lesquelles avancé pour ce projet, nous pensions (le trio et moi), qu'il serait intéressant de travailler sous la contrainte du RGPD qui entrera en vigueur à partir du 25 mai 2018. En effet nous serons amené à collecter et effectuer des traitements sur des données à caractère personelles, sujet du RGPD. Comme référence, nous utiliserons principalement les douments fournis lors de la formation reçues à l'EPHEC sur le sujet par M. Gobert, juriste. 

##### Besoin informatiques
* un url ou le service de commande pourra être disponible 
    * *triogrelinette.be* encore disponible
* un hébergement web 
    * européen, pour garantir la législation européenne sur les onnées privées
    * le plus proche possibles, pour limiter l'empreinte environnementale du site en réduisant le trajet des données.
    * de type PaaS, l'idée est de pouvoir se concentrer sur le software sans devoir maintenir le hardware en cas de panne. La contrepartie est la baisse de controle sur certaines fonctionnalités du serveur (mise en cache, ...).
    * ex : clever-cloud (france), combell (france), ovh (france)
* un site web
    * les technologies utilisées pour le back-end dépendront notamment de la solution d'hébergement, j'aimerais travailler en nodejs
    * pour lefront-end j'aimerais apprendre à utiliser la librairie react
* Une base de données pour gérer le stock des légumes et les utilisateurs inscrits
    * la technologie utilisée dépendra elle aussi de la solution d'hébergement trouvée, préférence pour PostgreSQL ou dans une autre approche NoSQL que j'aimerais découvrir. 
* Une application mobile first afin de manipuler la DB et gérer le stock de légumes
    * je pense développer une web app mobile (Progressive Web App) dans le premier temps et voir par la suite si une application native (Android) se justifie.

#### Rétroplanning
J'aimerais travailler sous forme de sprint régulier (2 semaines), afin d'éviter de devoir prévoir des choses à trop long termes de facon irréalistes et qu'à la fin de chaque sprint, un retour soit fait et des ajustements soit pris sur des choses concrètes. J'imaginais, si possible rencontrer mon client toutes les deux semaines. J'aimerais aussi ménager des espaces pour rencontre l'utilisateur final et lui présenter le produit pour avoir des retours
Cet planning est à titre indicatif et pourra subir des changements au cours du qaudrimestre en fonction de l'avancée du projet ou des prioritisations du client.

**JANVIER**
* 24 : *Défense technique* 
* 27 : rencontre client

**FEVRIER**
* 4 : solution d'hébergement + technologie en découlant choisie 
* 17 : 
    * site disponible en ligne
    * base de données prête à l'emploi
    * base de données modifiable via une interface fonctionelle
* 18 : rencontre client

**MARS**
* 3 : 
    * fonctionnalité de commande implémentée
    * interface commande esthétisée (UI/UX)
* 4 : rencontre client + prévoir un retour utilisateur
* 6 : *Rencontre avec le rapporteur* 
* 17 :
    *  inscription à la newsletter fonctionelle
    *  solution gestion des mails et newsletter
    *  écran pour gestion stock et gestion commande sur l'app mobile
* 18 : rencontre client
* 24 : *mail d'avancement au rapporteur*
* 31 : 
    * gestion stock et commande fonctionelle sur l'app mobile 
    * espace tampon pour éventuel retard

**AVRIL**
* 1 : rencontre client + deuxieme retour utilisateur si besoin
* 14 : 
    * app mobile "esthétisée" (UI/UX)
    * solution de gestion de paiements proposées
* 24: *Remise document 2*
* 28 : 
    * gestion de paiement implémentée en fonction des solutions choisies
    * solution d'ajout de contenu statique proposées
* 29 : rencontre client

**MAI**
* 12 : ajout de contenu implémenté en fonction des solutions choisies
* 13 : rencontre client finale (envisager le futur, ce qui a été, pas été, ...)
* 24 : rapport écrit terminé + partie pratique finie (cfr: "definition of done" sur le github du projet)
* -> 30 : relectures
* 31 : impressions finales
**JUIN**
* 5 : *dépot TFE*
* 18 : *défense TFE*