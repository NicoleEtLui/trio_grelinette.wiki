# Résumé de la rencontre client du 19-02-2018

Cette rencontre fût très utiles à plusieurs niveaux:
* Reprendre contact après une petite période ou stage et pré-stage nous avait tenus un peu à l'écart de ce TFE.
* Observer que le planning des deadlines rendus deux semaines avant étaient bien indicatifs, car déjà dépassé. Nous avons conservés l'espacement de nos rencontres mais avons dû redéfinir les priorités.
* Comme dit plus haut, le principal atout de cette réunion a été de redéfinir les priorités de la demande client et ainsi s'accorder à 100% sur ce qui est important pour le trio et serait donc à faire en premier.
Le travail fait avec eux a en effet pour but de fédérer plus de gens autour du projet, de pouvoir servir plus de nouveaux clients. Le trio désire donc optimiser/automatiser la logistique des commandes pour que cela leur demande moins de travail et que les nouveaux clients puissent découvrir par eux même le projet et le rejoindre sans démarche active du trio.

## Priorités
De cette réflexion en est sorti cet ordre de travail:

1. Que le trio dispose d'un endroit fixe en ligne, rassemblant  un moyen d'inscription à la newsletter et un outil de commande des légumes.
2. Que le trio puisse gérer le stock de légume facilement et dynamiquement, où qu'il soit.
3. Avoir un espace de découverte du projet, en ligne.
-------------------------------------------------------------------------------
4. Améliorer le système de gestion des mails
5. Améliorer la gestion des payements des commandes
6. Gérer les abonnement de manière plus automatisé.

Ici, la distinction est faites entre ce qui est véritablement le cœur de la demande du trio (1,2 et 3), ce qui les aideraient le plus par rapport aux objectifs qu'ils se sont fixés (ce qui n'existe pas encore) et ce qui est améliorable ( ce qui existe déjà mais pourrait être optimiser) (4,5). Dans le cadre de ce TFE, notre attention se portera avant tout sur la résolution technique des 3 premiers points et la réflexion théorique sur les points suivants avec, si l'avancement est bon, l'implémentation des solutions identifiées.

## Use-case diagram

Le use-case diagram présente les différents acteurs interagissant avec le système et les interactions qu'ils peuvent avoir avec lui.

[![use-case diagram](../assets/use__case__diagram.png)](https://www.draw.io/?state={ids:[1LLYx_hrMLAKnEsHzOqmiS4JOkIN7E0hq],action:open,userId:109687627086400616319}#G1LLYx_hrMLAKnEsHzOqmiS4JOkIN7E0hq)

## Gestion des données

### Entité-association

Ce schéma permettra de faire la traduction vers la base de données. Il va sans doute évoluer au fur et à mesure de l'expansion du projet, nous essayerons de ne développer que ce qui est nécessaire, sans vouloir tout prévoir à l'avance mais en essayant de ne pas entraver la potentielle évolution future.

Pour l'instant, dans l'optique de développer les premières fonctionnalités demandées, le schéma prend cette allure-ci :

[![Schéma entité association](../assets/EA_v2.PNG)](https://www.draw.io/#G1enLtqL9xnNlhnSGTLdcf_eH-Qm3MhNg1)

### Relationnel

À partir du schéma entité-association on établit un modèle relationnel, qui sera la reflet de la future base de données.
Les données présentées en vert sont les données jugées "sensibles" par la RGPD et pour lesquels il va falloir justifier l'utilisation, prévenir l'utilisateur et obtenir son accord.

Les champs accompagnés de points d'interrogations sont des champs qui sont à titre indicatif, le trio étant en réflexion sur le moyen et l'utilité de pouvoir donner le prix des légumes à la commande et donc le prix de la commande aussi. Ainsi l'utilisateur pourrait connaitre le prix et régler avant d'aller chercher sa commande.

[![Schéma DB](../assets/relationnel.PNG)](https://www.draw.io/#G1enLtqL9xnNlhnSGTLdcf_eH-Qm3MhNg1)


## Technologies
Afin de réaliser les premières fonctionnalités, nous compte faire une API web, renvoyant des simples résultats en JSON. Résultats mis en forme coté client en React. C'est une technologie que je travaille en ce moment et que j'aimerais appliquer dans un projet personnel.

### Fonctionnalités
> Que le trio dispose d'un endroit fixe en ligne, rassemblant  un moyen d'inscription à la newsletter et un outil de commande des légumes.
### Hébergement
Pour l'hébergement, nous pensions partir sur l'offre "kimsufi" de OVH qui rentre dans la philosophie du projet par son coté "léger" et "juste ce dont on a besoin". Nous pensons qu'avec 1Go d'espace de stockage nous pouvons nous débrouiller. Même si le site hébergera un bon nombre de photos, 1Go représente environ 1000 photos 1Mo , ce qui est beaucoup plus que de nécessaire, la taille des photos web est moindre en général. L'idée de travailler avec un challenge en plus d'occuper le moins d'espace possible nous plait beaucoup car en plein dans l’optique « green-it ». De plus, si on passe à la gamme du dessus, quel que soit le fournisseur (Combell et ovh ont été les deux retenus), on change de gamme de prix bien sûr mais surtout on se retrouve avec beaucoup trop d'espaces (respectivement 50 et 100Go), et ce gaspillage nous semble aller à l'encontre de la philosophie du projet.

![ovh_kimsuffi](../assets/ovh_kimsuffi__detail.PNG)
![ovh_kimsuffi](../assets/ovh_kimsuffi__detail--2.PNG)

### Back-end
Du à la solution d'hébergement choisie, nous allons travailler en php et nous travaillerons avec [slim php](https://www.slimframework.com/), un framework léger et puissant pour créer une API web restful.
### front-end
Nous aimerions travailler en React. Vraiment léger, il permet une gestion de l'application du rendu du côté client et de façon modulaire et puissante. Librairie js, il semble pouvoir la rendre compatible avec une api php relativement facilement.


## Conclusion

Nous pensons qu'il est précieux d'avoir pu cibler et comprendre au mieux les besoins du trio afin de ne pas se lancer trop hativement dans la réalisation de choses qu'il n'aurait pas eu besoin. Cependant nous pensons qu'il est temps de mettre les bouchées double pour avancer plus concrètement maintenant que le problème est cerné et que des fonctionnalités claires se dessinent.