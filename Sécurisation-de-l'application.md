# Analyse de la sécurité

## Biens à protéger 
### Le code
**Disponibilité :**
-  Seules les personnes autorisées doivent y avoir accès

**Confidentialité**
- Le code est réservé au développeurs et Authentification JWT
- Les ressources ne sont pas modifiées de manière frauduleuse.

**Intégrité :** 
- consiste à garantir que seuls les logiciels autorisés s’exécuteront dans le système. Les logiciels non autorisés présentent différents risques pour les entreprises 

 ### Pour la DB  
**Disponibilité**
- Seules les personnes authentifié et qui sont autorisées doivent y avoir accès.

**Confidentialité**
- Les ressources ne sont pas modifiées de manière frauduleuse.

**Intégrité**  
- La fiabilité et à la crédibilité des données de la base de donnée.

 ### Pour le serveur  

Il faut vérifier que le serveur soit toujours 
- Disponible
- Accessible uniquement sous authentification
- Communication entre les applications ne puissent être lues

## Risques
### Serveur

- Disponibilité: 
    > - Attaque par déni de service (DDOS)
    > - Crash du système
- Intégrité:
    > - Pénétration du système
    > - Accès non autorisé
- Confidentialité
    > - Interception des données


### code 

- SQL Injection 
- Cross Site Scripting
- Cross site request forgery

### données : 
- Données inaccessibles
- Données corrompues
- Données volées

## Contre-mesures
### serveur
- Disponibilité:
    >- OVH met en place un système de mitigation du trafic si une attaque DDOS intervient
     >- Mise en place d’un serveur annexe qui permet de prendre le relais
- Intégrité
     >- Renforcement de la sécurité via une configuration avancée SSH
     >- Authentification uniquement avec une clé
     >- Changement du port SSH
     >- Mise en place d’un bannissement d’IP avec fail2ban
- Confidentialité
     >- Mise en place de HTTPS afin de garantir:
     >- La confidentialité des échanges
     >- l’authentification du serveur
     >- L’intégrité des échanges

### donnée
- Accès sécurisé à la db
- Collecte minimale de données
- Backup

### code 
- Valider les inputs utilisateurs.
- Echappement de caractère spéciaux.
- Compte utilisateurs SQL à accès limité.
- utiliser un framework qui évite les failles xss


# Validation de la sécurité

Afin de tester notre site, nous avons demandé à des amis à nous d'essayer de s'introduire dans notre base de donnée. 

# Cadre légal

## Contraintes légales

Le site web nécessite un compte utilisateur. Django de par son architecture gère cela. Il nous faut donc appliqué un RGPD à notre site. 
Le site est apparenté à un site de vente. Il faut un cadre générale de vente. 

## Mise en oeuvre de ces contraintes

Pour la RGPD un cookie doit demander à l'utilisateur d'accepter l'application de la RGPD européenne.
Pour les conditions générales de ventes, une page est mise à disposition de l'utilisateur. Elle lui explique toutes les conditions appliquées au site web.

# Bilan
Nous pensons que la confidentialité des données est assez bien étant donné la [note reçue](https://www.ssllabs.com/ssltest/analyze.html?d=www.boulangerie.domaineprojetadmin.ovh&latest).
Ce site ne sera que peux consulter et n'a pas de grand intérêt à être hacker. En effet les informations utilisateurs rentrés sont déjà très certainement pour la grande majorité dans des bases de données hacker. Ce qui ne les rends plus si sensible. Ensuite même si le pirate venait à supprimer des données, pour les produits de la boulangerie ils seraient vite remis en place. Pour ce qui est de la suppression des commandes, le boulanger reçoit un mail avec chaque commande ce qui rend l'utilisation de la table de commande en base de donnée optionnel. 

Au vu de tout ces paramètres, nous pensons que la sécurisation est convenable pour un site de cette ampleur.
