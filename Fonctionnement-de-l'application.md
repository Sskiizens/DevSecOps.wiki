//

__Attention, le but de cette partie n'est pas d'entrer dans les détails de chaque ligne de code et d'expliquer ce qu'elles font. Le but est ici que vous apprehendiez le fonctionnement globale de l'application, et que vous aillez une comprehension de la techniques derriére certaines fonctionnalité. Vous ne comprendrez certainement pas tout, le développement étant un métier extrêmement complexe (je ne suis d'ailleurs pas dev je fais cela pour m'amuser sur mon temps libre). Allez fouiller dans les fichiers que j'indique, faites des modifications dans le code pour voir les effets que cela produit et vous pourrez ainsi vous approprier cette application.__

//

Nous allons maintenant faire une démonstration de l'application avec des explicaions sur sur ce qui se passe en frontend/backend sur différentes actions type.

## Affichage de la page admin

Imaginon que l'on souhaite simplement ouvrir la page admin, qui, nous le rappelons, affiche les images qui ont été ajoutés précédemment et propose d'effectuer différentes actions dessus.
On accéde à cette page via l'URL 'http://localhost:3000/admin/products' (vous pouvez remplacer localhost par l'IP qui fait tourner l'application, j'utilise localhost pour faire quelquechose de généralisé):

![image page admin](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki//image_page_admin.jpeg)

Le design de cette page se situe au niveau de l'appli frontend et plus précisement dans le fichier _'react-crud/src/admin/Products.tsx'_. Ce n'est pas le seul fichier, mais on trouvera dedans celui-ci le code HTML des éléments importants de notre page dans une fonction return():

![codeHtml_admin](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_codeHtml_admin.jpeg)

En ce qui concerne l'affichage des images et de leurs caractéristiques, un appel API à lieu pour récuperer l'ensemble des images. L'appel à également lieu dans le fichier _'react-crud/src/admin/Products.tsx'_, mais cette fois, c'ets la petite partie useEffect() qui réalise cet appel:

![useEffect](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_useEffect_admin.jpeg)

N'hésitez pas, entrez l'adresse _'http://localhost:8000/api/products'_ dans votre navigateur et vous verrez que cela vous retourne l'ensemble de vos images et caractéristiques associées.
Le reste de la fonction a simplement pour but de les exploiter correctement et notamment au format json.
Cet appel API fait bien sur réfèrence à notre appli admin, et si on va voir les logs de cette dernière on verra l'appel avoir lieu:

![getAdmin](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_apiCall_getAdmin.jpeg)

## Modification d'une image

Pour la modification d'image, on reste dans la partie admin. La mise en forme reste donc identique pour ce qui est de la page principale. Imaginons que l'on souhaite modifier son produit, on va donc cliquer sur le bouton _'edit'_:

![buttonEdit_admin](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_buttonEdit_admin.jpeg)

Le code de ce bouton dans le fichier _'react-crud/src/admin/Products.tsx'_ est:

![buttonEdit_codeAdmin](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_buttonEdit_codeAdmin.jpeg)

Le fonctionnement est simple, l'activation de ce bouton va nous rediriger vers l'URL, _'https://localhost:3000/admin/products/**id_image**/edit'_. Cet URL, comme les autres, est définie dans le fichier _'react-crud/src/App.tsx'_:

![pathSite](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_pathSite.jpeg)

Ce path est associé au fichier _'react-crud/src/admin/ProductsEdit.tsx'_, qui va donc gérer notre page d'édition d'image qui ressemble à cela:

![modifImage](https://github.com/Sskiizens/DevSecOps/blob/main/ressources_wiki/image_modifImage_Admin.jpeg)


