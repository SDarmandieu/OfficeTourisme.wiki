# Semaine 1
## Lundi
### Produit
- installation dans les locaux , présentations , discussions logistiques et techniques , convention
- pas réussi à bien faire fonctionner vue-leaflet, contrairement à react-leaflet (en dur) qui semble marcher
- choix effectué (sauf si problème ultérieur) : React / Laravel , pour l'app & l'interface admin
- récupérer les coordonnées onclick (pour la future interface admin)

### Prévu
- creuser un peu react-leaflet pour voir si tout sera possible
- discuter avec l'office de tourisme du contenu , de l'ux , des données...

### Problème
- rien d'alarmant actuellement , c'est le début

## Mardi
### Produit
- mise en place d'une mini DB de test avec Laravel pour placer des poi (model controller migration seed factory)
- utilisation du middleware laravel-cors pour résoudre les soucis de cross origin
- création du component modal , et son affichage onclick sur chaque marqueur

### Prévu
- géolocalisation d'user sur la map , avec marqueur et cercle 
- discuter avec Laurent des technos et autres (voir notes diverses)
- ralentir un peu le code
- réfléchir aux maquettes , database , fonctionnalités tout le tintouin en attendant jeudi

### Problème
- rien

## Mercredi
### Produit
- test d'envoi de données de formulaire à l'API , et simple log de ce que le back renvoie
- placer un marqueur pour l'emplacement d' user
- mise à jour toutes les X secondes du marqueur de l'user
- fix des modals 
- cloner en local la DB du projet pédago

### Prévu
- se documenter (turtleDB) pour le offline first
- autre documentation
- regarder un peu le css de leaflet ?

### Problème
- cool

## Jeudi
### Produit
- doc sur IndexedDB et Dexie.js (un wrapper) et tests dans react (à la place de l'api laravel)
- circle autour de l'user 

### Prévu
- voir si un back mongodb , du offline dexie (mongoify ?) peut faire l'affaire
- si oui, s'approprier dexie , voir comment le sync marche entre client et serveur , lire de la doc mongodb

### Problème
- le retour de mongodb

## Vendredi
### Produit
- pas de mongoDB !! le roi est mort ! vive le roi !
- stack technique : 
  - API Laravel (DB sql)  modifiable par l'interface Admin faite en React
  - Appli en React qui fetch deux indexedDB (Dexie.js) . La principale se sync avec l'API , l'autre reste locale
- script pour créer l'indexedDB à partir de l'API

### Prévu
- regarder la mise en cache de fichiers , la pwa 
- faire le point avec l'OT sur les choses produites , et demander des précisions sur le design , le contenu
- regarder la doc Dexie pour effectuer des requêtes
- regarder comment faire des tests sur React , Laravel

### Problème