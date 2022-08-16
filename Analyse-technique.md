# Architecture 


![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/schema%20app%20web.PNG)
[Explication textuelle du schéma]

# Backend

Django C'est plus léger, plus expliqué architecture de django.

### 1. Justification du choix 
Django est un framework bien connu des programmeurs. Cependants, il n'est pas la seule solutions pour le backend. En effet d'autre technologie tels que Express existe. Cependant nous avons choisi d'utiliser Django pour une multitude de raisons que nous vous expliquons ci-dessous.
* Développement plus rapide : Les développeurs peuvent utiliser le framework “batteries-included” pour ajouter des fonctionnalités afin de réduire le temps de développement et de raccourcir le délai de mise sur le marché.
* Évolutivité : Il offre de nombreuses possibilités d’évoluer de manière transparente et de suivre l’évolution des besoins. Il prend en charge une pléthore de sites Web avec des millions d’utilisateurs et un trafic énorme.
* Évolutivité : Il offre de nombreuses possibilités d’évoluer de manière transparente et de suivre l’évolution des besoins. Il prend en charge une pléthore de sites Web avec des millions d’utilisateurs et un trafic énorme.
Nous avons choisi d'utiliser Django pour diverse raisons. Premièrement, cette technologie se base sur python qui est un langage de programmation très puissant et qui vise à se rependre de plus en plus dans le monde informatique grâce à ses capacités incroyables dans tous les domaines quels qu'ils soient. Ensuite, Django est composé d’un ensemble de composants et de modules qui facilitent un développement plus rapide et est utilisé par quelques-unes des plus grandes entreprises du monde comme Instagram, Mozilla, Spotify, Quora, YouTube, Reddit, Pinterest, Dropbox, bitly, Google, Disqus, etc. Aussi par rapport à l'API et sa fabrication, Django nous propose un framework django REST qui est un framework puissant qui sérialise les données de l’ORM Django qui gère toutes les migrations de bases de données et les requests SQL. 
* Flexibilité : Prend en charge les changements rapides pendant le développement, grâce à la programmation explicite et à une multitude de bibliothèques et de paquets. Tu peux rapidement pivoter en fonction des tendances du marché tout en travaillant sur Django.
* Favorable au machine learning : Préféré pour les algorithmes de mechine learning en raison de la capacité de calcul et de statistique.
* Un riche vivier de talents : Écrit en Python, l’un des langages de programmation les plus populaires, sa popularité se traduit par la disponibilité de développeurs compétents et d’une communauté active pour accélérer le processus de développement.


Django est l’un des frameworks les plus populaires depuis quelques années maintenant et il dispose d’une armée de développeurs professionnels et de soutien du monde entier. Par conséquent, si vous vous perdez en travaillant sur quelque chose dans Django, il existe une énorme communauté où vous pouvez obtenir de l’aide et des conseils d’experts. 

Maintenant si l'on compare Django à son concurrent direct Node.js nous pouvons aussi démontré que l'utilisation de django st plus propice dans notre cas. 
En effet Django fournit une page de gestion des données du backend sous forme de tableau. Le tout étant excessivement bien structuré. Cela permet un gain de temps considérable dans le développement de l'application web étant donné qu'il n'est alors pas nécessaire de construire toute la partie géré à la gestion des données et de la base de données en elle même. 

Django est en python contrairement à Node.js le python est plus facile à apprendre lorsque l'ont désir faire des choses plus poussée contrairement au javascript qui peut devenir assez compliqué. Voici enfin un petit tableau comparatif de node et django.

 ![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image5wiki.PNG)


### 2. Organisation du code

Le code est divisé en 6 fichiers principaux.

1. view.py

Dans le fichier view va se trouver les class utilisés par les API. Celles-ci sont remplies des fonctions get/post en fonction de ce quelle doivent faire.

2. url.py

Ce fichier va contenir le chemin de chacune des api.

3. admin.py

Ce fichier va contenir ce qui va être afficher dans l'écran de contrôle de base de donnée fournit avec le framework.

4. serializer.py

Ce fichier va contenir autant de class qu'il n'y a d'API. Ces classes définisse la structure de ce que doit renvoyé l'api lorsque on y fait appel.

5. settings.py

Ce fichier va contenir tout les paramètre de Django que ce soit les authentifications pour certaines choses mais aussi les différentes bibliothèque que l'on va utiliser pour ce projet

6. models.py

Ce fichier va définir la structure de la base de donnée : table, key,etc.

### 3. Diagramme de classes UML

[Diagramme de classes] 
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/table%20db.PNG)
[Explication textuelle du diagramme de classes]

### 4. Fonctionnement

Lorsqu'une requête est envoyé en backend, elle est dirigé sur le chemin d'une api par exemple si l'on passe une commande, la "commande" est envoyé au backend, lui regarde dans le fichier url.py l'adresse du chemin indiqué qui est `api/order`. Celui-ci va indiqué au données d'aller se référer au fichier views.py et de regarder la class `OrderAPIView(APIView)`. Cette classe va utiliser les données stocké dans la request et utiliser la fonction post qui va faire appelle à `OrderSerializer(ModelSerializer)` situé dans le fichier Serializer.py. Celui-ci va permettre de savoir quelle donnée sont attendue sous quelle champs et si elles sont contenues dans la request. Ensuite on retourne dans le fichier views.py si les données sont valides elles sont envoyées en base de données et si non, il y a erreur.


# API

[Explication des choix de conception de l'API : Principes de nommage, technologie utilisée, outils,...]

[Lien vers la liste des endpoints documentés](https://github.com/GregoireAntoine/DevWeb/wiki/Documentation-de-l'API)

# Base de données : Postegresql

### 1. Justification du choix 
Nous avons choisi Postegresql Pour plusieurs raison mais une nous parait plus importante que les autres, en effet Django prend en charge de nombreuses base de données mais lorsque l'on se renseigne sur laquelle est la meilleure à utiliser avec ce langage un seul nom revient tout le temps et ces celui de Postegresql. En allant en lire d'avantage sur le pourquoi tout le monde conseil cette base de donnée nous avons trouvé que cette base de donnée est la plus documenté dans la doc de Django ce qui est déjà un gros indice. Ensuite, étant donné que celle-ci est très prônée par les développeurs django, il est aisé de trouver de l'aide et des exemples qui peuvent résoudre certains problèmes rencontré lors du développement du projet. 

### 2. Diagrammes

[Schémas EA / Relationnel de la DB]
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/table%20db.PNG)
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

Angular

### 1. Justification du choix du framework JS
Nous avons choisi d'utiliser Angular pour plusieurs raisons. Premièrement sur le plan mondial Angular prend de plus en plus d'ampleur. Ensuite, avec django il est conseillé si l'on utilise pas django en frontend aussi d'utiliser Angular. Mais quel sont les points positifs d'angular ainsi que ces avantages par rapport à d'autres framework tel que React par exemple ?
Angular fournit des pages web réactives et performantes sur le principe d'une "One page App". Ce framework vient aussi avec une série de modules très intéressants et qui rendent plus facile le développement de certains éléments. Aussi sur un point de vue de plus long therme, nous trouvons l'assistance Google avec une documentation des plus exemplaire et une excellente assistance communautaire. Enfin il y a sa fonctionnalité de liaison de données bidirectionnelle. Cela signifie que lorsque le framework est déclenché par un événement dans le navigateur Web, il peut mettre à jour le module et les actions de l'utilisateur sur la page Web et modifier les modèles nécessaires et essentiels. Comme dans le cas ici si le boulanger décide de ne plus mettre à disposition un produit à la vente sur le site web.


### 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

Pour la partie css, nous avons utilisé bootstrap qui nous permet de gagner un temps considérable et de nous assurez de respecter les normes des sites e-commerce

### 3. Organisation du code

Les fichiers des différentes pages sont chacuns dans un dossier séparer eux même situés dans le dossier projet `/src/app/component`. Chaque dossier de page comporte 3 fichier different un HTML afin d'avoir le rendu de la page, un fichier typescript qui va nous permettre de rendre cette page dynamique et enfin un fichier scss que nous n'utilisons pas étant donné que nous utilisons bootstrap.

Nous avons aussi ajouter un dossier environnement dans le dossier `/src` celui reprends 2 fichier typescript qui nous permettent de découper notre code au maximum afin de garder un code clair, structuré et lisible.

### 4. Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

### 5.  Fonctionnement
Exemple : validation d'une commande

Lorsque le client clique sur le bouton valider la commande, il fait appel à la fonction `postfonction()` se trouvant dans le fichier checkout.ts. Cette fonction récupère le tableau contenant les produits et quantité et le tableau contenant les totaux. Ceux-ci sont placer dans un array et sont ensuite envoyé à l'api order. 

Cette api recoit le tableaux et effectue le traitement expliqué ci dessus. Une fois ce traitement fait une api confirm_order renvoie un tableau contenant le numéro de commande, le nom du client, la date de réception de la commande. 

Ce tableau sera récupérer grâce à un get de la fonction contenue dans le fichier order_confirmed.ts qui utilisera ces données pour les affichées à l'écran grâce au fichier order_confirm.html afin que le client est un message de validation de sa commande.