# Application de gestion d'une ludothèque.

Le but de ce projet est de réaliser une application dans le but de valider une stack technique.

## Front-End
L'application sera séparée entre un front en angular 6 avec boostrap pour la gestion du responsive design.
Le projet est https://github.com/jginguene/ludotheque-angular

Dans un second temps, ionic sera utilisé pour tester le passage sous android.

## Back-End
Dans le back, les données seront stockée dans une instance MySql situé dans Amazon RDS.
Les accès à la base de données se font via Spring data qui simplifie la configuration d'hibernate.

Le projet est https://github.com/jginguene/ludotheque-rest/.
Il faut lancer la classe AppApplication.java.
Le serveur se lance sur le port 8280 (changeable via server.port dans application.properties).

la doc des web services est consultable via swagger à l'url localhost:8280:/swagger-ui.html
![](https://github.com/jginguene/ludotheque-rest/blob/master/doc/swagger.PNG)




Après 

Le déploiement de l'application se fera sur un serveur Amazon.
Il reste à étudier Amazon Registry pour stocker directement des images docker.



