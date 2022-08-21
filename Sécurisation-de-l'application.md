# Analyse de la sécurité

## Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code : son transfert du vps au navigateur du client, l'intégrité des données rentré par l'utilisateur.
- Pour la DB : son accès, les utilisateurs avec des droits élevé, Données sensibles. 
- Pour le Serveur : port, connexion , utilisateurs. 

## Risques
l'intégrité des données rentré par l'utilisateur : 
Le pirate pourrait faire des injections sql cela pourrait endommager la base de donnée, effacer des utilisateur ou pire des produits et ou commandes. La probabilité de cette attaque est assez importante au vu du nombre de robots actifs.

transfert du code du vps au navigateur du client : 

Le pirate pourrait lire ou intercepter les échanges du client avec le serveur. Au vu du nombre de robot la probabilité est assez élevé.

Intrusions en base de données : 

 Les robots de pays étranger sont la principale menace à cela. La probabilité est assez élévé. L'impact d'une tel attaque serait de voir des données de la db supprimer. voir les informations des clients utilisé à mauvais escient. L'impact de cette attaque sur le travail du client pourrait être très grave si il perdait par exemple ses commandes.

Accès à un utilisateurs de haut niveaux : 

 L'accès à un tel utilisateur pourrait être dangereux en cas d'attaque. Ou de fausse manipulation de la part du boulanger. Il pourrait supprimer des données essentiel au fonctionnement de la boulangerie. 

Données sensibles : 

Si quelqu'un s'introduit dans la base de donnée, il peut avoir accès aux données sensibles et les utiliser par la suite. Cette attaque peut être dangereuse car le pirate pourrait réutiliser ces données  

Les ports d'accès : 
limité les plages d'accès au pirates. Donc limité le nombre de choix qu'ils ont pour attaquer. Si un pirate arrivait à rentrer, il pourrait détruire le site ou en tirer des informations.

écoute de la connexion entre l'ordinateur et le vps : 

Avec une connexion sans ssh le pirate pourrait lire les échanges entre le programmeur et le vps. Pour ensuite avoir accès au vps.

utilisateurs : 

Le pirate pourrait vouloir rentrer dans le vps avec un des utilisateurs par défaut. Il pourrait alors effectué tout ce qu'il veut si il est connecté avec un utilisateur à haut droit.

trafic réseau : 

le vps pourrait être soumit à du trafic indésirable. 

## Contre-mesures

l'intégrité des données rentré par l'utilisateur : django élimine de lui même les tentatives d'injections sql. Mais de plus il faut en amont laisser le moins de possibilité au utilisateurs en générales de pouvoir rentré des données qui ne serait pas corrects.

transfert du code du vps au navigateur du client : mettre en place HTTPS, pour ce faire il faut installer certbot afin de demander un certificat. Ce qui permet de crypté les données transférée entre l'utilisateur et le serveur du site web.

Intrusions en base de données : Mot de passe fort.

Accès à un utilisateurs de haut niveaux :  Réduire le plus possible les utilisateurs avec de haut droits. Et utiliser un mot de passe très compliqué.

Données sensibles non cryptées : Django crypte de base les mots de passes des utilisateur ce qui les rends irrécupérable.

Les ports d'accès : mettre en place un par feu limitant au strict minimum les ports ouverts. Pour ce faire il faut utiliser ufw. Définir les ports auxquels on veut donner l'accès en écriture et ou en lecture. Enfin rendre ufw actif

connexion SSH : Installer une connexion ssh. sur le vps afin sécurisé notre connexion au serveur. Pour se faire il faut se rendre dans e fichier `etc/ssh/ssh_config` et modifié les bons paramètres. Il faut aussi configurer le nombre d'essai total de connexion en ssh que nous avons mit ici à trois avec la commande `maxretry = 3` Voici les commandes pour activer ssh, lui définir son port, lui définir un filtre, définir son chemin pour les logs et le nombre d'essaie maximale 
```
[sshd]
 enabled = true
 port = 222
 filter = sshd
 logpath = /var/log/auth.log
 maxretry = 3
```

utilisateurs : Mise en place de Fail2ban avec un bantime de 8h ce qui va permettre de réduire le nombre d'attaque brut force car à chaque essai non validé, le pirate se verra attendre 8h avant de pouvoir réessayé.

Mettre un temps de validité d'un client inactif. Grâce à l'ajout d'un `client alive intervale de 180 seconde`. Ce qui permet de déconnecté toute personne qui ne serait plus active pendant 3 min sur le vps.  Désactivez l'utilisateur root. Utiliser des mots de passes fort.

trafic réseau : Mettre en place un par-feu. Ce par-feu doit laissé l'accès à la connexion ssh et au port du site web. Ce par feu est mis en place grâce aux commande `sudo ufw allow ssh`. On va permettre au parfeu d'ouvrir le port 222 et on va changer la config ssh pour dire à ssh de tourner sur 222. 
```
sudo ufw default allow outgoing
sudo ufw default deny incoming
sudo ufw allow ssh
sudo ufw enable
```


## Suivi de la sécurisation
Mettre à jour son vps. apt update et apt upgrade.
Ne donnez à personne ses codes d'accès.

La surveillance et la maintenance serait dans un premier temps effectuer par un membre du groupe de façon menstruelle. Et ensuite serait voué à être automatisée.

allez voir les logs. Vérifier si les données en base de données sont correct. Mettre en place un système de monitoring.

# Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

# Cadre légal

## Contraintes légales

Le site web nécessite un compte utilisateur. Django de par son architecture gère cela. Il nous faut donc appliqué un RGPD à notre site. 
Le site est apparenté à un site de vente. Il faut un cadre générale de vente. 

## Mise en oeuvre de ces contraintes

Pour la RGPD un cookie demande à l'utilisateur d'accepter l'application de la RGPD européenne.
Pour les conditions générales de ventes, une page est mise à disposition de l'utilisateur. Elle lui explique toutes les conditions appliquées au site web.

# Bilan
Nous pensons que la sécurisation est assez bien étant donné la [note reçue](https://www.ssllabs.com/ssltest/analyze.html?d=www.boulangerie.domaineprojetadmin.ovh&latest)
[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]
