# Création d'un pipeline CI/CD sous gitlab-ci

Il est bien sur important que l'on crée un pipeline CI/CD pour notre application. La finalité sera simplement de faire un commit sur notre repository gitlab, suivre l'évolution des étapes du pipeline, et si tout se passe bien, avoir notre modification de code intégré automatiquement en production. 

## Migration du projet vers gitlab

Certains s'étonne sans doute de ce changement de technologie. La raison est simple, gitlab-ci est extrémement puissant, de plus cela me permet de garder le code de base clean car vous allez voir que l'intégration de notre application va nécessiter quelques modifications de code source. 

Choix personnel, je vais implémenter chaque microservice comme un projet indépendant, ainsi ils auront tous leur pipeline et pourront être modifiés indépendaments. 

Commencez par vous créer un compte gitlab, je ne peux pas le faire pour vous et il faudra simplement adapter l'URL de votre projet gitlab.
Vous allez ensuite créer 3 projets syr gitlab que l'on nommera:
- appliPython_admin
- appliPython_frontend
- appliPython_main
Maintenant que nous avons nos projets, il va falloir pusher le code correspondant, pour cela on va pull l'ensemble du projet github, puis initialiser un repository git dans chaque microservice avant de le push dans le projet correspondant:
```
mkdir app_web
cd app_web
git init
git pull https://github.com/Sskiizens/DevSecOps.git
cd admin
git init --initial-branch=main
git remote add origin https://gitlab.com/sskiizens/appliPython_admin.git //Mettez votre url de projet sinon vous pushez sur mon git
git add .
git commit -m "Initial Commit"
git push -u origin main
cd ../main
git init --initial-branch=main
git remote add origin https://gitlab.com/sskiizens/appliPython_main.git //Mettez votre url de projet sinon vous pushez sur mon git
git add .
git commit -m "Initial Commit"
git push -u origin main
cd ../react-crud
git init --initial-branch=main
git remote add origin https://gitlab.com/sskiizens/appliPython_frontend.git //Mettez votre url de projet sinon vous pushez sur mon git
git add .
git commit -m "Initial Commit"
git push -u origin main
```
Bravo, vous avez maintenant 3 projets contenant chacun un mciroservice qui constitue votre application.

Passons maintenant à l'intégration.

## Création Pipeline Admin