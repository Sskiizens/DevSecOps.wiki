# Welcome to the DevSecOps wiki!

## Intro

Le but de cette page est d'expliquer l'application liée à ce repository. Il y aura à la fois des explications sur l'application et son fonctionnement, les technologies utilisées, l'installation et la mise en route de l'application, mais également sur le DevOps/DevSecOps, ses origines, son rapport avec l'application, et ce qu'il permet de faire en terme de software engineering.

## Le DevOps/DevSecOps

###  Le DevOps

Le DevOps est un concept hérité des méthodes agiles, aujourd'hui bien connues dans le monde de l'entreprise notamment grâce à scrum, une méthode de management qui s'est répandue dans le monde entier et qui a permit de démocratiser 'l'agilité' dans les entreprises.
En effet le DevOps reprend les concepts de management hérités de l'agile manifesto comme la flexibilité dans les décisions prises pour un projet, le partage des responsabilités, etc... (pour plus de détail voir [l'agile manifesto](https://agilemanifesto.org/)).
Mais ce fameux DevOps à poussé le concept à l'extrême. A l'origine une simple contraction de Développeurs et Opérationnels pour montre la fin du cloisonement de ces deux spécialités clés du développement logiciel, il a ensuite vu sa définition devenir un vrai phénoméne de mode, qui regroupe aujourd'hui les définitions d'origines mais qui fait également référence à des technologies (conteneurs, pipeline CI/CD...) et des méthodes de travail (pair-programming, amélioration continue...).

### Le DevSecOps

Le DevSecOps quant à lui, reprend l'ensemble des ùéthodes, techniques et outils associés au DevOps mais en rajoutant un aspect sécurité aux projets. On ne parle pas ici simplement d'un pôle sécurité au sein de l'entreprise mais bien cybersécurité au sens large, on retrouve le security by design avec des développeurs qui sont formés aux bonnes pratiques de codages et qui réalises des tests de sécurité sur leur code, de modéle zéro-trust, de sécurisation des infrastructure avec de la redondance, du chaos monkey ou encore une supervision/hypervision de l'ensemble des environnements. Suvent suel quelques une de ces pratiques suffisent à se donner le nom de DevSecOps et à s'assurer un niveau de sécurité convenable sans pousser vers le trou budgétaire.

## L'application

### Pourquoi cette application ?

Cette application est là pour servir de modéle et de cobaye pour ceux qui veulent se lancer dans le DevOps. L'application à été pensé pour reprendre un grand nombre de concept clé du DevOps (api, conteneur, BDD, microservice...) permettant ainsi de se rendre compte de ce que peut être une application réalisé selon les méthodes DevOps et avec les technologies associées.

### Schéma de l'application

![appli_web_schéma](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/appli_web_sch%C3%A9ma2.png)

L'application comprend 3 parties principales:

* L'appli Main

Cette partie de l'application concerne la partie utilisateur. N'importe qui est censé pouvoir y accéder. Ici les utilisateurs verront les photos de notre site ainsi que leur titre.
Cette appli se décompose en 3 conteneurs:

> 1. Conteneur db

> Ce conteneur, qui contient un mysql, sert de base de données pour l'appli main. Il contiendra donc une liste des images du site pour pouvoir les afficher ensuite.

2.  








