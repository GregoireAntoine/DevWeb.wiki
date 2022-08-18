# Analyse de la sécurité

## Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code ne pas permettre des injections SQL. Car cela pourrait endommager la base de donnée.
- Pour la DB il faut sécuriser son accès et les données sensible des utilisateurs. Afin que les personnes mal vaillant qui arriverait à s'introduire dans la db ne puisse pas avoir accès à ces éléments sensible. Il faut aussi limité les utilisateurs ayant des status avec beaucoup de droit.
- Pour le Serveur il y à plusieurs éléments à sécuriser. Les ports d'accès afin de limité les plages d'accès au pirates. La connexion SSH afin de sécuriser les échanges entre le programmeur et le vps. les utilisateurs au sein du vps afin de ne pas laisser la possibilité au pirates d'avoir un accès avec l'utilisateur root souvent utilisé par défaut lors des attaques. 

## Risques
Injections SQL : 

Le code ne pas permettre des injections SQL. Car cela pourrait endommager la base de donnée, effacer des utilisateur ou pire des produits et ou commandes. La probailité de cette attaque est assez importante au vu du nombre de robot actif. 

Intrusions en base de données : 

 Les robots de pays étranger sont la principale menace à cela. La probabilité est assez élévé. L'impact d'une tel attaque serait de voir des données de la db supprimer. voir les informations des clients utilisé à mauvais escient. L'impact de cette attaque sur le travail du client pourrait être très grave si il perdait par exemple ses commandes.

Accès à un utilisateurs de haut niveaux : 

 L'accès à un tel utilisateur pourrait être dangereux en cas d'attaque. Ou de fausse manipulation de la part du boulanger. Il pourrait supprimer des données essentiel au fonctionnement de la boulangerie. 

Données sensibles non cryptées : 

Si quelqu'un s'introduit dans la base de donnée, il peut avoir accès aux données sensibles et les utiliser par la suite. 

 Les ports d'accès : 
limité les plages d'accès au pirates. Donc limité le nombre de choix qu'ils ont pour attaquer. Si un pirate arrivait à rentrer, il pourrait détruire le site ou en tirer des informations.



[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  

Classez ces menaces en fonction du risque.]

## Contre-mesures

Mot de passe fort pour l'administration de Django
HTTPS


## Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? ]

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

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi?]
