# Architecture 


![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/298720836_1264140217665621_7866383564871100468_n.png)
Lorsque un utilisateur utilise le site, une requête est envoyé depuis angular par l'api REST à Django. Django va alors rechercher en base de données l'informations demandé dans la requête. Lorsqu'il a récupérer cette information, il la renvoie via l'api REST. Cette réponse qui est ensuite reçue par angular et est interpréter et affichée si néçéssaire à l'écran.

# Backend

Django C'est plus léger, plus expliqué architecture de django.

### 1. Justification du choix 
Pour le backend plusieurs solutions existent : Django, express, Ruby on Rails,... 

Django est un framework de développement web open-source Python populaire utilisé pour le développement rapide de sites web et une conception propre et pragmatique. Il s’agit d’un framework robuste et facile d’accès. Ce framework permet de se concentrer sur l’écriture d’applications au lieu de réinventer la roue. son objectif premier est de faciliter la création de sites Web orientés base de données à facettes multiples. Django présente aussi d'autre avantage comme sa légèreté et son architecture (???). Django met aussi à disposition des développeurs une interface d'administration de la base de donnée. Django possède une grande communauté. Il existe énormément de forum sur stack overflow pour django. Il est donc aisé de trouver des solutions à ces problèmes. Django est écrit en python langage considéré comme très lisible par l'homme.

Express est un framework qui fonctionne dans Node.js et qui fournit les moyens pour un développeur de créer et de maintenir des serveurs robustes. Il est livré avec de nombreuses fonctionnalités intégrées, mais dispose également d’une suite gigantesque de modules complémentaires tiers que les développeurs peuvent utiliser pour fournir de meilleures fonctionnalités, une sécurité accrue et une vitesse améliorée.Express.js ne nécessitant que JavaScript, il devient plus simple pour les programmeurs de développer des applications sans grand effort. Mais il présente une courbe d’apprentissage abrupte pour les débutants en raison des nombreux nouveaux concepts introduits dans Node.js.

Ruby on Rails est un framework d'application Web open source côté serveur. En tant que modèle-vue-contrôleur, Rails fournit des structures par défaut étonnantes pour une base de données, des services Web et des pages. Il est considéré comme une méthode permettant aux développeurs de gagner du temps pour écrire du code. ce framework utilise le ruby. 


||RoR|Django|Express|
|----|----|-----|----|
|Langage|Ruby|Python|Javascript|
|Documentation |***|***|**|
|communauté|**|***|**|
|Sécurité|**|*** |**|
|Facilité d'apprentissage|*|**|***|
|Evolutivité|***|**|***|
|Utilise un langage d'avenir|*|***|**|
|protéger contre des injections SQL, des scripts intersites (XSS)||***||

Nous avons choisi d'utiliser Django.

Django est une excellente alternative si on envisage d’utiliser de nombreuses bibliothèques externes et une base de données relationnelle. Les développeurs Django peuvent opter pour ce framework s’ils ont besoin d’une sécurité élevée et s’ils veulent construire des applications complexes et performantes.


Django est l’un des frameworks les plus populaires depuis quelques années maintenant et il dispose d’une armée de développeurs professionnels et de soutien du monde entier. Par conséquent, si vous vous perdez en travaillant sur quelque chose dans Django, il existe une énorme communauté où vous pouvez obtenir de l’aide et des conseils d’experts. 

Maintenant si l'on compare Django à son concurrent direct Node.js nous pouvons aussi démontré que l'utilisation de django est plus propice dans notre cas. 
En effet Django fournit une page de gestion des données du backend sous forme de tableau. Cela permet un gain de temps considérable dans le développement de l'application web étant donné qu'il n'est alors pas nécessaire de construire toute la partie géré à la gestion des données et de la base de données en elle même. 

Django est en python contrairement à Node.js et Ruby on Rails, le python est plus facile à apprendre lorsque l'ont désir faire des choses plus poussée contrairement au javascript qui peut devenir assez compliqué.

la NASA utilise également le framework Django python, ce qui est un fait suffisant en soi pour défendre sa sécurité.




### 2. Organisation du code

Django est un framework avec une architecture MVT : Model View Template

Model correspond au fichier permet de construire les tables de sa base de donnée. Utilise des fichier en python.

View correspond au fonction utilisé. Utilise des fichier en python.

Templates correspond au fichier html qui permettrons l'affichage des données à l'écran par le biais de fichiers html.

1. Model

 Nous retrouvons le fichier models.py. Ce fichier va définir la structure de la base de donnée : table, key,etc.

2. Views

Nous allons retrouver le fichier views.py. Ce fichier de base doitcontenir les fonctions utiles ( API, fonction de traitement de données,...). Les fonctions sont écrites dans le fichier de base views.py ou dans un autre fichier qui est ensuite importé dans views.py.



3. Route

Nous allons retrouver le fichier urls.py. Ce fichier contient les routes du projet pour la partie back-end.

4. Template

Nous retrouvons tous les fichiers html que nous désirons utilisés. ( pas utilisé lors de ce projet)

5. Configuration

nous retrouvons settings.py.
Ce fichier va contenir tout les paramètre de Django que ce soit les authentifications pour certaines choses mais aussi les différentes bibliothèque que l'on va utiliser pour ce projet





### 3. Diagramme de classes UML
Clé primaire souligné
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
Nous avons choisi Postgresql. Postgres offre une plus grande variété de types de données que MySQL. PostgreSQL est une base de données relationnelle objet, tandis que MySQL est purement relationnelle. la plus documenté dans la doc de Django. aisé de trouver de l'aide et des exemples qui peuvent résoudre certains problèmes rencontré lors du développement du projet avec Django. Une différence essentielle entre PostgreSQL et les systèmes de bases de données relationnelles standard est que PostgreSQL stocke beaucoup plus d'informations dans ses catalogues : non seulement des informations sur les tables et les colonnes, mais également des informations sur les types de données, les fonctions, les méthodes d'accès, etc. Riche en fonctionnalités. Enfin voici quelques avantage d'utiliser postgresql avec django : 
* Django fournit un certain nombre de types de données qui ne fonctionneront qu'avec PostgreSQL.
* Django a django.contrib.postgres pour effectuer des opérations de base de données sur PostgreSQL. 
* Si vous construisez une application avec des cartes ou si vous stockez des données géographiques, vous devez utiliser PostgreSQL, car GeoDjango n'est entièrement compatible qu'avec PostgreSQL.
* PostgreSQL possède l'ensemble le plus riche de fonctionnalités prises en charge par Django.

### 2. Diagrammes

[Schémas EA / Relationnel de la DB]
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/table%20db.PNG)
[Texte expliquant les diagrammes et justifiant les choix de conception]


# Frontend 

Angular

### 1. Justification du choix du framework JS

Nous avons choisi d'utiliser angular et non React.Angular est un framework en typescript. React un framework en Javascript. TypeScript est plus fiable. TypeScript est plus explicite. TypeScript et JavaScript sont pratiquement interchangeables. TypeScript est multi-navigateurs. Sa popularité et son utilisation augmentent considérablement.
Le projet s’améliore à chaque nouvelle version et des fonctionnalités plus intéressantes sont ajoutées avec les nouvelles versions. La documentation d'angular est maintenue par google. Celle de React par facebook. Liaison de données bidirectionnelle pour angular contrairement à React.js. Angular fournit divers composants de conception de matériaux, permettant une configuration facile de l'interface utilisateur. La où React a des  outils d'interface utilisateur qui sont développés par la communauté et qui offrent une grande variété de composants d'interface utilisateur. Angular ne nécessite pas de bibliothèques supplémentaires. React est plus dépendant d'une bibliothèque de gestion d'état. Anguar ne nécessite pas de bibliothèque supplémentaire. puisque des fonctions telles que la liaison de données, la génération de projet, le routage basé sur les composants, l'injection de dépendances et la validation de formulaire sont incluses dans le package d'Angular.React est un framework pour le développement d'interface utilisateur . Par conséquent, les applications écrites avec React nécessitent la mise en œuvre de bibliothèques supplémentaires. Au final nous constatons que les différences entres ces frameworks n'affecte pas le projet. 



### 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

Pour la partie css, nous avons utilisé bootstrap v4 qui nous permet de gagner un temps considérable. Bootstrap découpe la page sous forme de tableaux avec plein de case comme un jeu d'échec. Il suffit de donner la case dans laquelle l'élément doit se trouver sous forme de class pour le placer. 

Nous nous sommes basé sur la majorité des architectures des principaux site e-commerces tels que amazon, alibbaba, vandenborre,etc et j'ai déduis une ligne conductrice de ceux-ci. 
* Boutons de barre de navigations à gauche.
* Bouton de login barre de navigation à droite.
* Titre le plus à gauche de la barre.
* Articles affichés sous forme de case avec photo, nom et prix.

Nous avons décidé d'utiliser bootstrap afin de pouvoir utiliser les templates gratuits. L'utilisation de bootstrap nous a fait gagné du temps de par le faite qu'au lieu de faire tout le css d'un élément lui rajouté une class bootstrap suffit à lui donné l'aspect voulu. 

### 3. Organisation du code

Les fichiers des différentes pages sont chacuns dans un dossier séparer eux même situés dans le dossier projet `/src/app/component`. Chaque dossier de page comporte 3 fichier différents un HTML afin d'avoir le rendu de la page, un fichier typescript qui va nous permettre de rendre cette page dynamique et enfin un fichier scss que nous n'utilisons pas étant donné que nous utilisons bootstrap. Le dossier contenant les 3 pages est généré automatiquement avec a commande `ng component nom du component`

Nous avons aussi ajouter un dossier environnement dans le dossier `/src` celui reprends 2 fichier typescript qui nous permettent de découper notre code au maximum afin de garder un code clair, structuré et lisible.

### 4. Apparence

1. page reprenant les produits

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image1wiki.PNG)

2. la page pour modifier la composition de son panier 

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image2wiki.PNG)

3. la page de reprise de la date

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image3wiki.PNG)

4. récapitulatif des informations de la commande

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image4wiki.PNG)


Les résultats sont assez proche des maquettes. 

### 5.  Fonctionnement
Exemple : validation d'une commande

Lorsque le client clique sur le bouton valider la commande, il fait appel à la fonction `postfonction()` se trouvant dans le fichier checkout.ts. Cette fonction récupère le tableau contenant les produits et quantité et le tableau contenant les totaux. Ceux-ci sont placer dans un array et sont ensuite envoyé à l'api order. 

Cette api recoit le tableaux et effectue le traitement expliqué ci dessus. Une fois ce traitement fait une api confirm_order renvoie un tableau contenant le numéro de commande, le nom du client, la date de réception de la commande. 

Ce tableau sera récupérer grâce à un get de la fonction contenue dans le fichier order_confirmed.ts qui utilisera ces données pour les affichées à l'écran grâce au fichier order_confirm.html afin que le client est un message de validation de sa commande.