Maintenant que nous avons définit les différents types d'outils de sécurité, nous allons montrer comment installer quelques outils spécialisés qui vous permettront de tester la sécurité de votre application, mais également d'avoir une premiére approche de chaque type d'outil et de son fonctionnement. Nous ne rentrerons pas dans les détails des configurations des outils.

//

**Attention, en aucun cas l'implémentation de ces outils signifie que vous avez un niveau de sécurité suffisant. Ils nécessitent d'être adaptés à votre infrastructure et configurés par des professionels de la sécurité. L'utilisation de ces outils n'engage que vous**

//

# Tests de sécurité 

## Mise en place test SAST

### Pour le code python

Nous avons mit en place un SAST de code python du nom de [Bandit](https://github.com/PyCQA/bandit). 
L'installation se déroule de la facon suivante, on va créer un répertoire qui contient un environnement virtuel sur lequel on va installer bandit. Il faudra donc démarrer l'environnement virtuel pour lancer bandit:
```
mkdir bandit
cd bandit
sudo apt-get install python3-venv
python3 -m venv bandit-env
source bandit-env/bin/activate
pip3 install bandit
```
On peut ensuite lancer des scans sur nos fichiers/répertoires qui contiennent du python pour qu'une analyse static ai lieu:
```
bandit -r votre/path/appli_web/
```
On obtiendra alors un rapport contenant les différentes erreurs, failles... ainsi que leur criticité.
Un exemple d'output sera:

![output_bandit](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_output_bandit.jpeg)

### Pour le Javascript

Il est plus difficile de trouver des SAST pour le JS, certains outils open-source peuvent se réveler intéressants, mais la complexité du java script fait qu'il est nécessaire de faire des configurations manuelles complexes. Un outil qui nous semble adapter est [ESLint](https://eslint.org/). Nous allons expliquer comment l'installer mais laisserons à chacun le soin de le configurer lui-même si il le souhaite:
```
cd path/appli/.../react-crud
npm install eslint --save-dev
npx eslint --init
```
Ces commandes permettent d'installer le module ESLint. L'installation vous demandera de répondre à plusieurs questions sur l'application que l'on souhaite analyser. Une fois l'installation réalisée, un fichier de configuration _.eslintrc_ avec l'extension correspondant à votre choix de configuration sera créé, c'ets ici qu'il faudra inscrire les configurations du SAST, il est ensuite le l'éxecuter avec la commande:
```
npx eslint filename.js
```

## Mise en place test DAST

Nous allons utiliser un DAST qui est pré-installé sur kali. C'est [Nikto](https://github.com/sullo/nikto). Dans tous les cas, l'installation ne prend qu'une ligne. Il suffit ensuite que l'on lance des scans sur les URLs que l'on souhaite tester:
```
sudo apt-get install nikto
nikto -h [votreURL]
```
Vous aurez alors un output avec différents tests. Nikto n'est pas le meilleur DAST, mais il est open source et simple d'utilisation, il permettra donc de vous familiariser avec ce type d'outil. 
L'output de nikto ressemble à cela:

![output_nikto](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_ouput_nikto.jpeg)


