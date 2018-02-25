Ce fichier reprends ce qui sera présenté auc lient ce lundi et les retours qu'il aura sur : 
* les Use-case diagram
* la priorisation des scénarios
* ce qui doit être conservé en DB
* le choix d'hébergement 

### Questions
* Le système d'abonnement est-il lancé ? 
    * oui, assez de monde ... 
    * vous proposez des offres payer l'année(9mois), par 3 mois ou par mois  
* Quid de mailchimp ? c'etait quoi le probleme ?  
    * tres bien mais compliqué d'envoyer depuis un smartphone ...
    * bypasser la limite d'ovh avec mailchimp ??? 
    * alternative ??? 
* url ??
    * triogrelinette.be ??? => seb ok , françois ? 

### Use-case diagram

>*red/prioritaire => green/plus secondaire* 
>[![Use-case diagram](../assets/use__case__diagram.png)](https://www.draw.io/?state=%7B%22ids%22:%5B%221LLYx_hrMLAKnEsHzOqmiS4JOkIN7E0hq%22%5D,%22action%22:%22open%22,%22userId%22:%22109687627086400616319%22%7D#G1LLYx_hrMLAKnEsHzOqmiS4JOkIN7E0hq)

À partir de ce use case diagram et de la priorisation on va réaliser des scénarios précis des prochaines fonctionnalité à mettre en place (a faire valider par le client)

### Priorisation
Dans cette partie il faut vraiment envisager les priorités dans le sens de ce qui soulagerait le plus le trio dans l'état actuel (en prenant en compte l'ordre technologique bien sure)
Je privilégierais **la fidélisation des clients actuels** avant **l'ouverture à d'autres** (ce qui veut simplement dire qu'on développe les outils actuels avant de développer l'image et la pub du trio).

1. hébergement web (voir plus bas) en gardant en tête le problème des mails
2. que l'utilisateur puisse commander via la plateforme
3. que le trio puisse gérer le stock de légume via une application 
4. Avoir un espace de découverte du projet en ligne perso. 
5. pouvoir gérer les mails => newsletter ou l'utilisateur est capable de s'enregistrer et se désenregistrer au besoin. 
6. Que le trio puisse gérer plus facilement les payements des commandes


### DB
>*red/prioritaire => green/plus secondaire* 
>[![Schéma entité association](../assets/EA.PNG)](https://www.draw.io/#G1enLtqL9xnNlhnSGTLdcf_eH-Qm3MhNg1)
* Quels infos sont demandées (actuellement) à l'utilisateur qui veut commander ? sont-elles toutes nécessaires ? (#RGPD)
* Quels infos doit-on connaitre à propos des légumes pour commander ? poids ? ... Quelles sont les infos proposées aux clients pour la commande de légumes pour 'linstant ? 

### Hébergement
Nous travaillons avec trois contraintes principales : 
* RGPD
* green-it
    * datacenter européen
* de plus, volonté de ne pas se préoccuper du maintien du hardware
    * hébergement web (!= vps)

#### OVH
* kimsufi / pro
    * https://www.ovh.com/fr/hebergement-web/

* Attention mail + de 200 par jour !!!!! 
* checker les offres mails seuls ( ovh )
* 
#### ComBell
* essential https://www.combell.com/fr/hebergement/hebergement-web/specifications

#### Clever-cloud
* probleme: inconnue du prix ...


Gestion de stock facililtée (en effet on ne récolte que ce qui a été commandé, plus de légumes en frigo etc ...)

But du bazar: Plus de monde dans les commandes !!
* communication
* logistique des commandes


A la commande, il est demandé :
    * nom
    * prénom
    * mail
    * lieu de dépot 

A la commande :
    * nom
    * photo 
    * unité de commande (kilo/piece)
    * description / facon de le cuisiner 
    * 