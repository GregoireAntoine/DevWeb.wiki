# Description générale du projet

## 1. Contexte

Le boulanger commence à perdre trop de temps à prendre les nombreuses commandes passées par téléphone et souhaite se décharger de cette masse de travail grâce à un site web sur lequel les clients pourraient commander.

## 2. Présentation du client et de son domaine d'activité

Le client est un boulanger dans la région de Mazy. Cette boulangerie propose à la vente du pain blanc, pain gris, baguette blanche, baguette grise, et quelques viennoiseries. Les clients peuvent soit se rendre dans la boulangerie et y acheter directement les produits qu'ils veulent, soit passer leur commande par téléphone pour ensuite se rendre en boutique, payer et récupérer leur commande. 

## 3. Description du besoin

#### Besoins fonctionnels

**Processus**
- La validation de la commande doit envoyer une notification au boulanger
- Le client reçoit automatiquement un mail de confirmation de la commande quand il a commandé 
- Le boulanger reçoit un mail quand un client remplit le formulaire de contact

**Actions de saisie, de modification ou de suppression:**
- Le client peut ajouter un article à son panier
- Le client peut modifier la quantité d’articles dans son panier
- Le client peut supprimer un produit dans son panier
- Le client peut supprimer tout son panier
- Le client peut encoder une date de réception de la commande
- Le boulanger peut ajouter, modifier ou supprimer un produit
- Le boulanger peut ajouter ou supprimer un utilisateur 

**Authentification et inscription**
- Le client doit entrer un nom d’utilisateur et un mot de passe pour se connecter
- Le client doit être authentifié pour pouvoir commander

**Respect des obligations légales**
- L’utilisateur doit donner son consentement avant la collecte des données
- L’utilisateur est informé de la collecte des cookies
- L’utilisateur est informé sur la nature des données collectées et sa finalité
- L’utilisateur peut demander la suppression de son compte

#### Besoins non-fonctionnels

**Facilité d’utilisation**

- L’ensemble des pages doit être accessible en moins de 3 clics
- La commande doit pouvoir s’effectuer en moins de 5 clics

**Portabilité du système**

- Le site web doit être accessible aussi bien sur ordinateur que sur tablette et téléphone

**Maintenabilité du système**

- Le site web doit pouvoir gérer les erreurs et permettre au gestionnaire de faire les interventions nécessaires pour réparer celui-ci


## 4. Objectif / valeur ajoutée du projet pour le client

Grâce au site web développé, le boulanger pourra se consacrer à son corps de métier, la cuisine et la préparation de ses produits. Les notifications reçues directement sur son téléphone lui permettant de continuellement travailler à flux tendu. Cela lui donnera donc un gain de temps important.

## 5. Contraintes

**Contrainte de temps**

Le projet doit être disponible pour la rentrée académique 2022. 

**Contrainte de coût**

Le projet est estimé à 60 jours de travail par personne.

**Contrainte de portée**
Le projet est défini par différentes fonctionnalités telles que celles reprises dans les besoins fonctionnels et non fonctionnels

# Contacts avec le client
## 1. Organisation des interactions
Nous avons proposé au client d’adopter une méthodologie de projet AGILE. De cette manière, nous pouvons voir le client plus souvent et vérifier avec lui que cela correspond à ses attentes. 
De plus, le client était rassuré de savoir que son projet avançait et ravi de voir l’évolution et la valeur ajoutée à chaque fin de sprint.

## 2. Compte-rendu des contacts avec le client

| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|01/07/2022|Fonctionnalité du site |Décision des tâches que le site devra pouvoir effectuer|
| 03/07/2022 | Réflexion sur le design| Choix des couleurs et des templates|
|10/07/2022|Discussion ajout d'autres fonctionnalités et Récupération de tous les produits que le boulanger veut mettre sur le site | Validation du client pour autres fonctionnalités|
|17/07/2022|Démo de la page qui affiche les produits | Client demande page plus aérée|
| 24/07/2022   |Démo de la page qui affiche les produits, le tri des produits par catégorie       | Validation de la satisfaction des attentes du client|
|07/08/2022|Démo du panier et page d'accueil |Validation de la satisfaction des attentes du client|
|14/08/2022|Démo de l'envoi de la commande et de django admin lui permettant de voir toutes ses commandes |Validation de la satisfaction des attentes du client|
|21/08/2022|Présentation du site en ligne et explication de son utilisation | Client satisfait |


# [Backlog](https://github.com/GregoireAntoine/DevWeb/wiki/Backlog)

# Conception de l'UI

## 1. Présentation des principes de conception UI/UX 

Afin de créer une expérience utilisateur qui répond aux besoins des utilisateurs, nous avons créé le site web en vérifiant/validant 6 étapes clés. Le but étant d'avoir une conception orientée utilisateur.

* **Facilité d'accès**
> * Appellation : Chaque bouton et chaque page ont été appelés de façon claire et précise par rapport à ce qu'ils font ou traitent
> * Taille des éléments : Chaque élément a une taille suffisante pour que l'utilisateur n'ait pas besoin de s'y reprendre à 5 fois pour cliquer dessus.
> * Le site est facilement lisible : La taille de police utilisée n'est pas trop petite afin de permettre aux personnes âgées de pouvoir consulter le site sans problème.
* **Accessibilité**
> * Compatibilité avec tous les navigateurs : nous nous sommes assurés d'utiliser des technologies qui supportent les navigateurs principaux tels que ( Google chrome, Safari, Mozilla Firefox, Opéra, Microsoft Edge )
> * Temps de réponse :  nous avons fait en sorte que le temps de réponse des différents éléments du site web soit le plus court possible.
> * Facilité à comprendre le contenu et à se l’approprier : cela permet aux utilisateurs de ne pas être perdus sur le site et de toujours savoir où trouver l'information recherchée. 

* **Attractivité**
> * Palette de couleur et contraste : Nous avons utilisé la couleur de la boulangerie ( bleu clair ) en contraste avec beaucoup de blanc. Afin de faire ressortir les éléments importants de chaque page du reste des éléments moins importants.
> * Eléments graphiques : nous avons utilisé des éléments comme fontawesome ce qui nous permet d'intégrer des icônes qui sont très répandus et connus de beaucoup de gens. Cela nous permet d'être certains que les gens comprennent au premier coup d'oeil l'utilité des éléments présentant ces icônes.
> * Typographie :  Nous avons utilisé une typographie simple et que tous les navigateurs savent afficher.

* **Ergonomie**
> * Navigation : La navigation se fait via la barre de navigation qui est présente sur chaque page du site web. 
> * Structure : La structure a été pensée comme les grands sites de vente en ligne tels que amazon, rakuten,etc. Respecter la structure identique à chacun d'eux permet de ne pas perdre l'utilisateur dans l'utilisation du site web.
> * Cohérence : je me suis basé sur un framework bootstrap et donc ce framework apporte de l'homogénéité et de la cohérence de par le fait qu'il nous permet d'utiliser les mêmes composants à différents endroits du site.

* **Crédibilité**
> * Conformité : Le site présente une page de conditions de vente obligatoire pour cette catégorie de site.
> * Contenu vérifiable : Les différentes informations sur la boulangerie que contient la page home sont vérifiables sur internet que ce soit l'horaire ou l'adresse.
> * Choix approprié pour atteindre les objectifs : Chaque élément dont l'utilisateur aura besoin pour réaliser une action sera au format le plus adapté afin que celui-ci sache tout de suite comment s'y prendre.

* **Pertinence**
> * Fonctionnalité attendue : Les fonctionnalités de base de tout site de e-commerce tels que le compte utilisateur, voir les produits, commander, consulter ses commandes.  
> * Tests d’utilisation : J'ai laissé les membres de ma familles naviguer sur le site afin d'avoir un retour sur ce qui était bien et ce qui était à changer pour une utilisation plus simple.
> * Originalité : Afin que le site présente un intérêt aux yeux du client et ne soit pas exactement comme tous les autres sites de e-commerce, j'ai fait en sorte de personnaliser ce qui pouvait l'être afin de différencier mon site de celui des concurrents.

## 2. Design 

1. **Menu de navigation**

Barre de menu traditionnel horizontal. Celle-ci doit avoir un menu burger lorsque le site est ouvert sur un petit appareil style smartphone. Ce genre de menu est simple et compréhensible par l'utilisateur. 
 
2. **Le contenu**

Contenu éditorial qui se veut conçu sur les mêmes bases que le reste des autres sites d'e-commerce

3. **formulaire**

 Les formulaires sont toujours de la même structure si ce n'est le nombre d'entrées qui diffère et leur type.

4. **Processus de commande**

Pour le processus de commande, j'ai implémenté un fil d'Ariane permettant à l'utilisateur de voir toutes les étapes de commandes et de savoir où il en est dans ces étapes. 


***

**Page de connexion**
![page de connexion](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/298965872_433035848789762_4963138027736890583_n.png)

Page simple avec une image à gauche et 2 valeurs à rentré sur la droite dans un format form.

**Page d'enregistrement**

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/register%20page.PNG)

Page simple avec une image à gauche et 3 valeurs à rentré sur la droite dans un format form.

**Page de vérification de commande**

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/Checkout.PNG)

Un tableau contenant une ligne par produit et listant pour chaque ligne le nom du produit une image correspondante, la quantité du produit avec son prix.

**Page d'entrée de la date de récupération**

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/dateorder.PNG)

Page avec une image à gauche et un datepicker sur la droite et deux bouton, suivant ou précédent. 
**Page affichant les produits à l'utilisateur**

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/ecran%20de%20produit.PNG)

Les produits sont affichés par ligne de 3 sur un écran d'ordinateur et par ligne de 1 sur les plus petits écran style gsm.
La barre de navigation se transformera en barre de navigation burger afin de faciliter son utilisation sur petit écran.
**Page permettant l'envoi d'un message au boulanger**

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/message%20boulanger.PNG)

**Page affichant le panier**

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/panier.PNG)

