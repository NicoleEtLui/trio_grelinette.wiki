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
* un hébergement web qui combine la fiabilité et la relative proximité pour deux raison : éviter d'être hébergé aux USA ou en dehors de l'Europe afin de bénéficier de garantir la législation Européenne sur la protection des données aux utilisateurs. Deuxièmement la proximité géographique de l'hébergement permet déjà de minimiser le cout envirronementale du site. 
    * [combell](https://www.combell.com/nl/), très bien coté autant en fiabilité qu'en green-it.
* Une base de données pour gérer le stock des légumes et les utilisateurs inscrits
* Une application mobile first afin de manipuler la DB et gérer le stock de légumes

#### Rétroplanning
#### Méthodologie