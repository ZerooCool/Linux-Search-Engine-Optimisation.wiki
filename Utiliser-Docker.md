# Utiliser Docker
## Mise en place du serveur Lamp (PHP5)
Importer l'image avec la commande : docker pull tutum/lamp<br/>
Démarrer lamp : docker run -d -p 80:80 -p 3306:3306 tutum/lamp<br/>
Cette image peut être modifiée puis sauvegardée a un état personnalisé.<br/>
Tutoriel Docker sur le wiki de Vision du web : [Installer une image Docker Lamp](https://www.visionduweb.eu/wiki/index.php?title=Ajouter_Docker_sur_GNU_Linux#Installer_une_image_Docker_lamp)

Inutile de reproduire l'import de l'image tutum/lamp<br/>
Une copie de l'image est proposée en local depuis /home/seo/

# Vérifier l'état des conteneurs
Si vous n'avez pas importé l'image de tutum/lamp, aucun conteneur n'est présent.<br/>
Vérifier si des conteneurs présents sont arrêtés : docker ps -a<br/>
Vérifier si des conteneurs présents sont démarrés : docker ps

## Stopper et supprimer des conteneurs
Se connecter en super utilisateur : su<br/>
Saisir le mot de passe de l'utilisateur root : OptimisationSEO<br/>
On stop tous les conteneurs avec la commande : docker stop $(docker ps -a -q)<br/>
On supprime tous les conteneurs existant avec la commande : docker rm $(docker ps -a -q)
<br/>
En cas de mauvaises manipulations, arrêter et supprimer les conteneurs existants.

# Importer la sauvegarde locale de l'image
L'image est basée sur tutum/lamp (PHP5) et comprend également cURL qui a été ajouté.<br/>
Le chemin de l'image sur la machine virtuelle : /home/seo/lamp-mysql-php5-curl.tar<br/>
Importer l'image avec la commande : docker load -i /home/seo/lamp-mysql-php5-curl.tar<br/>La console affiche le message suivant : Loaded image ID: sha256:c1d0dc8367a439adae33c00ccb0bed8e2411e8b1e61f9a2e35ca278a32644bb0

## Se connecter à l'image
Voir toutes les images disponibles avec la commande : docker images<br/>

REPOSITORY | TAG | IMAGE ID | CREATED | SIZE<br/>
none | none | c1d0dc8367a4 | 11 days ago | 787MB

docker run -d -p 80:80 -p 3306:3306 c1d0dc8367a4<br/>
La console affiche le message suivant : <br/>
479cd5744ea8c820584164297e16842afedbcd613062b20d904cfd1ff1ab8026<br/><br/>
Saisir localhost depuis le navigateur devrait afficher la page d'accueil du serveur LAMP.

## Entrer dans le shell de l'image
Voir tous les conteneurs démarrés et les ids de status associés avec la commande : docker ps<br/>


CONTAINER ID | IMAGE | COMMAND | CREATED | STATUS | PORTS | NAMES<br/>
479cd5744ea8 | c1d0dc8367a4 | "/run.sh" | 3 minutes ago | Up 3 minutes | 0.0.0.0:80->80/tcp, 0.0.0.0:3306->3306/tcp | objective_northcutt


docker exec -it 8d876406448a bash<br/>
Mise à jour de l'image Docker LAMP cURL : update upgrade<br/>
Installation du paquet php5-curl
<br/><br/>
Les fichiers du site par défaut une fois connecté à l'image Docker : /var/www/html# ls<br/><br/>Maintenir le serveur et le site local.<br/>Ajouter des scripts php ...

## Sauvegarde de l'image Docker modifiée
Commiter le conteneur Docker Lamp (PHP5) et cURL pour générer un état à sauvegarder.<br/>
Identifier le conteneur a commiter avec la commande : docker ps -a<br/>
Lancer le commit sur le conteneur avec la commande : docker commit -a "Auteur" -m "message optionnel" <ID du conteneur ou nom> <Tag à donner à l'image>
<br/><br/>
Sauvegarder l'image Docker avec Lamp MySQL PHP5 cURL<br/>
Trouver l'id de l'image a sauvegarder avec la commande : docker images -a<br/>
docker save -o /home/seo/lamp-mysql-php5-curl.tar c1d0dc8367a4