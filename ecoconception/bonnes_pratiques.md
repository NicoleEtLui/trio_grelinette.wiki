
Ces bonnes pratiques ont guidé tout le développement du projet, de l'analyse à la construction. Si une règles n'est pas cochée c'est soit qu'une relecture du code doit être faite pour vérifier son implémentation, soit qu'elle s'est révélée non pertinente au cours du projet.

Ces recommandations sont tirées du livre écrit par Frédéric Bordage :
> BORDAGE, Frédéric avec la contribution de BORDAGE Stéphane et CHATARD Jérémy. Éco-conception web / les 115 bonnes pratiques. Doper son site et réduire son empreinte écologique. 2e édition, Paris, Eyrolles, 2015, 168 pages.

### Conception
- [x] n° 1 : Éliminer les fonctionnalités non essentielles
- [ ] n° 4 : Préférer la saisie assistée à l'autocomplétion
- [x] n° 6 : Favoriser un design simple , épuré et adapté au web
- [ ] n° 11 : Choisir les technologies les plus adaptées
- [x] n° 12 : Utiliser un framework ou développer sur mesure
### Templating
- [x] n° 16 : Externaliser les CSS et JavaScript
- [ ] n° 18 : Préférer les glyphes aux images
- [ ] n° 20 : Redimensionner les images en dehors du navigateur
- [ ] n° 21 : Éviter d'utiliser des images bitmap pour l'interface (choix du format de l'image)
- [ ] n° 22 : Optimiser les images vectorielles
- [x] n° 23 : Découper les css (critical CSS)
- [x] n° 26 : Préférer les CSS aux images
- [ ] n° 29 : Utiliser les notations CSS abrégées
- [ ] n° 30 : Toujours fournir une CSS print
### Code client
- [ ] n° 33 : valider le code JS
- [ ] n° 35 : Utiliser les opérations primitives
- [ ] n° 37 : Privilégier les variables locales
- [ ] n° 38 : Privilégier les fonctions anonymes
- [ ] n° 48 : Éviter les animations JS/CSS couteuses
### Code serveur
- [ ] n° 54 : Choisir un format de données adapaté
- [ ] n° 68 : Ne pas appliquer inutilement de valeurs aux variables
- [ ] n° 69 : Utiliser la simple quote au lieu du guillemet
- [ ] n° 71 : Éviter d'effectuer des requêtes SQL à l'intérieur d'une boucle
- [x] n° 73 : Ne jamais écrire de SELECT * FROM
- [ ] n° 75 : Utiliser des procédures stockées
### Hébergement
- [ ] n° 76 : Optimiser les images bitmaps
- [ ] n° 77 : N'utiliser que les portions indispensables des librairies JS et CSS
- [ ] n° 78 : Minifier les fichers CSS
- [ ] n° 78 : Minifier les fichers JS
- [ ] n° 84 : Choisir un hébergeur "vert"
- [ ] n° 87 : Utiliser des serveurs virtualisés
- [ ] n° 98 : Ne pas générer de page 404
- [ ] n° 107 : mettre en cache les réponses ajax
### Contenu
- [ ] n° 111 : N'utiliser que des adresses e-mail double opt-in
- [ ] n° 112 : préférer le texte brut au HTML (en cas d'email)
- [ ] n° 114 : Adapter les textes aux Web