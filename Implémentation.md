# Qualité du code

Les conventions de codage respectées sont les suivantes : 
* Chaque nom de class commencera avec une majuscule car nous travaillons en CamelCase. exemple : `MaClassDjango`
* Chaque nom de fonction ne contiendra pas de majuscule et un trait souligné entre chaque mot. exemple : `ma_fonction_django`
* Les noms de variables devront être le plus explicites possible. exemple : `compteur 🆗 mais a ⭕  `
* Le linting pour le code du back end réalisé avec l'IDE VScode a été assuré grâce à l'extension Black Formatter. Black formatter ignore la mise en forme précédente et applique des espaces blancs horizontaux et verticaux uniformes au code. Par default, black applique une longueur de ligne maximale à 88 caractères. Enfin, black évite les espaces blancs verticaux parasites.
* Le linting pour le code du front end réalisé avec l'IDE VScode a été assuré grâce à ng lint. Celui-ci effectue plusieurs choses sur le code tels que Minification des scripts et des styles,
Élimination du code mort,
Inlining de CSS critiques,
Polices en ligne.

# Bilan global de la réalisation

## Historique des fonctionnalités
Les fonctionnalités ont été délivrées au client petit à petit telle que la méthode Agile le préconise. En effet, dès la troisième entrevue, le client a pu voir les débuts du projet avec l'US faite durant le dernier sprint.  

Lors du 3ème rendez-vous, nous avons remis un mvp au client. Il était constitué de la page reprenant tous les articles. 

Ensuite, pour le sprint suivant, nous avons mis en place les modules de connexion afin que l'utilisateur soit authentifié lors sa commande.

Après cela, nous avons mis en place un system d'affichage des bests-sellers.

Enfin, pour le dernier sprint, nous avons finalisé la page home reprenant les éléments descriptifs du site et de la boulangerie.

Et pour finir, nous nous sommes occupés de la mise en page du site.

Pour conclure, toutes les fonctionnalités de bases demandées par le client sont présentes et fonctionnelles dans ce projet.

## Historique de conception

Changement d’architecture

Après avoir développé initialement le projet complètement en Django (Frontend et Backend), nous avons contacté le professeur afin de vérifier que l’architecture choisie correspondait à celle demandée.
Il s’avère que nous ne pouvions utiliser Django comme un full stack framework mais uniquement pour sa partie Backend. Nous avons donc modifié notre approche en utilisant Angular pour le frontend et Django Rest Api comme rest api entre angular et django.

Nous avons aussi rencontré quelques soucis quand à la partie du login. En effet, désireux de faire les choses le plus professionnellement possible, nous voulions mettre en place un système de token qui nous permettait de récupérer les informations de l'utilisateur lors de son utilisation du site web pour sa commande. Mais la récupération de ce token a été un vrai challenge.

## Bugs résiduels / dette technique


# Bilan des implémentations individuelles d'US

## Bilan Grégoire ANTOINE

**Qualité de la réalisation**

Je pense que la conception des US a été plutôt bien respectée. Des différences entre les maquettes et la réalisation finale sont présentes. Mais ces modifications sont dues à un ajout de fonctionnalités supplémentaires non prévues lors de la réalisation des maquettes.

**Difficultés rencontrées**

Lors de la réalisation du site web, plusieurs difficultés se sont présentées :

- L'affichage des produits qui ne voulait pas se faire
- L'ajout de quantité qui a créé beaucoup d'erreurs.
- L'ajout d'un nouvel utilisateur

Mais nous avons réussi à régler presque tous ces problèmes.




