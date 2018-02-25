# Résumé de la rencontre client du 19-02-2018

Cette rencontre fût très utiles à plusieurs niveaux:
* reprendre contact après une petite période ou stage et préstage nous avait tenus un peu à l'écart de ce TFE.
* observer que le planning des deadlines rendus dexu semaines avant étaient bien indicatifs, car déjà dépassé. Nous avons conservés l'espacement de nos rencontres mais avons pu redéfinir les priorités.
* comme dit plus haut, le principal atout de cette réunion à été de redéfinir les priorités de la demande client et ainsi s'accorder à 100% sur ce qui est important pour le trio et serait donc à faire en premier.
Le travail a en effet pour désir de fédérer plus de gens autour du projet, de pouvoir servir plus de nouveaux clients. Le trio désire donc optimiser/automatiser la logistique des commandes pour que cela leur demande moins de travail et que les nouvexu clients puissent découvrir par eux même le projet et le rejoindre sans démarche active du trio.

## Priorités
De cette réflexion en est sorti cet ordre de travail:

1. Que le trio dispose d'un endroit fixe en ligne, rassemblant  un moyen d'inscription à la newsletter et un outil de commande des légumes.
2. Que le trio puisse gérer le stock de légume facilement et dynamiquement, où qu'il soit.
3. Avoir un espace de découverte du projet, en ligne.
-------------------------------------------------------------------------------
4. Améliorer le système de gestion des mails
5. Améliorer la gestion des payements des commandes
6. Gérer les abonnement de manière plus automatisé.

Ici, la distinction est faites entre ce qui est véritablement le coeur de la demande du trio (1,2 et 3), ce qui les aideraient le plus par rapport aux objectifs qu'ils se sont fixés , ce qui n'existe pas encore et ce qui est améliorable, ce qui existe déjà mais pourrait être optimiser (4,5). Dans le cadre de ce TFE, notre attention se portera avant tout sur la résolution technique des 3 premiers points et la réflexion théorique sur les points suivants avec si l'avancement est bon l'implémentation des solutions identifiées.

## Use-case diagram

Le use-case diagram présente les différents acteurs interagissant avec le système et les interactions qu'ils peuvent avoir avec lui.

[![use-case diagram](../assets/use__case__diagram.png)](https://www.draw.io/?state={ids:[1LLYx_hrMLAKnEsHzOqmiS4JOkIN7E0hq],action:open,userId:109687627086400616319}#G1LLYx_hrMLAKnEsHzOqmiS4JOkIN7E0hq)

## Gestion des données

### Entité-association

Ce schéma permettra de faire la traduction vers la base de données. Il va sans doute évoluer au fur et à mesure de l'expansion du projet, nous essayerons de ne développer que ce qui est nécessaire, sans vouloir tout rpévoir et à l'avance mais en essayant de ne pas entraver la potentielle évolution future.

Pour l'instant, dnas l'optique de développer les premières fonctionnalitées demandées, le schéma prend cette allure-ci :

[![Schéma entité association](../assets/EA_v2.PNG)](https://www.draw.io/#G1enLtqL9xnNlhnSGTLdcf_eH-Qm3MhNg1)

### Relationnel

À partir du schéma entité-association on établit un modèle relationnel, qui sera la reflet de la future base de données.
Les données présentées en vert sont les données jugées "sensibles" par la RGPD et pour lesquels il va falloir justifier l'utilisation, prévenir l'utilisateur et obtenir son accord.

Les champs accompagnés de points d'interrogations sont des champs qui sont à titre indicatif, le trio étant en réflexion sur le moyen et l'utilité de pouvoir donner le prix des légumes à la commande et donc le prix de la commande aussi. Ainsi l'utilisateur pourrait connaitre le prix et régler avant d'aller chercher sa commande.

[![Schéma DB](../assets/relationnel.PNG)](https://www.draw.io/#G1enLtqL9xnNlhnSGTLdcf_eH-Qm3MhNg1)


## Technologies

### Fonctionnalités
### Hébergement
  * ovh kimsuffi
### Back-end
  * slim php
### front-end
  * react / preact ????