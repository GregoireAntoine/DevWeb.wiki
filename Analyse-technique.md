# Architecture 


![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/298720836_1264140217665621_7866383564871100468_n.png)
Lorsque un utilisateur utilise le site, une requête est envoyé depuis angular par l'api REST à Django. Django va alors rechercher en base de données l'informations demandé dans la requête. Lorsqu'il a récupérer cette information, il la renvoie via l'api REST. Cette réponse qui est ensuite reçue par angular et est interpréter et affichée si néçéssaire à l'écran.

# Backend

Django C'est plus léger, plus expliqué architecture de django.

### 1. Justification du choix 
Réalisé en python 

Python est un langage réputée pour être facile à apprendre et donc la courbe de progression est accessible. Il bénéficie d’une énorme communauté et d’un nombre croissant de développeurs suite à l’utilisation de Python pour le machine learning ou le data science. Sur stackeoverflow, cette année, on recense que le plus de questions posées concernaient des questions sur python

Source: https://dev.to/theme_selection/the-best-python-web-frameworks-d2d

Interface d'administration

Django dispose d’une interface d’administration configurable qui permet de gérer l’ensemble des données du système afin de faire des opérations de création, de lecture, de modification ou de suppression (CRUD).

Source: https://docs.djangoproject.com/fr/4.1/ref/contrib/admin/

Piles incluses (« batteries-includes »)

Django a une philosophie « batteries-includes ». Il fournit aux développeurs tout une série de ressources nécessaires aux développements:
- Routage des urls
- Authentification
- ORM (Object Relational Mapper) pour communiquer avec la base de données
- Migration des données
- Etc.

Source : https://docs.djangoproject.com/en/4.1/ref/contrib/
Source : https://www.editions-eni.fr/open/mediabook.aspx?idR=1b3260b808f45a58fbe42dade3ad24e7

Richesse des packages disponibles

Django dispose de nombreux packages qui permettent d’accélérer le développement, de ne pas réinventer la roue et d’utiliser des librairies déjà éprouvées par de nombreux autres développeurs. De plus, la maintenance est assuré par les développeurs de ces packages. A l’heure actuelle (21 août 2022), 3892 packages sont disponibles.

Source: https://djangopackages.org/

Richesse de sa documentation et de sa communauté
Django dispose d’une documentation complète et détaillée de l’ensemble du fonctionnement du framework. 

Source: https://docs.djangoproject.com/fr/4.1/

Avec plus de 65 000 étoiles, Django est le framework python le plus apprécié sur GitHub. Il bénéficie également de nombreux forks (plus de 27 k), ce qui témoigne de sa popularité.
Il est maintenu à jour très régulièrement. Dernier commit il y a 3 jours, le 18 août 2022.

Source: https://github.com/django/django

Sécurité

Django permet non seulement un développement rapide mais également sécurisé.
Il permet en effet d’éviter:
- SQL Injection
- Injection de script entre-sites
- Fausse requête entre-sites

Il est régulièrement mis à jour. Des releases de sécurité sont effectués très régulièrement.

Source: https://www.djangoproject.com/weblog/2022/jul/04/security-releases/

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

Angular a été développé par google en 2009. C'est un framework javascript. Angular est un MVC framework.


![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/temps_knowledge.PNG)
Comme nous pouvons voir sur ce schéma il faut moins de temps pour commencer à savoir utiliser Angular par rapport à Reactjs et Vue.



source : [source  temps_connaissances](https://www.wanadev.fr/227-react-vue-angular-quel-framework-front-choisir-en-2021/)

||Angular| React | Vue|
|Architecture MVC|Oui |Non|Non, CBA|
| Besoins de librairie additionnelles|Non|Oui| Non|


### 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

Pour la partie css, nous avons utilisé bootstrap v4 qui nous permet de gagner un temps considérable. Bootstrap découpe la page sous forme de tableaux avec plein de case comme un jeu d'échec. Il suffit de donner la case dans laquelle l'élément doit se trouver sous forme de class pour le placer. 

Nous nous sommes basé sur la majorité des architectures des principaux site e-commerces tels que amazon, alibbaba, vandenborre,etc et j'ai déduis une ligne conductrice de ceux-ci. 
* Boutons de barre de navigations à gauche.
* Bouton de login barre de navigation à droite.
* Titre le plus à gauche de la barre.
* Articles affichés sous forme de case avec photo, nom et prix.

Nous avons décidé d'utiliser bootstrap afin de pouvoir utiliser les templates gratuits. L'utilisation de bootstrap nous a fait gagné du temps de par le faite qu'au lieu de faire tout le css d'un élément lui rajouté une class bootstrap suffit à lui donné l'aspect voulu. 

### 3. Organisation du code

Les fichiers des différentes pages sont chacuns dans un dossier séparer eux même situés dans le dossier projet `/src/app/component`. Chaque dossier de page comporte 3 fichier différents un HTML afin d'avoir le rendu de la page, un fichier typescript qui va nous permettre de rendre cette page dynamique et enfin un fichier scss que nous n'utilisons pas étant donné que nous utilisons bootstrap. Le dossier contenant les 3 pages est généré automatiquement avec la commande `ng component nom du component`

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