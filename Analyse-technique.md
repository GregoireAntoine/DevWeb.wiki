# Architecture 


![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/298720836_1264140217665621_7866383564871100468_n.png)
Lorsqu'un utilisateur utilise le site, une requête est envoyée depuis angular par l'api REST à Django. Django va alors rechercher en base de données l'information demandée dans la requête. Lorsqu'il a récupéré cette information, il la renvoie via l'api REST. Cette réponse qui est ensuite reçue par angular est interprétée et affichée si nécessaire à l'écran.

# Backend

## 1. Justification du choix 
Au niveau des framework de développements web, nous avons également analysé Laravel (en php) et des framework avec node js (comme meteor ou express). Notre choix s’est porté sur Django car nous avions besoin de pouvoir effectuer un développement dans des délais courts, sécurisé et dans un langage facile à apprendre.

### **Réalisé en python** 

Python est un langage réputé pour être facile à apprendre et donc la courbe de progression est accessible. Il bénéficie d’une énorme communauté et d’un nombre croissant de développeurs suite à l’utilisation de Python pour le machine learning ou le data science. Sur stackeoverflow, cette année, on recense que le plus de questions posées concernaient des questions sur python

Source: https://dev.to/theme_selection/the-best-python-web-frameworks-d2d

### **Interface d'administration**

Django dispose d’une interface d’administration configurable qui permet de gérer l’ensemble des données du système afin de faire des opérations de création, de lecture, de modification ou de suppression (CRUD).

Source: https://docs.djangoproject.com/fr/4.1/ref/contrib/admin/

### **Piles incluses (« batteries-includes »)**

Django a une philosophie « batteries-includes ». Il fournit aux développeurs toute une série de ressources nécessaires aux développements:
- Routage des urls
- Authentification
- ORM (Object Relational Mapper) pour communiquer avec la base de données
- Migration des données
- Etc.

Source : https://docs.djangoproject.com/en/4.1/ref/contrib/
Source : https://www.editions-eni.fr/open/mediabook.aspx?idR=1b3260b808f45a58fbe42dade3ad24e7

### **Richesse des packages disponibles**

Django dispose de nombreux packages qui permettent d’accélérer le développement, de ne pas réinventer la roue et d’utiliser des librairies déjà éprouvées par de nombreux autres développeurs. De plus, la maintenance est assurée par les développeurs de ces packages. A l’heure actuelle (21 août 2022), 3892 packages sont disponibles.

Source: https://djangopackages.org/

### **Richesse de sa documentation et de sa communauté**
Django dispose d’une documentation complète et détaillée de l’ensemble du fonctionnement du framework. 

Source: https://docs.djangoproject.com/fr/4.1/

Avec plus de 65 000 étoiles, Django est le framework python le plus apprécié sur GitHub. Il bénéficie également de nombreux forks (plus de 27 k), ce qui témoigne de sa popularité.
Il est maintenu à jour très régulièrement. Dernier commit il y a 3 jours, le 18 août 2022.

Source: https://github.com/django/django

### **Sécurité**

Django permet non seulement un développement rapide mais également sécurisé.
Il permet en effet d’éviter:
- SQL Injection
- Injection de script entre-sites
- Fausse requête entre-sites

Il est régulièrement mis à jour. Des releases de sécurité sont effectués très régulièrement.

Source: https://www.djangoproject.com/weblog/2022/jul/04/security-releases/

Au niveau des framework de développements web, nous avons également analysé d’autres framework disponibles dans d’autres technologies, Laravel (en PHP) et des framework avec Node js (comme Meteor ou Express). 

Notre choix s’est porté sur Django car contrairement aux autres framework, nous pouvions:

- rapidement réaliser une application web dans le délai imparti grâce à sa « piles incluses » et les nombreux packages disponibles qui accélèrent le développement
- se reposer sur un framework dont la sécurité est reconnue
- développer dans un langage dont la courbe d’apprentissage est la plus accessible

En plus de ces fonctionnalités, Django offre une plateforme d’administration comme Laravel et dispose d'une énorme communauté comme Node JS.

Django nous semble donc le choix le plus approprié par rapport à notre besoin.

Voici ci-dessous les raisons plus détaillées de notre choix.

Source: https://betterprogramming.pub/what-will-be-the-best-backend-development-framework-for-2021-489652dee555

### 2. Organisation du code

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/organisation%20django.PNG)


– apps.py : déclare la classe BoulagnerieConfig (sous-classe de django.apps.AppConfig) qui représente l'application Rest CRUD Apis et sa configuration.

– settings.py : contient les paramètres de notre projet Django : Moteur de base de données, liste INSTALLED_APPS avec le framework Django REST, Tutoriels Application, CORS et MIDDLEWARE.

– models.py : définit la classe de modèle de données Tutorial (sous-classe de django.db.models.Model).

– serializers.py : gère la sérialisation et la désérialisation avec les classe propre à chaque table de la base de donnée.

– views.py : contient des fonctions pour traiter les requêtes HTTP et produire des réponses HTTP (à l'aide des Serializers).

– urls.py : définit les modèles d'URL ainsi que les fonctions de requête dans les vues.

- le dossier test contient tous les tests effectués en django.

- Le dossier API contient tout les fichiers traitant une API.

### 3. Diagramme de classes UML

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/dia%20classe.PNG)
 - Un produit peut être ajouté, supprimé ou récupéré afin de le mettre dans son panier.
- Un utilisateur peut être créé ou modifié
- Une commande peut être créée ou modifiée ou récupérée
- Une orderline peut être créée ou supprimée
- Le panier peut vider son contenu, ou ajouter des produits ou supprimer des produits
- Une catégorie de produit peut être créée, ou supprimée.

### 4. Fonctionnement

Lorsqu'une requête est envoyée en backend, 
- elle est dirigée sur le chemin d'une api 
- par exemple si l'on passe une commande, 
- la "commande" est envoyée au backend, 
- le backend regarde dans le fichier url.py l'adresse du chemin indiqué qui est `api/order`. 
- Celui-ci va indiquer aux données d'aller se référer au fichier views.py et de regarder la class `OrderAPIView(APIView)`. 
- Cette classe va utiliser les données stockées dans la request 
- Ensuite, elle va utiliser la fonction post qui va faire appel à `OrderSerializer(ModelSerializer)` situé dans le fichier Serializer.py. 
- Celui-ci va permettre de savoir quelles données sont attendues sous quels champs et si elles sont contenues dans la request. 
- Ensuite, on retourne dans le fichier views.py. si les données sont valides, elles sont envoyées en base de données et si non, il y a une erreur générée.


# API
- Les principes de nommage utilisés sont les suivants : Pas de verbes, utilisation du pluriel pour les collections. Tous les noms sont en Anglais. 
- L'outil pour faire les APIs est DjangoRest api. 
- L'outil pour tester les API est postman.
Nous avons décidé d'utiliser Django Rest Api pour diverses raisons dont voici une liste non exhaustive. 

- Politiques d'authentification incluant les packages pour OAuth1a et OAuth2.
- Sérialisation qui prend en charge les sources de données ORM et non-ORM.
- Personnalisable tout au long du processus.
- Une documentation étendue et un excellent support communautaire.
- Utilisé et approuvé par des sociétés internationalement reconnues, dont Mozilla, Red Hat, Heroku et Eventbrite.

source : https://www.emencia.com/fr/technologies/django-rest-framework/#:~:text=Quelques%20bonnes%20raisons%20d%27utiliser,tout%20au%20long%20du%20processus.
[Lien vers la liste des endpoints documentés](https://github.com/GregoireAntoine/DevWeb/wiki/Documentation-de-l'API)

# Base de données : Postgresql

### 1. Justification du choix 
Nous avons choisi Postgresql. 
- Postgres offre une plus grande variété de types de données que MySQL. 
- PostgreSQL est une base de données relationnelle objet, tandis que MySQL est purement relationnelle. 
- la plus documentée dans la doc de Django. Il est aisé de trouver de l'aide et des exemples qui peuvent résoudre certains problèmes rencontrés lors du développement du projet avec Django. 
- Une différence essentielle entre PostgreSQL et les systèmes de bases de données relationnelles standard est que PostgreSQL stocke beaucoup plus d'informations dans ses catalogues : non seulement des informations sur les tables et les colonnes, mais également des informations sur les types de données, les fonctions, les méthodes d'accès, etc. Riche en fonctionnalités. 
- Enfin voici quelques avantages d'utiliser postgresql avec django : 
> * Django fournit un certain nombre de types de données qui ne fonctionneront qu'avec PostgreSQL.
> * Django a django.contrib.postgres pour effectuer des opérations de base de données sur PostgreSQL. 
> * Si vous construisez une application avec des cartes ou si vous stockez des données géographiques, vous devez utiliser PostgreSQL car GeoDjango n'est entièrement compatible qu'avec PostgreSQL.
> * PostgreSQL possède l'ensemble le plus riche de fonctionnalités prises en charge par Django.

source : https://docs.djangoproject.com/en/4.1/ref/contrib/postgres/
source : https://www.enterprisedb.com/postgres-tutorials/why-django-so-impressive-developing-postgresql-and-python

### 2. Diagrammes

[Schémas EA / Relationnel de la DB]
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/model%20EA.PNG)
- Un utilisateur peut avoir passé une ou plusieurs commandes
- Une commande peut avoir une ou plusieurs orderline(découpe d'une commande par produit).
- Une orderline contient 1 produit
- Un produit appartient à une seule catégorie de produit


# Frontend 

Angular

### 1. Justification du choix du framework JS

Angular est un open-source framework frontal conçu pour les applications modernes et des applications Web puissantes. Il continue d'affirmer sa domination en tant que nom le plus établi dans le monde du front-end Frameworks JavaScript.
source : https://cynoteck.com/fr/blog-post/reasons-to-use-angular-for-your-web-app/#:~:text=Le%20principal%20avantage%20de%20AngularJS,applications%20d%27une%20seule%20page.


**Rapidité d’exécution conséquente :**

Les allers-retours entre le serveur et le navigateur sont considérablement réduits. Tous les calculs se font sur la partie client. Cela se traduit par un sentiment de réelle efficacité dans l’exécution des requêtes et dans le temps.

Source : https://www.bocasay.com/fr/developpement-application-angular/

**Qualité du code source :**
Les développeurs qui maintiennent le code source d’Angular sont formés par Google, ce qui assure un certain niveau de qualité, de performance et de sécurité.
Source : https://www.bocasay.com/fr/developpement-application-angular/

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/temps_knowledge.PNG)
Comme nous pouvons voir sur ce schéma il faut moins de temps pour commencer à savoir utiliser Angular par rapport à Reactjs et Vue.

**Communauté et popularité :**
Angular compte plus de 63 000 étoiles sur GitHub. 500 grandes entreprises du monde entier utilisent Angular

source : https://kinsta.com/fr/blog/angular-vs-react/#qui-utilise-angular-
source : [source  temps_connaissances](https://www.wanadev.fr/227-react-vue-angular-quel-framework-front-choisir-en-2021/)

**Architecture :**
Angular dispose d'une architecture MVC. Il implémente des fonctionnalités de base et optionnelles sous la forme d'un ensemble de bibliothèques TypeScript que vous importez dans vos applications. Chaque application Angular fonctionne grâce à au moins un component. C'est le component racine qui lie la hiérarchie des components au DOM.

source : https://www.ambient-it.net/comment-fonctionne-angular/#:~:text=L%27architecture%20d%27Angular&text=Il%20impl%C3%A9mente%20des%20fonctionnalit%C3%A9s%20de,hi%C3%A9rarchie%20des%20components%20au%20DOM.

**Sécurité** 

Construit de façon à prévenir du cross sites scripting.
Source : https://angular.io/guide/security#trusting-safe-values


### Comparaison de Angular, React et Vue 
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/comparatif%20reactg%20angular%20vue.png)
source : https://medium.com/@SkeptRaiser/pourquoi-sommes-nous-pass%C3%A9-de-angular-2-%C3%A0-vue-js-et-pourquoi-nous-navons-pas-choisi-react-2d6376f95562

Dans le cadre de ce projet certains point sont plus importants que d'autres comme par exemple : 
- intégrabilité à bootstrap,
- la communauté,
- la stabilité,
- la documentation,
- la réutilisation du code, 
- la facilité d'apprentissage.

Lorsque l'on regarde toutes ces choses, on peut voir que les 3 framesworks sont à peu près égaux. Cependant, la faculté de angular à permettre la programmation en typescript et non pas seulement en javascript comme les deux autres a beaucoup joué dans notre choix.

### 2. Justification du choix pour la mise en oeuvre du CSS (Framework?)

Pour la partie css, nous avons utilisé bootstrap v4 qui nous permet de gagner un temps considérable. Bootstrap découpe la page sous forme de tableaux avec des cases comme dans un jeu d'échec. Il suffit de donner la case dans laquelle l'élément doit se trouver sous forme de class pour le placer. 

Nous nous sommes basé sur la majorité des architectures des principaux site e-commerces tels que amazon, alibbaba, vandenborre,etc et j'ai déduit une ligne conductrice de ceux-ci. 
* Boutons de barre de navigation à gauche.
* Bouton de login barre de navigation à droite.
* Titre le plus à gauche de la barre.
* Articles affichés sous forme de case avec photo, nom et prix.

Nous avons décidé d'utiliser bootstrap afin de pouvoir utiliser les templates gratuits. L'utilisation de bootstrap nous a fait gagner du temps de par le fait qu'au lieu de faire tout le css d'un élément l'ajout d'une class bootstrap suffit à lui donner l'aspect voulu. 

### 3. Organisation du code

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/organisation%20angular.PNG)

- Le dossier app/component contient tout les dossier des différentes pages web. Un dossier équivaut à une page web. Ces dossier sont constitués de 3 fichier page.component.ts, page.component.scss et page.component.html
> - page.component.ts contient les fonction js et rend la page dynamique
> - page.component.scss contient le style de la page.component.html
> - page.component.html contient les éléments à afficher sur le navigateur
- Le fichier app.module.ts contient tout les modules installés
- le fichier app-routing.module.ts permet le routage entre les différentes pages web.
- Le dossier service contient des classes utilisées par diverses page web.

### 4. Apparence

1. page reprenant les produits

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image1wiki.PNG)

2. la page pour modifier la composition de son panier 

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image2wiki.PNG)

3. la page de reprise de la date

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image3wiki.PNG)

4. récapitulatif des informations de la commande

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image4wiki.PNG)


Les résultats sont assez proches des maquettes. 

### 5.  Fonctionnement
Exemple : validation d'une commande

* Le client clique sur le bouton valider la commande
* Il fait appel à la fonction `postfonction()` se trouvant dans le fichier checkout.ts. 
* Cette fonction récupère le tableau contenant les produits et quantités ainsi que le tableau contenant les totaux. 
* Ceux-ci sont placés dans un array et sont ensuite envoyés à l'api order. 
* Cette api reçoit le tableau et effectue le traitement expliqué ci-dessus. 
* Une fois ce traitement fait, une api confirm_order renvoie un tableau contenant le numéro de commande, le nom du client, la date de réception de la commande. 
* Ce tableau sera récupéré grâce à un get de la fonction contenue dans le fichier order_confirmed.ts qui utilisera ces données pour les afficher à l'écran grâce au fichier order_confirm.html afin que le client reçoive un message de validation de sa commande.