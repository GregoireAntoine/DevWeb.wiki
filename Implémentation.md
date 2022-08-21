# Qualité du code

Les conventions de codage respecté sont les suivantes : 
* Chaque nom de class commencera avec une majuscule car nous travaillons en CamelCase exemple : `MaClassDjango`
* Chaque nom de fonction ne contiendra pas de majuscule et un trait souligné entre chaque mots exemple : `ma_fonction_django`
* Les noms de variables devront être le plus explicite possible exemple : `compteur 🆗 mais a ⭕  `
* Le linting pour le code du back end réalisé avec l'IDE VScode à été assuré grâce à l'extension Black Formatter. Black formatter ignore la mise en forme précédente et applique des espaces blancs horizontaux et verticaux uniformes à votre code. Par default, black applique une longueur de ligne maximale à 88 caractères. Enfin black évite les espaces blancs verticaux parasites.
* Le linting pour le code du front end réalisé avec l'IDE VScode à été assuré grâce à ng lint. Celui ci effectue plusieurs choses sur le code tels que Minification des scripts et des styles,
Secouer les arbres,
Élimination du code mort,
Inlining de CSS critiques,
Polices en ligne.

# Bilan global de la réalisation

## Historique des fonctionnalités
Les fonctionnalités ont été délivrée au client petit à petit tel que la méthode Agile le préconise. En effet dès la troisième entrevue, le client à pu voir les débuts du projets avec l'US faites durant le dernier sprint.  

Lors du 3 ème rendez-vous nous avons remis un mvp au client. Il était constitué de la page reprenant tout les articles. 

Ensuite pour le sprint suivant, nous avons ensuite mis en place les modules de connexions afin que l'utilisateur soit authentifier lors sa commande.

Après cela, nous avons mit en place un system d'affichage des bests-sellers.

Enfin pour le dernier sprint nous avons finaliser la page home reprennant les éléments descriptif du site et de la boulangerie.

Et pour finir, nous nous sommes occupé de la mise en page du site.

Pour conclure, toutes les fonctionnalités de bases demandée par le client sont présentes et fonctionnelles dans ce projet.

## Historique de conception
Changement d’architecture

Après avoir développé initialement le projet complètement en Django (Frontend et Backend), nous avons contacté le professeur afin de vérifier que l’architecture choisie correspondait à celle demandée.
Il s’avère que nous ne pouvions utiliser Django comme un full stack framework mais uniquement pour sa partie Backend. Nous avons donc modifier notre approche en utilisant Angular pour le frontend et Django Rest Api comme rest api entre angular et django.

Nous avons aussi rencontré quelques soucis quand à la partie du login. En effet désireux de faire les choses le plus professionnellement possible nous voulions mettre en place un système de token qui nous permettait de récupérer les informations de l'utilisateur lors de son utilisation du site web pour sa commande. Mais la récupération de ce token a été un vrai challenge.

## Bugs résiduels / dette technique


# Bilan des implémentations individuelles d'US

## Bilan Grégoire ANTOINE
**Qualité de la réalisation**

Je pense que la conception des US à été plutôt bien respectée. En effet les différences entre les maquettes et la réalisation final est bien présente. Mais ces modifications sont due à un ajout de fonctionnalité supplémentaire non prévu lors de la réalisation de ces maquettes.

**Difficultés rencontrées**

Lors de la réalisation du site web. Plusieurs difficultés ce sont présentées. 

- L'affichage des produits qui ne voulait pas se faire
- L'ajout de quantité qui à créé beaucoup d'erreur.
- L'ajout d'un nouvel utilisateur
Mais nous avons réussi à régler presque tout ces problèmes.




