Nous allons ici détaillé les processus que nous avons mit en place pour analyser la sécurité de notre application à travers les différents types de tests existants.

# Tests de sécurité 

### Définitions SAST

L’audit du code source (SAST) des applications est important si l'on souhaite détecter et corriger leurs vulnérabilités pendant la phase de développement : plus tôt une vulnérabilité est découverte et moins elle sera couteuse à corriger.
Un audit SAST est non intrusif par nature. On peut donc scanner en toute sécurité nos applications les plus critiques sans risque d’impacter leur performance.

Un tel audit permet de détecter un grand nombre de vulnérabilités présentes dans le code source des applications

### Définitions DAST

Un audit dynamique (DAST) consiste à se servir d’un scanner pour interagir avec l’application comme un hacker le ferait sur internet : en envoyant un grand nombre de requêtes malicieuses vers l’application auditée afin d’y trouver des failles.
Un scanner de vulnérabilité DAST permet de détecter un certain nombre de vulnérabilités pouvant être découvertes lors d’un audit de code source (SAST) sans pour autant atteindre la même efficacité.

Là ou un scanner de vulnérabilité DAST se démarque c’est dans sa capacité à découvrir des problèmes de configuration relatifs au serveur web sur lequel est installée l’application.

Un audit DAST est intrusif par nature. Il peut détériorer l'application. Il est donc préférable de scanner dynamiquement une application dans un environnement de pré production.
Si l'on ne dispose pas d’un environnement de pré production, nous conseillons de réaliser un scan DAST léger couplé à un audit de code source (SAST).

De cette manière on découvrira un maximum de vulnérabilités sans pour autant impacter notre application.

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


