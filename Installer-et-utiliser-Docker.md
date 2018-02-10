# 0- Installer et utiliser Docker
## Installer Docker sur Debian Stretch 9
Docker est déjà installé sur la machine virtuelle. Cette étape est facultative.<br/>
Dans le dossier `installation` voir le script `0-installer-docker.sh`<br/>
[Ce script est utilisé pour installer Docker sur l'hôte Debian Stretch 9](https://raw.githubusercontent.com/ZerooCool/Linux-Search-Engine-Optimisation/master/installation/0-installer-docker.sh).

# 1- Vérifier l'état des conteneurs
Si vous n'avez pas importé l'image de Debian, aucun conteneur n'est présent.<br/>
Vérifier si des conteneurs présents sont arrêtés : `docker ps -a`<br/>
Vérifier si des conteneurs présents sont démarrés : `docker ps`

## Stopper et supprimer des conteneurs
Se connecter en super utilisateur : `su`<br/>
Saisir le mot de passe de l'utilisateur root : OptimisationSEO<br/>
Stopper tous les conteneurs avec la commande : `docker stop $(docker ps -a -q)`<br/>
Supprimer tous les conteneurs existants avec la commande : `docker rm $(docker ps -a -q)`<br/>

## Supprimer toutes les images existantes
Supprimer toutes les images existantes avec la commande <code>docker rmi $(docker images -q)</code>

## Supprimer conteneurs et images
Commencer avec un système propre : arrêter et supprimer les conteneurs et les images.<br/>
Dans le dossier `installation` voir le script `1-supprimer-conteneurs-et-images.sh`<br/>
[Ce script arrête et supprime les conteneurs et les images](https://raw.githubusercontent.com/ZerooCool/Linux-Search-Engine-Optimisation/master/installation/1-supprimer-conteneurs-et-images.sh).

# 2- Importer l'image Docker de Debian
Utilisation de l'image de Debian GNU/Linux 9.3<br/>
Dans le dossier `installation` voir le script `2-importer-image-debian.sh`<br/>
[Ce script est utilisé pour importer l'image Docker de Debian Stretch 9.3](https://raw.githubusercontent.com/ZerooCool/Linux-Search-Engine-Optimisation/master/installation/2-importer-image-debian.sh).

## Utilisation générale
Importer une image Docker, démarrer l'image, gérer le conteneur depuis son shell.<br/>
Importer l'image avec la commande : `docker pull debian`<br/>
Démarrer Debian : `docker run --name Debian -p 80:80 -t -i debian /bin/bash`<br/>
Installer les paquets nécessaires depuis le shell du conteneur.

# 3- Installer le serveur web dans le conteneur
Dans le dossier `installation` voir le script `3-installer-le-serveur-dans-le-conteneur.sh`<br/>
[Ce script est utilisé pour installer le serveur web depuis le shell du conteneur](https://raw.githubusercontent.com/ZerooCool/Linux-Search-Engine-Optimisation/master/installation/3-installer-le-serveur-dans-le-conteneur.sh).

## Modifier la page d'accueil du serveur LAMP
Les fichiers du site par défaut une fois connecté à l'image Docker : `cd /var/www/html`<br/>
Lister les fichiers : `ls`<br/><br/>
Ajouter maintenant les scripts php nécessaires.<br/><br/>
Tester si cURL est bien activé avec un script PHP dans le fichier curl.php<br/>
touch curl.php<br/>
nano curl.php<br/>
`<?php`<br/>
`echo 'Curl : ', function_exists('curl_version') ? 'Enabled' : 'Disabled'`<br/>
`?>`

# Vérifier le fonctionnement du serveur
Des scripts pour vérifier le fonctionnement du serveur sont partagés depuis le dossier [hello](https://github.com/ZerooCool/Linux-Search-Engine-Optimisation/tree/master/hello).

# 4- Installer Joomla!

Ajouter le script.

# Sauvegarde de l'image Docker
Sauvegarder l'image de Debian Stretch 9 Apache2 PHP7.0 MariaDB PHP7.0-cURL Joomla 3.8.5<br/>
`docker ps -a`<br/>
`docker commit -a "zer00cool" -m "Hello Joomla" 9c6dd58f7ea8 debian-stretch-joomla-3.8.5-fr`<br/>

`docker images -a`<br/>
`docker save -o <chemin> <id ou nom de l'image>`<br/>
`docker save -o /home/seo/joomla.tar f4e36cb1884b`

# Importer la sauvegarde locale de l'image
L'image basée sur Debian comprend également :<br/>
Apache2 PHP7.0 PHP7-cURL MariaDB PHPMyAdmin Joomla.<br/><br/>
Le chemin de l'image sur la machine virtuelle : /home/seo/debian.tar<br/>
Importer l'image avec la commande : `docker load -i /home/seo/debian.tar`<br/>
La console affiche le message suivant : `Loaded image ID:<br/>
sha256:f4e36cb1884bd396485cffe426908fe3d27af4d8b1f6f95aa41f8057efc22cd0

## Afficher les images disponibles
Afficher les images disponibles avec la commande : `docker images`<br/>
La console affiche le message suivant :<br/>
`REPOSITORY | TAG | IMAGE ID | CREATED | SIZE`<br/>
`none | none | f4e36cb1884b | 11 days ago | 787MB`

## Entrer dans le shell de l'image
`docker run --name Debian -p 80:80 -t -i f4e36cb1884b /bin/bash`<br/>
La console affiche le message suivant :<br/>
`f74baae0d858645a5ffe9a8a0547d822a138aced1cd9bb41f11d58f4bc7cd120`<br/>Relancer le serveur :<br/>
`service apache2 restart`<br/>
`service mysql restart`<br/><br/>
Saisir localhost depuis le navigateur devrait afficher la page d'accueil du serveur Apache2.<br/>
(Redémarrer le navigateur pour supprimer l'historique permet de rafraîchir la page localhost.)

Si `exit` la même commande ne permet pas de relancer le serveur car le nom Debian existe déjà.<br/>
Utiliser `docker ps -a` pour lister les conteneurs<br/>
Entrer dans le conteneur avec `docker exec -ti <nom ou ID du container> /bin/bash`<br/>
Le conteneur conserve les modifications effectuées sur la base de données.

## Optimiser la sauvegarder du conteneur
Ici, quelques lignes sont modifiées dans la base de données MariaDB.<br/>
Le commit du conteneur et la sauvegarde de l'image ajoutent 200Mo à l'image.<br/>
persistance         latest              beeb2be0d826        40 seconds ago      974MB<br/>
<none>              <none>              f4e36cb1884b        3 days ago          781MB<br/>

Optimiser la sauvegarde des données en utilisant les volumes.<br/>
A suivre !

# Bibliographie
Le tutoriel Docker du wiki de Vision du web : [Installer et utiliser Docker](https://www.visionduweb.eu/wiki/index.php?title=Ajouter_Docker_sur_GNU_Linux)