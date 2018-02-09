# Utiliser Docker
## Mise en place du serveur avec la distribution Debian
Utilisation de l'image de Debian GNU/Linux 9.3<br/>
Importer l'image avec la commande : `docker pull debian`<br/>
Démarrer Debian : `docker run --name Debian2 -p 80:80 -t -i debian /bin/bash`<br/>
Cette image peut être modifiée puis sauvegardée a un état personnalisé.<br/>Une copie de l'image est proposée en local depuis /home/seo/<br/><br/>
Tutoriel Docker sur le wiki de Vision du web : [Installer et utiliser Docker](https://www.visionduweb.eu/wiki/index.php?title=Ajouter_Docker_sur_GNU_Linux)

# Supprimer conteneurs et images
Commencer avec un système propre si vous êtes un nouvel utilisateur de Docker.<br/>
Arrêter et supprimer les conteneurs et les images.<br/>
Importer l'image de sauvegarde proposée en local.<br/>
En cas de mauvaises manipulations, recommencer cette étape de suppression et d'import.

## Vérifier l'état des conteneurs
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
Le conteneur conserve les modifications effectuées sur la base de données.<br/>
<br/>
Voir plus bas pour la procédure de sauvegarde.<br/><br/>
Optimiser la sauvegarder du conteneur - TODO.<br/>
Ici, quelques lignes sont modifiées dans la base de données MariaDB.<br/>
Le commit du conteneur et la sauvegarde de l'image ajoutent 200Mo à l'image.<br/>
persistance         latest              beeb2be0d826        40 seconds ago      974MB<br/>
<none>              <none>              f4e36cb1884b        3 days ago          781MB

### Mise à jour de l'image par défaut Docker debian
`apt update`<br/>
`apt upgrade`

### Installation du paquet cURL
`apt install php5-curl`

### Modifier la page d'accueil du serveur LAMP
Les fichiers du site par défaut une fois connecté à l'image Docker : `cd /var/www/html`<br/>
Lister les fichiers : `ls`<br/><br/>
Ajouter maintenant les scripts php nécessaires.<br/><br/>
Tester si cURL est bien activé avec un script PHP dans le fichier curl.php<br/>
touch curl.php<br/>
nano curl.php<br/>
`<?php`<br/>
`echo 'Curl : ', function_exists('curl_version') ? 'Enabled' : 'Disabled'`<br/>
`?>`

## Sauvegarde de l'image Docker modifiée
Commiter le conteneur Docker LAMP (PHP5) et cURL pour générer un état à sauvegarder.<br/>
Ouvrir à nouveau le terminal pour ne pas être dans le shell Docker de l'image.<br/>
Identifier le conteneur a commiter avec la commande : `docker ps -a`<br/>

`docker ps -a`<br/>
`CONTAINER ID | IMAGE | COMMAND ...`<br/>
`479cd5744ea8 | c1d0dc8367a4 | "/run.sh" ...`<br/>

Lancer le commit du conteneur avec la commande type : `docker commit -a "Auteur" -m "message optionnel" <ID du conteneur ou nom> <Tag à donner à l'image>`<br/><br/>
Lancer le commit du conteneur avec la commande :<br/>
`docker commit -a "kalamity" -m "sauvegarde" 479cd5744ea8 lamp`
<br/><br/>
Trouver le nom ( ou l'id ? ) de l'image a sauvegarder avec la commande : `docker images -a`<br/>

`docker images -a`<br/>
`lamp | latest | 4eedb51afd9b | 3 minutes ago | 913MB`<br/>
`none | none | c1d0dc8367a4 | 11 days ago | 787MB`<br/>

Sauvegarder l'image Docker LAMP et cURL<br/>
`docker save -o /home/seo/lamp-curl.tar lamp`

# Vérifier le fonctionnement du serveur
Des scripts pour vérifier le fonctionnement du serveur sont partagés dans le dossier hello.