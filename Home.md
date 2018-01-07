ABDOU Chafin
KOUYOU Essohanam
SOREL Quentin

# Cahier d'avancement du projet de data vizualisation
## Différentes étapes du projet
### Novembre 2017
 * Constitution du groupe
  * Recherche de sujet et de données
      - Selection des données taxi de new york city 
      - Sélection de sujet: etudier la distance moyenne, les zones les plus visitées a new york
  * Changement de données et de sujet
     - Selection des données enregistrées avec des capteurs a melbourn city
     - Sujet: amélioration de la visualisation existante en ajoutant des données météo, des evenements et une 
     visualisation a base de cercles montrant la difference du nombre de personnes sur un lieu 
  * Premieres esquisses de visualisation:

   ![esquisse 1](https://github.com/EssohanamKouyou/dataviz_melbournCity/blob/master/dataviz_1.png)

  * Rédaction de l'article partiel expliquant le projet 

### Décembre 2017
 * Retour sur les peer review
    - réduire la proportion de la fenêtre météo par rapport à la map
    - permettre à l'utilisateur de naviguer de station en station de manière interactive (clique de souris sur la map)
    - remplacer l'onglet data par un slider, permettant de sélectionner une tranche temporelle. 
    - ajouter une visualisation des flux
    - intégrer les événements mondains
    - ajouter un gradient de couleur sur vos points en fonction de l'état de la station : si la densité diminue fortement, 
       légèrement, ..., augmente fortement).
 * Suggestions retenues
     - réduction de la partie météo par rapport à la map
     - remplacer l'onglet data par un slider, permettant de sélectionner une tranche temporelle.
 * Suggestions non retenues
     - Ajout du gradient de couleur (les enregistrements étant faits a des endroits précis(position des capteurs)
      Il n'est pas très utile d'utiliser cette option, de plus les cercles montrent déjà la densité de la station) 
 * Recherche des données météo
 * Finalisation du sujet: 
      
### indications du projet

* Commencer par recuperer chaque 2 mois des données météo sur une annee
* ne pas faire la navigation par heure ,par journee calculer la somme des personnes .
* cartogramme ....???
* commencer comme ça puis étendre
* possibilité de faire un prétraitement des données en langage voulu.

On a  choisi de representer la densité de personnes présentes avec des cercles afin de bien voire les differences en fonction des lieux

* Création de la Map
On est parti avec l'idée de base de faire une map sous forme de cartogramme. On s'est documenté sur le sujet puis on a fini par abandonner cette idée car la forme "un peu gonflée " du cartogramme ne permet de bien visualiser les personnes présentes au niveau des capteurs. En effet les cercles tendent à se superposer ce qui créé une visualisation difficile.

La seconde principale étape a été l'utilisation d'une map de google que l'on a récupéré sur un site nommé snazzymaps (voire https://snazzymaps.com) .

* Création des cercles de densité
     Nous avons opté de pour une génération des cercles sur la map avec la fonctionnalité Marker / Overlay. Cependant on s'est retrouvé confrontés à certaines difficultés comme eviter la regénération de la map à la création des cercles de densité à une heure précise (ça a été dur de faire en sorte que quandon clique sur une heure précise la carte se recrée)


### Décembre 2017

* Création de la page githubPages et intégration du code qui jusqu'à présent était fait sur blockBuilder
* Finalisation de l'article
* Ajout des esquisses 






https://gist.github.com/qsorel/24cc5bb4ec6e921eea43075f70e686a8

Welcome to the dataviz_melbournCity wiki!

