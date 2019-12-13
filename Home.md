# Contexte

Dans le cadre d'un module enseigné à l'ESIEA j'ai été ammené à devoir concervoir et développer une application mobile pour un terminal Androïd.

Le projet devait incomporer les points suivants :
* utilisation de fragments
* appel à une API REST
* attention au design
* utilisation avancée de Git
* diverses fonctionnalités au choix

# Mon Projet

Bien que les projets soient libres et qu'il aurait été tout a fait possible d'incorporer des fonctionnalités n'ayant aucun liens les unes des autres, j'ai choisit de rester autour du thème du voyage, et de développer une application en gardant ce thème à l'esprit pour justifier les fonctionnalités implémentés.

## Network

![network](https://githubimage.000webhostapp.com/GeoInfos/network.png)

# Mon Application

Dans cette partie je vais vous expliquer brièvement les différentes fonctionnalités de mon application, ainsi qu'une petite User Story afin de justifier son développement (en lien avec le thème du voyage)

## Navigation Drawer

Il s'agit du moyen de navigation entre les fragments, j'ai préféré utiliser un Navigation Drawer plutôt qu'un Bottom Navigation Bar par simple soucis esthétique (j'aime bien l'effet de glissement du menu). 

![navigation drawer](https://githubimage.000webhostapp.com/GeoInfos/navigation_drawer.jpg)

## Map Preview

C'est un preview de Google Map, la carte s'affiche dans un fragment, des fonctionnalités basiques y sont disponibles, on a la possibilité de zoomer, se déplacer sur la carte, avoir accès à des points d'intérêts etc... L'idée est de pouvoir naviguer sur la carte du monde (lien avec mon thème fixé) et ainsi implémenter une fonctionnalité originale.

![map](https://githubimage.000webhostapp.com/GeoInfos/map.jpg)

## API Listview Items

L'API REST que j'ai choisi d'utiliser est restcountries (https://restcountries.eu/), elle fournit différentes informations sur les pays du globe, comme par exemple la capitale d'un pays, son nombre d'habitants, etc... 
Elle colle parfaitement avec le thème que je me suis fixé. Sur ce Fragment on vient récupérer la liste des pays et différents informations que l'on vient stocker. Pour des raisons de lisibilité, j'ai choisit d'afficher uniquement le nom des pays, si l'on souhaite obtenir plus d'informations sur un pays il suffit de cliquer sur l'item.

![api listview](https://githubimage.000webhostapp.com/GeoInfos/api.jpg)

## More item infos

Ce fragment est directement lié avec celui décrit précédement (API Listview Items), d'autant plus qu'il n'est pas accessible via le menu, il est créer lors de la selection d'un item (pays), et permet d'obtenir plus d'informations sur celui-ci : Capitale, Région, Population. Le design cette page est très simple, mais remplit parfaitement son rôle.

![item infos](https://githubimage.000webhostapp.com/GeoInfos/item_infos.jpg)

## Picture Preview

Ici, dès lors que l'on sélectionne ce fragment via le Navigation drawer, l'APN du téléphone se met en marche, nous laissant la possibilité de prendre une photo, de la reprendre si elle ne nous convient pas, ou d'annuler la prise de photo. Si une photo est prise, elle est enregistrée et affichée sur le preview du fragment (de manière plutôt compressée comme on peut le voir la sur la capture ci-dessous).
L'idée était que l'utilisateur puisse sauvegarder des moments clefs de ses voyages, de garder un souvenir !

![photo preview](https://githubimage.000webhostapp.com/GeoInfos/photo.jpg)

## Customizable Text to speech

La dernière fonctionnalité que j'ai choisi d'implémenter peut être utile pour les personnes avec des difficultés de communication, on a la possibilité d'éditer le texte à prononcer et de le faire lire par la fonction de synthèse vocale d'Androïd.

![text to speech](https://githubimage.000webhostapp.com/GeoInfos/text_to_speech.jpg)

# Apprentissages

Etant partis en semestre à l'étranger l'an passé, je n'ai pas suivi le module de programmation mobile de l'an passé.
Aborder ce projet fut donc quelque chose de totalement nouveau, d'un point de vu environnement de travail, langage, architecture...

De manière assez naturelle je dirais que l'ensemble des fonctionnalités que j'ai pu implémenter ici ont étés de grandes découvertes :

* Appel à une API Rest
* Utilisation de l'API Google Map et affichage de celle ci sur un mobile
* Architecture à base de Fragments
* Environnement de travail Androïd Studio
* Utilisation de la caméra d'un smartphone
* Manipulation de Données
* Utilisation de la synthèse vocale d'Androïd
* Quelques notions de UI (Material Design)
* Maitrise avancée de Git