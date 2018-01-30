# Utiliser Docker
## Mise en place du serveur Lamp PHP5 MySQL
Importer l'image avec la commande : docker pull tutum/lamp<br/>
Démarrer lamp : docker run -d -p 80:80 -p 3306:3306 tutum/lamp<br/>
Cette image peut être modifiée puis sauvegardée a un état personnalisé.<br/>
Tutoriel Docker sur le wiki de Vision du web : [Installer une image Docker Lamp](https://www.visionduweb.eu/wiki/index.php?title=Ajouter_Docker_sur_GNU_Linux#Installer_une_image_Docker_lamp)

Inutile de reproduire l'import de l'image tutum/lamp<br/>
Une copie de l'image est proposée en local depuis /home/seo/

# Vérifier l'état des conteneurs
Il n'y a aucun conteneur Docker de chargé au démarrage de la machine virtuelle SEO Kalamity.<br/><br/>
Vérifier si des conteneurs sont arrêtés : docker ps -a<br/>
Vérifier si des conteneurs sont démarrés : docker ps

## Stopper et supprimer des conteneurs
Si vous avez chargé l'image de tutum/lamp, vous pouvez la supprimer.<br/>
Se connecter en super utilisateur : su<br/>
Ajouter le mot de passe de l'utilisateur root : OptimisationSEO<br/>
On stop tous les conteneurs avec la commande : docker stop $(docker ps -a -q)<br/>
On supprime tous les conteneurs existant avec la commande : docker rm $(docker ps -a -q)

## Importer la copie de l'image proposée en local depuis /home/seo/
Réimporter l'image Docker avec Lamp MySQL PHP5 cURL : docker load -i /home/seo/lamp-mysql-php5-curl.tar

## Se connecter à une image Docker
Voir toutes les images disponibles avec la commande : docker images<br/>
docker run -d -p 80:80 -p 3306:3306 8d876406448a

## Entrer dans le bash de Nginx avec l'id de status du conteneur
Voir tous les conteneurs démarrés et les ids associées avec la commande : docker ps<br/>
docker exec -it 8d876406448a bash<br/>
Mise à jour de l'image Docker Lamp MySQL PHP5 curl : update upgrade<br/>
Installation du paquet php5-curl
<br/><br/>
Les fichiers du site par défaut une fois connecté à l'image Docker : /var/www/html# ls<br/><br/>Maintenir le serveur et le site local.<br/>Ajouter des scripts php ...

## Sauvegarde de l'image Docker modifiée
Commiter le conteneur Docker avec Lamp MySQL PHP5 cURL pour générer l'état à sauvegarder.<br/>
Identifier le conteneur a commiter avec la commande : docker ps -a<br/>
Lancer le commit sur le conteneur avec la commande : docker commit -a "Auteur" -m "message optionnel" <ID du conteneur ou nom> <Tag à donner à l'image>
<br/><br/>
Sauvegarder l'image Docker avec Lamp MySQL PHP5 cURL<br/>
Trouver l'id de l'image a sauvegarder avec la commande : docker images -a<br/>
docker save -o /home/seo/lamp-mysql-php5-curl.tar c1d0dc8367a4