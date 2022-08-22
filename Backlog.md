|Titre|Product Backlog Item|Utilisateur|Auteur|
|-----|-----|-----|-----|
|Authentifier l'utilisateur|En tant qu'utilisateur enregistré, je souhaite me connecter à mon compte afin de pouvoir commander des produits et consulter les informations de mon compte.|utilisateur enregistré|Grégoire Antoine|
|Consulter son compte|En tant qu'utilisateur enregistré, je souhaite consulter mon compte afin de pouvoir voir mes informations personnelles et mes commandes passées.| utilisateur enregistré|Grégoire Antoine|
|Ajouter un produit|En tant qu'administrateur, je souhaite ajouter un produit afin qu'il soit disponible à la vente en ligne.|administrateur|Grégoire Antoine|
|Visualiser l'ensemble des produits dans la plateforme d'administration|En tant qu'administrateur, je souhaite voir l'ensemble de mes produits afin de savoir ce qui est disponible dans mon catalogue.|administrateur|Grégoire Antoine|
|Mettre à jour un produit|En tant qu'administrateur, je souhaite mettre à jour un produit afin de maintenir mon catalogue à jour (modification de prix, modification d'images, accessibilité sur le site, etc.)|administrateur|Grégoire Antoine|
|Rechercher un produit|En tant qu'administrateur, je souhaite rechercher un produit par son nom dans la plateforme d'administration afin de gagner du temps dans mes recherches.|administrateur|Grégoire Antoine|
|Créer un utilisateur "administrateur"|En tant qu'administrateur, je souhaite créer des utilisateurs avec des profils administrateurs afin de m'aider dans la gestion du site.|administrateur |Grégoire Antoine|
|Supprimer un utilisateur|En tant qu'administrateur, je souhaite supprimer un utilisateur afin d'enlever des utilisateurs inactifs et permettre à l'utilisateur d'exercer son droit à l'oubli (RGPD).|administrateur |Grégoire Antoine|
|Visualiser les commandes|En tant qu'administrateur, je souhaite voir les commandes afin de prévoir au mieux leur préparation.| administrateur |Grégoire Antoine|
|Visualiser les produits dans le site web|En tant qu'utilisateur enregistré, je souhaite voir l'entièreté des produits disponibles à la vente afin de les ajouter à mon panier.|utilisateur enregistré|Grégoire Antoine|
|Visualiser les produits dans le site web|En tant qu'utilisateur non enregistré, je souhaite voir l'entièreté des produits disponibles à la vente afin de me renseigner sur la gamme de produits proposés.|utilisateur non enregistré|Grégoire Antoine|
|Ajouter un produit au panier|En tant qu'utilisateur enregistré, je souhaite ajouter un produit dans mon panier afin de le commander|utilisateur enregistré|Grégoire Antoine|
|Visualiser le panier|En tant qu'utilisateur enregistré, je souhaite voir mon panier afin de faire des modifications préalables.|utilisateur enregistré|Grégoire Antoine|
|Valider une commande|En tant qu'utilisateur enregistré, je souhaite valider ma commande afin d'avoir les produits que je souhaite.|utilisateur enregistré|Grégoire Antoine|
|Envoyer mail de confirmation de la commande|En tant qu'utilisateur enregistré, je souhaite recevoir un mail de confirmation afin d'avoir une trace de ma commande.|utilisateur enregistré |Grégoire Antoine|
|Mail de notification|En tant qu'administrateur, je souhaite recevoir un mail afin d'être au courant des commandes reçues.|administrateur|Grégoire Antoine|
|Créer un compte utilisateur|En tant qu'utilisateur non enregistré, je souhaite créer un compte afin de pouvoir commander.|utilisateur non enregistré|Grégoire Antoine|
|Contacter la boulangerie par le site web|En tant qu'utilisateur non enregistré, je souhaite envoyer un message à l'administrateur afin de communiquer avec lui.|utilisateur enregistré|Grégoire Antoine|
|Supprimer une commande passée sur le site web|En tant qu'utilisateur enregistré, je souhaite supprimer une commande déjà passée afin qu'elle ne soit plus prise en compte.|utilisateur enregistré|Grégoire Antoine|
|Afficher les conditions générales de vente|En tant qu'utilisateur non enregistré, je souhaite avoir une page de conditions générales de vente afin d'être informer des règles suivies par le site web.|utilisateur non enregistré|Grégoire Antoine|
|Informations générales boulangerie|En tant qu'utilisateur non enregistré, je souhaite avoir les informations générales de la boulangerie ( horaire, adresse,...) afin d'être renseigné au mieux sur la boulangerie.|utilisateur non enregistré|Grégoire Antoine|
|Visualiser les meilleurs ventes|En tant qu'utilisateur non enregistré, je souhaite être informé des meilleures ventes afin d'être aidé dans mon choix.|utilisateur non enregistré|Grégoire Antoine|
|Modifier une commande passée|En tant qu'utilisateur, je souhaite pouvoir modifier les quantités de ma commande après avoir effectuer celle ci|utilisateur enregistré|Francois Temmerman|
# Liste des utilisateurs

* Administrateur : Il s'agit du boulanger. Il aura un accès à l'administrateur, à son site internet.

* Utilisateur enregistré : Il s'agit d'un client qui désire passer une commande. 

* Utilisateur : Il s'agit du visiteur ou futur client qui désire voir les produits qui sont disponibles dans sa boulangerie.

# User Stories

## Ajouter un produit
### Numéro de l'US
US-03

### Description
**En tant qu'** administrateur<br>
**je souhaite** ajouter un produit <br>
**afin** qu'il soit disponible à la vente en ligne.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'administrateur encode un produit dont le nom du produit n'existe pas dans le système
**Etant donné** L'administrateur est authentifié,<br>
**et** qu'il est sur la page des produits dans l'interface d'administration,<br>
**et** que le nom du produit n'existe pas dans le système<br>
**Quand** je clique sur ajouter<br>
**Alors** je vois apparaitre un message de succès <br>

#### Scénario 2 : L'administrateur encode un produit dont le nom du produit existe dans le système
**Etant donné** L'administrateur est authentifié,<br>
**et** qu'il est sur la page des produits dans l'interface d'administration,<br>
**et** que le nom du produit existe dans le système<br>
**Quand** je clique sur ajouter<br>
**Alors** je vois apparaitre un message d'erreur m'indiquant que le produit existe déjà. <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
5 points

### Découpe en tâches
* Mettre en place le système d'administration de django.
* Mettre en place une contrainte d'unicité sur le nom du produit.
* Permettre l'ajout d'un produit dans la plateforme d'administration.
* Avoir une page de produit.
***
## Visualiser l'ensemble des produits dans la plateforme d'administration
### Numéro de l'US
US-04

### Description
**En tant qu'**administrateur  <br>
**je souhaite** voir l'ensemble de mes produits <br>
**afin** de savoir ce qui est disponible dans mon catalogue.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'administrateur consulte les produits dans son catalogue
**Etant donné** que l'administrateur est authentifié<br> 
**Quand** il accède à la page listant les produits<br>
**Alors** il voit apparaitre la liste des produits présents dans son catalogue en ligne. <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
5 points

### Découpe en tâches
* Mettre en place le système d'administration de django.
* Avoir une page de produit.

***
## Créer un utilisateur "administrateur"
### Numéro de l'US
US-07

### Description
**En tant qu'** administrateur <br>
**je souhaite** créer des utilisateurs avec des profils administrateurs <br>
**afin** de m'aider dans la gestion du site.

#### Maquettes

### Critère d'acceptation : 


#### Scénario 1 : L'administrateur crée un utilisateur et il n'existe pas dans le système
**Etant donné** que l'administrateur est authentifié,<br>
**et** qu'il accède à la page des utilisateurs,<br>
**Quand** il remplit les informations nécessaires à la création d'un utilisateur et qu'il clique sur créer <br>
**Alors** il voit apparaitre un message de succès lui indiquant que l'utilisateur est bien créé.<br>

#### Scénario 2: L'administrateur crée un utilisateur et il existe déjà dans le système
**Etant donné** que l'administrateur est authentifié,<br>
**et** qu'il accède à la page des utilisateurs,<br>
**Quand** il remplit les informations nécessaires à la création d'un utilisateur et qu'il clique sur créer <br>
**Alors** il voit apparaitre un message d'erreur lui indiquant que l'utilisateur existe déjà.<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points
### Découpe en tâches
* Mettre en place le système d'administration de django.
* Mettre en place la page d'utilisateur
* Permettre l'ajout d'utilisateurs.
* Mettre contrainte d'unicité sur le nom d'utilisateur.
***
## Visualiser les commandes 
### Numéro de l'US
US-09

### Description
**En tant qu'** administrateur <br>
**je souhaite** voir les commandes <br>
**afin** prévoir au mieux leurs préparations.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'administrateur visualise les commandes  
**Etant donné** que l'administrateur est authentifié,<br>
**Quand** il accède à la page des commandes ,<br>
**Alors** il voit apparaitre une liste avec toutes les commandes,<br>




### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
5 points
### Découpe en tâches
* Mettre en place le système d'administration de django.
* Mettre en place la page de commande.

***

## Visualiser les produits dans le site web 
### Numéro de l'US
US-10

### Description
**En tant que** utilisateur enregistré <br>
**je souhaite** voir l'entièreté des produits disponibles à la vente <br>
**afin** de les ajouter à mon panier.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/ecran%20de%20produit.PNG)
### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur enregistré visualise les différents produits à la vente  
**Etant donné** que l'utilisateur est authentifié,   <br>
**Quand** il clique dans la barre de navigation sur les produits<br>
**Alors**il est redirigé vers la page des produits qui sont en vente,<br>
**et** peut ajouter les produits à son panier avec la quantité souhaitée <br>



### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points
### Découpe en tâches
* Mettre en place la page affichant les produits
* Mettre en place une api permettant de récupérer les produits disponibles.
***
## Visualiser les produits dans le site web 
### Numéro de l'US
US-11

### Description
**En tant que** utilisateur  <br>
**je souhaite** voir l'entièreté des produits disponibles à la vente  <br>
**afin** de me renseigner sur la gamme de produit proposé.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/ecran%20de%20produit.PNG)
### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur visualise les différents produits à la vente  
**Etant donné** que l'utilisateur n'est pas authentifié,   <br>
**Quand** il clique dans la barre de navigation sur les produits<br>
**Alors**il est redirigé vers la page des produits qui sont en vente.<br>


### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points
### Découpe en tâches
* Mettre en place la page affichant les produits
* Mettre en place une api permettant de récupérer les produits disponibles.





***
## Ajouter un produit au panier
### Numéro de l'US
US-12

### Description
**En tant que** utilisateur enregistré<br>
**je souhaite** ajouter un produit dans mon panier <br>
**afin** de le commander

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : l'utilisateur est authentifié 
**Etant donné** l'utilisateur est authentifié   <br>
**Quand** il clique sur le bouton "ajouter au panier" d'un produit,<br>
**Alors** le produit est rajouté à son panier<br>


### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points
### Découpe en tâches
* Mettre en place le panier.
* Créer une page produit
* Créer un bouton d'ajout au panier
* Créer une liste permettant de sélectionner la quantité.
***

## Visualiser le panier
### Numéro de l'US
US-13

### Description
**En tant que** utilisateur enregistré  <br>
**je souhaite** voir mon panier <br>
**afin** de faire des modifications préalables.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/panier.PNG)
### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur enregistré visualise son panier 
**Etant donné** que l'utilisateur est authentifié,   <br>
**Quand** je clique dans la barre de navigation sur l'icône du panier <br>
**Alors** il est redirigé vers la page panier,<br>
**et** voit les produits qu'il a ajouté à son panier ( Nom, prix, quantité ). <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points

### Découpe en tâches
* Créer la page affichant le panier 
* Créer des conditions particulières d'affichage en cas de panier vide.
* Créer le panier
***
## Valider une commande 
### Numéro de l'US
US-14

### Description
**En tant que** utilisateur enregistré<br>
**je souhaite** valider ma commande <br>
**afin** d'avoir les produits que je souhaite.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur enregistré valide sa commande
**Etant donné** l'utilisateur est enregistré,   <br>
**et** que son panier contient au moins un article.
**et** qu'il a encodé la date de réception
**Quand** il clique sur le bouton valider commande <br>
**Alors**la commande est enregistrée <br>
**et** il est redirigé vers une page de confirmation  <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points

### Découpe en tâches
* Créer la page de `checkout` 
* Créer la page de récupération de date 
* Créer l'api de mise en db de la commande
* Créer l'api d'envoi de message de confirmation
* Créer le page de confirmation de commande
* Créer le message d'erreur

***
## Mail de notification
### Numéro de l'US
US-16

### Description
**En tant que** administrateur  <br>
**je souhaite** recevoir un mail <br>
**afin** d'être au courant des commandes reçues.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : Une commande est passée
**Etant donné** une commande est passée,   <br>
**Quand** je regarde mes mails <br>
**Alors** j'ai reçu un mail contenant une commande et toutes ses informations.<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points

### Découpe en tâches
* Mettre en place l'envoi de mails


***

## Consulter son compte

### Numéro de l'US
 US-02

### Description
**En tant que** utilisateur enregistré, <br>
**je souhaite** consulter mon compte <br>
**afin de** pouvoir voir mes informations personnelles et mes commandes passées.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/mon%20compte.PNG)

### Critère d'acceptation : 
#### Scénario 1 : L'utilisateur enregistré veut accéder à son compte
**Etant donné** que je suis authentifié<br>
**Quand** je clique sur le bouton "Mon Compte"<br>
**Alors** je suis redirigé vers la page avec mon compte <br>
**et** je peux consulter les détails de mon compte et mes commandes.<br>
 
Prérequis : l'utilisateur doit être connecté au système voir US-01.

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code
* Avoir réalisé US-01 

### Estimation du temps 
10 Points

### Découpe en tâches
* Création d'une page de connexion.



***

## Authentifier l'utilisateur
### Numéro de l'US
US-01

### Description
**En tant que** utilisateur enregistré <br>
**je souhaite** me connecter à mon compte <br>
**afin** de pouvoir commander des produits et consulter les informations de mon compte.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/298965872_433035848789762_4963138027736890583_n.png)
### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur enregistré introduit une combinaison de nom d'utilisateur et mot de passe correct. 
**Etant donné** que j'ai utilisé une combinaison de nom d'utilisateur et mot de passe correct,<br>
**Quand** je clique sur le bouton Login<br>
**Alors** je suis redirigé vers la page d'acceuil <br>

#### Scénario 2 : L'utilisateur enregistré introduit une combinaison de nom d'utilisateur et mot de passe incorrect. 
**Etant donné** que j'ai utilisé une combinaison de nom d'utilisateur et mot de passe incorrect,<br>
**Quand** je clique sur le bouton Login<br>
**Alors** Un message d'erreur s'affiche en dessous du bouton Login<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 Points

### Découpe en tâches
* Mettre en place une page avec un formulaire de connexion




***

## Supprimer une commande passée sur le site web
### Numéro de l'US
US-19

### Description
**En tant que** utilisateur enregistré<br>
**je souhaite** supprimer une commande déjà passée <br>
**afin** qu'elle ne soit plus prise en compte.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/mon%20compte.PNG)
### Critère d'acceptation : 

#### Scénario 1 : la commande existe et l'utilisateur est enregistré
**Etant donné** que l'utilisateur est authentifié,   <br>
**et** que la commande existe <br>
**Quand** je clique sur le bouton supprimer<br>
**Alors** la page des commandes est mis à jour .<br>
**et** je ne vois plus cette commande qui est supprimée.


### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place la page de compte US-
* Avoir mis en place US-02


***


## Mettre à jour un produit
### Numéro de l'US
US-05

### Description
**En tant qu'** administrateur, <br>
**je souhaite** mettre à jour un produit  <br>
**afin** de maintenir mon catalogue à jour (modification de prix, modification d'images, accessibilité sur le site, etc.)

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'administrateur met à jour un produit
**Etant donné** que l'administrateur est authentifié,<br>
**et** qu'il accède à la page produit <br>
**et** clique sur un des produits <br>
**Quand** il clique sur le bouton modifier <br>
**Alors** il peut modifier l'ensemble des caractéristiques du produit séléctionné <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
5 points
### Découpe en tâches
 * Mettre en place le système d'administration de django.
* Permettre l'édition d'un produit.




***


## Rechercher un produit 

### Numéro de l'US
US -06

### Description
**En tant qu'** administrateur, <br>
**je souhaite** rechercher un produit par son nom dans la plateforme d'administration, <br>
**afin**  de gagner du temps dans mes recherches.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'administrateur recherche un produit qui existe dans le système
**Etant donné** que l'administrateur est authentifié<br>
**et** qu'il se trouve sur la page des produits,<br>
**Quand** il tape le nom du produit dans la barre de recherche, <br>
**et** qu'il clique sur le bouton rechercher<br>
**Alors** il voit apparaitre le produit qu'il recherche <br>

#### Scénario 2 : L'administrateur recherche un produit qui n'existe pas dans le système
**Etant donné** que l'administrateur est authentifié<br>
**et** qu'il se trouve sur la page des produits,<br>
**Quand** il tape le nom du produit dans la barre de recherche, <br>
**et** qu'il clique sur le bouton rechercher<br>
**Alors** il ne voit apparaitre aucun produit <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
5 points

### Découpe en tâches
* Mettre en place le système d'administration de django.
* Mettre en place un système de recherche par le nom du produit


***



## Supprimer un utilisateur 
### Numéro de l'US
US-08

### Description
**En tant qu'** administrateur <br>
**je souhaite** supprimer un utilisateur <br>
**afin** d'enlever des utilisateurs inactifs et permettre à l'utilisateur d'exercer son droit à l'oubli (RGPD).

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'administrateur reçoit une demande de suppression de compte et l'utilisateur existe dans le système.
**Etant donné** que l'administrateur a reçu une demande de suppression de compte avec le nom de l'utilisateur à supprimer, <br>
**et** que l'administrateur est authentifié,<br>
**et** qu'il accède à la page des utilisateurs,
**Quand** il recherche l'utilisateur par son nom,<br>
**et** qu'il clique sur rechercher, <br>
**et** qu'il obtient un utilisateur<br>
**et** qu'il clique sur le bouton supprimer<br>
**Alors** l'utilisateur est supprimé,<br>


#### Scénario 2 : L'administrateur reçoit une demande de suppression de compte et l'utilisateur n'existe pas dans le système.
**Etant donné** que l'administrateur a reçu une demande de suppression de compte avec le nom de l'utilisateur à supprimer, <br>
**et** que l'administrateur est authentifié,<br>
**et** qu'il accède à la page des utilisateurs,<br>
**Quand** il recherche l'utilisateur par son nom,<br>
**et** qu'il clique sur rechercher, <br>
**et** qu'il n'obtient pas d'utilisateur<br>
**Alors** il ne peut rien supprimer<br>

#### Scénario 3 : L'administrateur supprime les utilisateurs inactifs
**Etant donné** que l'administrateur est authentifié<br>
**et** qu'il accède à la page des utilisateurs<br>
**Quand** il recherche les utilisateurs s'étant connectés depuis plus d'un 1 an. <br>
**et** qu'il les sélectionne <br>
**et** qu'il clique sur le bouton supprimer
**Alors** Les utilisateurs ne sont plus présents sur le système. <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
5 points
### Découpe en tâches
* Mettre en place le système d'administration de django.
* Mettre en place la page des utilisateurs
* Mettre en place la recherche par le nom
* Mettre en place la suppression d'un utilisateur
***



## Envoyer mail de confirmation de la commande
### Numéro de l'US
US-15

### Description
**En tant que** utilisateur enregistré<br>
**je souhaite** recevoir un mail de confirmation <br>
**afin** d'avoir une trace de ma commande.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur enregistré a validé sa commande et reçoit un mail de confirmation
**Etant donné** que l'utilisateur est authentifié,   <br>
**et** que sa commande est valide <br>
**Quand** sa commande est enregistée <br>
**Alors** il reçoit un mail de confirmation avec les informations de sa commande.<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place l'envoi de mails
* Mettre en place l'enregistrement de commandes 



***


## Créer un compte utilisateur
### Numéro de l'US
US-17

### Description
**En tant que** utilisateur non enregistré<br>
**je souhaite** créer un compte <br>
**afin** de pouvoir commander.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/register%20page.PNG)
### Critère d'acceptation : 

#### Scénario 1 L'utilisateur non enregistré crée un compte avec une adresse e-mail qui n'existe pas.
**Etant donné** l'utilisateur encode une adresse e-mail valide, un mot de passe et un nom d'utilisateur.   <br>
**Quand** il clique sur le bouton valider <br>
**Alors** son compte est créé<br>
**et** il est redirigé vers la page de connexion.

#### Scénario 2 L'utilisateur non enregistré crée un compte avec une adresse e-mail qui existe.
**Etant donné** l'utilisateur encode une adresse e-mail non valide, un mot de passe et un nom d'utilisateur.   <br>
**Quand** il clique sur le bouton valider <br>
**Alors** son compte n'est pas créé<br>
**et** il reçoit un message d'erreur.


### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
20 points

### Découpe en tâches
* Créer la page d'inscription.
* Créer la page de connexion.

***

## Contacter la boulangerie par le site web
### Numéro de l'US
US-18

### Description
**En tant que** utilisateur non enregistré <br>
**je souhaite** envoyé un message à l'administrateur <br>
**afin** de communiquer avec lui.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/message%20boulanger.PNG)
### Critère d'acceptation : 

#### Scénario 1 L'utilisateur envoi un message contenant un sujet et un message
**Etant donné** que l'utilisateur est authentifié,   <br>
**et** que le message est valide <br>
**et** que le sujet est valide <br>
**Quand** je clique sur le bouton envoyé <br>
**Alors** Je reçois un message de succès.<br>
**et** le message est envoyé au boulanger

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Créer la section de message
* Rendre obligatoire la présence d'un sujet
* Rendre obligatoire la présence d'un message 



## Afficher les conditions générales de vente
### Numéro de l'US
US-20

### Description
**En tant que** utilisateur non enregistré,<br>
**je souhaite** avoir une page de conditions générales de vente <br>
**afin** d'être informé des règles suivies par le site web.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/cdv.PNG)
### Critère d'acceptation : 

#### Scénario 1 : l'utilisateur non enregistré se rend sur la page des conditions générales de vente
**Etant donné** que l'utilisateur est non authentifié   <br>
**Quand** il clique sur le bouton CDV<br>
**Alors** il est redirigé vers la page de conditions générales de vente .<br>



### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
5 points

### Découpe en tâches
* Mettre en place la page des conditions générales de vente


***


## Informations générales boulangerie
### Numéro de l'US
US-21

### Description
**En tant que** utilisateur non enregistré<br>
**je souhaite** avoir les informations générales de la boulangerie ( horaire, adresse,...) <br>
**afin** d'être le plus renseigné sur la boulangerie.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : l'utilisateur non enregistré se rend sur la page d'accueil
**Etant donné** que l'utilisateur n'est pas authentifié,   <br>
**Quand** il clique sur le bouton doratiotto<br>
**Alors** il arrive sur la page d'accueil<br>
**et** y trouve toutes les informations à propos de la boulangerie.




### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place la page d'accueil
* Mettre en place la section d'informations générales.



## Visualiser les meilleures ventes
### Numéro de l'US
US-22

### Description
**En tant que** utilisateur non enregistré <br>
**je souhaite** être informé des meilleures ventes. <br>
**afin** d'être aidé dans mon choix.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/meilleurs%20ventes.PNG)
### Critère d'acceptation : 

#### Scénario 1 : l'utilisateur non enregistré voit les meilleures ventes
**Etant donné** l'utilisateur n'est pas authentifié,   <br>
**Quand** il se trouve sur la page d'accueil<br>
**Alors** il voit les produits les plus vendus. <br>


## Modifier une commandeeffectuer
### Numéro de l'US
US-23

### Description
**En tant que** utilisateur enregistré <br>
**je souhaite** pouvoir modifier ma commande après avoir valider celle-ci <br>
**afin** de pouvoir modifier une éventuelle erreur.

#### Scénario 1 : l'utilisateur  enregistré voit dans son profil les commandes passée et dispose d'un bouton qui affiche un champ texte pour y indiquer la quantité à modifier.


### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Créer la page d'accueil
* Mettre la section des meilleures ventes