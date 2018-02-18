Ce fichier reprends ce qui sera présenté auc lient ce lundi et les retours qu'il aura sur : 
* les Use-case diagram
* la priorisation des scénarios
* ce qui doit être conservé en DB
* le choix d'hébergement 

### Questions
* Le système d'abonnement est-il lancé ? 
* francais ou anglais ?
* Quid de mailchimp ? c'etait quoi le probleme ?  

### Use-case diagram

>*red/prioritaire => green/plus secondaire* 
>[![Use-case diagram](../assets/use__case__diagram.png)](https://www.draw.io/?state=%7B%22ids%22:%5B%221LLYx_hrMLAKnEsHzOqmiS4JOkIN7E0hq%22%5D,%22action%22:%22open%22,%22userId%22:%22109687627086400616319%22%7D#G1LLYx_hrMLAKnEsHzOqmiS4JOkIN7E0hq)

À partir de ce use case diagram et de la priorisation on va réaliser des scénarios précis des prochaines fonctionnalité à mettre en place ( a faire valider par le client)

### Priorisation
Dans cette partie il faut vraiment envisager les priorités dans le sens de ce qui soulagerait le plus le trio dans l'état actuel (en prenant en compte l'ordre technologique bien sure)
Je privilégierais **la fidélisation des clients actuels** avant **l'ouverture à d'autres** (ce qui veut simplement dire qu'on développe les outils actuels avant de développer l'image et la pub du trio).

1. hébergement web (voir plus bas)
2. pouvoir gérer les mails => newsletter ou l'utilisateur est capable de s'enregistrer et se désenregistrer au besoin. 
3. que l'utilisateur puisse commander via la plateforme 
4. que le trio puisse gérer le stock de légume via une application 
5. Que le trio puisse gérer plus facilement les payements des commandes
6. Avoir un espace de découverte du projet en ligne perso. 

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
#### ComBell
* essential https://www.combell.com/fr/hebergement/hebergement-web/specifications

#### Clever-cloud
* probleme: inconnue du prix ...


