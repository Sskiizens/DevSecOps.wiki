Nous allons ici détaillé les processus que nous avons mit en place pour analyser la sécurité de notre application.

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
