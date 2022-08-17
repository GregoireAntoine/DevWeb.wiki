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
Au vu de la difficulté d'organiser des sprints hebdomadaires comme la méthode Agile le demande, nos sprint ont été plus longs et donc nous n'avons pas sut en faire autant que l'on voulait. 

Premièrement nous avons réalisé le mvp qui consistait à un simple module de commande sans connexion, l'utilisateur devait ajouter son nom dans la commande.

Ensuite pour le sprint suivant, nous avons ensuite mis en place les modules de connexions afin que l'utilasteur soit authentifier lors sa commande.

Après cela, nous avons mit en place un system d'affichage des bests-sellers.

Enfin pour le dernier sprint nous avons finaliser la page home reprennant les éléments descriptif du site et de la boulangerie.

Et pour finir, nous nous sommes occupé de la mise en page du site.

Pour conclure, toutes les fonctionnalités de bases demandée par le client sont présentes et fonctionnelles dans ce projet.

## Historique de conception

L'évolution du projet c'est fait comme prévu à une exception près. En effet à la base du projet nous avions décidez de réaliser l'ensemble du projet(backend et frontend) en django qui est un framework réputé car il permet de faire ces deux partie et s'occupe lui même des routes ce qui était un gain de temps considérable. Mais après discussion avec le professeur à la fin de la réalisation du projet, nous nous sommes rendu compte que nous ne pouvions pas utiliser django pour le front-end et nous avons donc du refaire toute la partie front-end avec un nouveau langage qui se trouve être Angular. 

Nous avons aussi rencontré quelques soucis quand à la partie du login. En effet désireux de faire les choses le plus professionnellement possible nous voulions mettre en place un système de token qui nous permettait de récupérer les informations de l'utilisateur lors de son utilisation du site web pour sa commande. Mais la récupération de ce token a été un vrai challenge.

## Bugs résiduels / dette technique

[Description des éventuels "éléments défecteux" identifiés, à corriger dans des versions ultérieures. Pointez éventuellement vers les "issues" de votre repo si ces dernières sont claires et bien organisées.]

# Bilan des implémentations individuelles d'US

## Bilan Grégoire ANTOINE
[Toutes les US ](https://github.com/GregoireAntoine/Dev-Web-2022/wiki/Backlog)
Je pense que la réalisation des US se rapproche très fortement de ce à quoi le client s'attendait. En effet toutes les fonctionnalités décrites dans chacune des US est bien présente et fonctionnel dans le projet. Je suis satisfait du rendu de ce projet.


