# Utiliser Docker
## Mise en place du serveur LAMP (PHP5)
Utilisation de la distribution Ubuntu 14.04.5 LTS avec l'image Docker tutum/lamp<br/>
Importer l'image avec la commande : `docker pull tutum/lamp`<br/>
Démarrer LAMP : `docker run -d -p 80:80 -p 3306:3306 tutum/lamp`<br/>
Cette image peut être modifiée puis sauvegardée a un état personnalisé.<br/><br/>
Tutoriel Docker sur le wiki de Vision du web : [Installer une image Docker LAMP](https://www.visionduweb.eu/wiki/index.php?title=Ajouter_Docker_sur_GNU_Linux#Installer_une_image_Docker_lamp)

Inutile de reproduire l'import de l'image tutum/lamp<br/>
Une copie de l'image est proposée en local depuis /home/seo/

## Utiliser une image Docker Debian
docker pull debian

Passer le tutoriel de tutum/lamp vers celui pour Debian.

# Vérifier l'état des conteneurs
Si vous n'avez pas importé l'image de tutum/lamp, aucun conteneur n'est présent.<br/>
Vérifier si des conteneurs présents sont arrêtés : `docker ps -a`<br/>
Vérifier si des conteneurs présents sont démarrés : `docker ps`

## Stopper et supprimer des conteneurs
Se connecter en super utilisateur : `su`<br/>
Saisir le mot de passe de l'utilisateur root : OptimisationSEO<br/>
On stop tous les conteneurs avec la commande : `docker stop $(docker ps -a -q)`<br/>
On supprime tous les conteneurs existant avec la commande : `docker rm $(docker ps -a -q)`<br/>
En cas de mauvaises manipulations, arrêter et supprimer les conteneurs existants.

## Supprimer toutes les images existantes
Supprimer toutes les images existantes avec la commande <code>docker rmi $(docker images -q)</code>

# Importer la sauvegarde locale de l'image
L'image est basée sur tutum/lamp (PHP5) et comprend également cURL qui a été ajouté.<br/>
Le chemin de l'image sur la machine virtuelle : /home/seo/lamp-mysql-php5-curl.tar<br/>
Importer l'image avec la commande : `docker load -i /home/seo/lamp-mysql-php5-curl.tar`<br/>La console affiche le message suivant : `Loaded image ID: sha256:c1d0dc8367a439adae33c00ccb0bed8e2411e8b1e61f9a2e35ca278a32644bb0`

## Lancer l'image
Voir toutes les images disponibles avec la commande : `docker images`<br/><br/>
`docker images`<br/>
La console affiche le message suivant :<br/>
`REPOSITORY | TAG | IMAGE ID | CREATED | SIZE`<br/>
`none | none | c1d0dc8367a4 | 11 days ago | 787MB`<br/><br/>
Lancer l'image :
`docker run -d -p 80:80 -p 3306:3306 c1d0dc8367a4`<br/>
La console affiche le message suivant :<br/>
`479cd5744ea8c820584164297e16842afedbcd613062b20d904cfd1ff1ab8026`<br/><br/>
Saisir localhost depuis le navigateur devrait afficher la page d'accueil du serveur LAMP.<br/>
Je supprime l'historique du navigateur pour forcer la page localhost au redémarrage du navigateur.

## Entrer dans le shell de l'image
Voir tous les conteneurs démarrés et les ids de status associés avec la commande : `docker ps`<br/><br/>
`docker ps`<br/>
La console affiche le message suivant :<br/>
`CONTAINER ID | IMAGE | COMMAND | ...`<br/>
`479cd5744ea8 | c1d0dc8367a4 | "/run.sh" | ...`<br/><br/>
Entrer dans le shell de l'image :<br/>
`docker exec -it 479cd5744ea8 bash`<br/>
La console affiche le message suivant :<br/>
`root@479cd5744ea8:/#`

### Mise à jour de l'image Docker LAMP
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