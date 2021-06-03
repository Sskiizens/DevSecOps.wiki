## Schéma de l'application

![appli_web_schéma](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/appli_web_sch%C3%A9ma2.png)

L'application comprend 3 parties principales qui sont Main, Admin et Frontend, nous allons détaillé chacun d'eux.

## L'appli Main

Cette partie de l'application concerne la partie utilisateur. N'importe qui est censé pouvoir y accéder. Ici les utilisateurs verront les photos de notre site ainsi que leur titre.
Cette application est basé sur le framework python [flask](https://flask.palletsprojects.com/en/2.0.x/). Cela nous permet de développer l'application facilement notamment avec des simplification au niveau de l'intéraction avec notre BDD, avec le frontend et avec les différents appels API qui ont lieu entre nos deux applis backend. Il n'était pas nécessaire de prendre deux framework différents mais cela permet de mettre en avant un point important du microservice: il permet l'utilisation de différents technologies au sein de chaque service et/ou conteneur car ces derniers sont indépendants.

Cette appli se décompose en 3 conteneurs:

1. Conteneur db

Ce conteneur, qui contient un mysql, sert de base de données pour l'appli main. Il contiendra donc une liste des images du site pour pouvoir les afficher ensuite.

2. Conteneur backend

3. Conteneur queue 