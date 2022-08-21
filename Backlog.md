|Titre|Product Backlog Item|Utilisateur|
|-----|-----|-----|
|Authentification du client|En tant que utilisateur, je souhaite me connecter à mon compte afin de pouvoir commander des produits et consulter les informations de mon compte.|Utilisateur|
|Consultation du compte|En tant que utilisateur enregistré, je souhaite consulter mon compte afin de pouvoir consulter son compte et ses commandes passées.|Utilisateur enregistré|
|Ajout d'un produit| En tant qu'administrateur je souhaite ajouter un produit afin qu'il soit disponible à la vente en ligne.|administrateur|
|Voir l'ensemble des produits|En tant qu'administrateur je souhaite voir l'ensemble de mes produits afin de coir ce qui est disponible dans mon catalogue|administrateur|
|Mettre à jour un produit|En tant qu'administrateur, je souhaite mettre à jour un produit afin de maintenir mon catalogue à jour (modification de prix, modification d'images, accessibilité sur le site)|administrateur|
|Rechercher un produit avec son nom| En tant qu'** administrateur, je souhaite rechercher un produit dans l'administration grâce à son nom, afin de gagner du temps dans mes recherches. |administrateur|
|Création utilisateur droit administrateur|En tant qu'administrateur je souhaite créer des utilisateurs avec des profils administrateurs afin de m'aider dans la gestion du site.|administrateur|
|Suppression utilisateur|En tant qu'administrateur je souhaite supprimer un compte utilisateur 
afin de respecter la lois européenne RGPD.|administrateur|
|Voir toutes les commandes |En tant qu'administrateur je souhaite voir toutes les commandes afin prévoir au mieux leurs préparations.|administrateur|
|Voir produits|En tant que utilisateur authentifié je souhaite voir l'entièreté des produit disponibles à la vente afin de les ajouter à mon panier.|utilisateur authentifié|
|Voir produits|En tant que utilisateur non authentifié je souhaite voir l'entièreté des produit disponibles à la vente afin de me renseigner sur la gamme de produit proposé|utilisateur non authentifié|
|Ajouter produits au panier|En tant que utilisateur authentifié je souhaite ajouter des produits dans mon panier afin de les commander|utilisateur authentifié|
|Voir panier|En tant que utilisateur authentifier je souhaite voir l'entièreté de panier afin de savoir si ma commande est complète.|utilisateur authentifier|
|Voir panier|En tant que utilisateur non authentifier je souhaite voir l'entièreté de panier afin de savoir si ma commande est complète.|utilisateur non authentifier|
|Valider commande|En tant que utilisateur authentifier je souhaite valider ma commande afin de la transmettre au boulanger| utilisateur authentifier|
|Mail de confirmation|En tant que utilisateur authentifier je souhaite recevoir un mail de confirmation afin d'avoir une trace pour moi de ma commande.|utilisateur authentifier|
|Mail de notification|En tant que administrateur je souhaite recevoir un mail afin d'être au courant des commandes reçues.|administrateur|
|Création d'un compte utilisateur|En tant que utilisateur non identifié je souhaite créer un compte afin** de pouvoir commander.|utilisateur non identifié|
|Envoi d'un message au boulanger|En tant que utilisateur identifié je souhaite envoyé un message à l'administrateur afin de communiquer avec l'administrateur.|utilisateur identifié|
|Supprimer une commande passée|En tant que utilisateur identifié je souhaite supprimer une commande déjà passée afin qu'elle ne soit plus prise en compte.|utilisateur identifié|
|Conditions Générales de ventes|En tant que administrateur je souhaite avoir une page de conditions générale de vente afin d'être en ordre avec la loi.|administrateur|
|choisir la date de réception de ma commande|En tant que utilisateur authentifié je souhaite pouvoir choisir la date de réception de ma commande dans les date proposée par la boulangerie afin de la prévoir à un moment qui m'arrange.|utilisateur authentifié|
|être informé des meilleurs ventes|En tant que utilisateur authentifié je souhaite être informé des meilleurs ventes. afin d'être aidé dans mon choix.|utilisateur authentifié|
|être informé des meilleurs ventes|En tant que utilisateur non authentifié je souhaite être informé des meilleurs ventes. afin d'être aidé dans mon choix.|utilisateur non authentifié|
|informations générales de la boulangerie|En tant que utilisateur non authentifié je souhaite avoir les informations générales de la boulangerie ( horaire, adresse,...) afin d'être le plus renseigné sur la boulangerie.|utilisateur non authentifié|
# Liste des utilisateurs

* Administrateur : Il s'agit du boulanger. Il aura un accès à l'administrateur, à son site internet.

* Utilisateur enregistré : Il s'agit d'un client qui désire passer une commande. 

* Utilisateur : Il s'agit du visiteur ou futur client qui désire voir les produits qui sont disponible dans sa boulangerie.

# User Stories


## Authentifier l'utilisateur
### Numéro de l'US
US-01

### Description
**En tant que** utilisateur <br>
**je souhaite** me connecter à mon compte <br>
**afin** de pouvoir commander des produits et consulter les informations de mon compte.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/298965872_433035848789762_4963138027736890583_n.png)
### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur introduit une combinaison de nom d'utilisateur et mot de passe correct. 
**Etant donné** que j'ai utilisé une combinaison de nom d'utilisateur et mot de passe correct,<br>
**Quand** je clique sur le bouton Login<br>
**Alors** je suis redirigé vers la page d'acceuil <br>

#### Scénario 2 : L'utilisateur introduit une combinaison de nom d'utilisateur et mot de passe incorrect. 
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

## Consulter son compte

### Numéro de l'US
 US-02

### Description
**En tant que** client, <br>
**je souhaite** consulter mon compte <br>
**afin de** pouvoir voir mes informations personnelles et mes commandes passées.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/mon%20compte.PNG)

### Critère d'acceptation : 
#### Scénario 1 : L'utilisateur enregistré est authentifié et veut accéder à son compte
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

## Visualiser l'ensemble des produits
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
**Alors** il voit apparaitre la liste des produits présent dans son catalogue en ligne. <br>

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

## Créer un utilisateur "administrateur"
### Numéro de l'US
US-07

### Description
**En tant qu'** administrateur <br>
**je souhaite** créer des utilisateurs avec des profils administrateurs <br>
**afin** de m'aider dans la gestion du site.

#### Maquettes

### Critère d'acceptation : 


#### Scénario 1 : L'administrateur créé un utilisateur et il n'existe pas dans le système
**Etant donné** que l'administrateur est authentifié,<br>
**et** qu'il accède à la page des utilisateurs,<br>
**Quand** il rempli les informations nécessaire à la création d'un utilisateur et qu'il clique sur créer <br>
**Alors** il voit apparaitre un message de succès lui indiquant que l'utilisateur est bien créé.<br>

#### Scénario 2: L'administrateur créé un utilisateur et il existe déjà dans le système
**Etant donné** que l'administrateur est authentifié,<br>
**et** qu'il accède à la page des utilisateurs,<br>
**Quand** il rempli les informations nécessaire à la création d'un utilisateur et qu'il clique sur créer <br>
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
* Permettre l'ajout d'utilisateur.
* Mettre contrainte d'unicité sur le nom d'utilisateur.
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
**Etant donné** que l'utilisateur existe  <br>
**Quand** je sélectionne un utilisateur,<br>
**et** que je clique sur supprimer, <br>
**Alors** je vois apparaitre un message de succès,<br>
**et** je ne vois plus le compte ni ses informations. <br>

#### Scénario 2 : L'administrateur reçoit une demande de suppression de compte et l'utilisateur n'existe pas dans le système.
**Etant donné** que l'utilisateur n'existe pas<br>
**Quand** je créer son compte <br>
**Alors** je vois apparaitre un message de succès <br>

#### Scénario 3 : L'administrateur supprime les utilisateurs inactifs
**Etant donné** que l'administrateur est authentifié<br>
**et** qu'il accède à la page des utilisateurs<br>
**Quand** il recherche les utilisateurs s'étant connecté depuis plus d'un 1 an. <br>
**et** qu'il les sélectionnes <br>
**et** qu'il clique sur le bouton supprimer
**Alors** L'utilisateurs ne sont plus présent sur le système. <br>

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

***

## Voir entièreté commande 
### Numéro de l'US
US-09

### Description
**En tant qu'** administrateur <br>
**je souhaite** voir l'entièreté des commandes <br>
**afin** prévoir au mieux leurs préparations.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : Il y a des commandes  
**Etant donné** que il y a des commandes   <br>
**Quand** je sélectionne la table product dans django admin,<br>
**Alors** je vois apparaitre une liste avec toute les commandes,<br>
**et** leurs informations. <br>

#### Scénario 2 : Il n'y a pas de commande  
**Etant donné** que il n'y a pas de commande     <br>
**Quand** je sélectionne la table product dans django admin,<br>
**Alors** je vois apparaitre une liste vide.<br>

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

***

## Voir produits
### Numéro de l'US
US-10

### Description
**En tant que** utilisateur connecté <br>
**je souhaite** voir l'entièreté des produit disponibles à la vente <br>
**afin** de les ajouter à mon panier.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/ecran%20de%20produit.PNG)
### Critère d'acceptation : 

#### Scénario 1 : il existe des produits  
**Etant donné** qu'il existe des produits,   <br>
**Quand** je clique sur le bouton produit<br>
**Alors** je suis redirigé vers la page,<br>
**et** je vois l'entièreté des produits disponibles <br>

#### Scénario 2 : Il n'existe pas de produits  
**Etant donné** qu'il existe pas de produits,     <br>
**Quand** je sélectionne la table product dans django admin,<br>
**Alors** je vois apparaitre une page indiquant qu'il n'y aucuns produits disponibles.<br>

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
* Mettre en plâce une api permettant de récupérer les produits disponible.

***

## Voir produits
### Numéro de l'US
US-11

### Description
**En tant que** utilisateur  <br>
**je souhaite** voir l'entièreté des produit disponibles à la vente <br>
**afin** de me renseigner sur la gamme de produit proposé.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/ecran%20de%20produit.PNG)
### Critère d'acceptation : 

#### Scénario 1 : il existe des produits  
**Etant donné** qu'il existe des produits,   <br>
**Quand** je clique sur le bouton produit<br>
**Alors** je suis redirigé vers la page,<br>
**et** je vois l'entièreté des produits disponibles <br>

#### Scénario 2 : Il n'existe pas de produits  
**Etant donné** qu'il existe pas de produits,     <br>
**Quand** je sélectionne la table product dans django admin,<br>
**Alors** je vois apparaitre une page indiquant qu'il n'y aucuns produits disponibles.<br>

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
* Mettre en place une api permettant de récupérer les produits disponible.

***

## Ajouter produits au panier
### Numéro de l'US
US-12

### Description
**En tant que** utilisateur connecté <br>
**je souhaite** ajouter des produits dans mon panier <br>
**afin** de les commander

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : Je suis authentifier et il existe des produits
**Etant donné** qu'il existe des produits,   <br>
**et** que je suis authentifié,<br>
**Quand** je clique sur le bouton "ajouter au panier" d'un produit,<br>
**Alors** le produit est rajouter à mon panier<br>


#### Scénario 2 : Il n'existe pas de produits et je suis authentifié 
**Etant donné** qu'il existe pas de produits,     <br>
**Quand** je sélectionne la table product dans django admin,<br>
**Alors** je vois apparaitre une page indiquant qu'il n'y aucuns produits disponibles.<br>

#### Scénario 3 : Il n'existe pas de produits et je ne suis pas authentifié 
**Etant donné** qu'il existe pas de produits,     <br>
**Quand** je sélectionne la table product dans django admin,<br>
**Alors** je vois apparaitre une page indiquant qu'il n'y aucuns produits disponibles.<br>

#### Scénario 4 : Je ne suis pas authentifier et il existe des produits
**Etant donné** qu'il existe des produits,   <br>
**et** que je ne suis pas authentifié,<br>
**Quand** je suis sur la page produits,<br>
**Alors** je n'est pas de boutons pour ajouter des produits dans mon panier<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points
### Découpe en tâches
* Mettre en place la class panier.

***
## Voir panier
### Numéro de l'US
US-13

### Description
**En tant que** utilisateur authentifier  <br>
**je souhaite** voir l'entièreté de panier <br>
**afin** de savoir si ma commande est complète.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/panier.PNG)
### Critère d'acceptation : 

#### Scénario 1 : Panier est vide  
**Etant donné** que le panier est vide,   <br>
**Quand** je clique sur l'icon panier <br>
**Alors** je suis redirigé vers la page panier,<br>
**et** y lis que mon panier est vide avec un bouton m'invitant à être rediriger vers la page des produits pour en ajouter <br>

#### Scénario 2 : Panier contient des produits
**Etant donné** que le panier n'est pas vide,     <br>
**Quand** je clique sur l'icon panier,<br>
**Alors** je suis redirigé vers la page panier ,<br>
**et** y trouve tout mes produits sous forme de tableau.

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points

### Découpe en tâches
* Mettre en place la page affichant le panier


***
## Voir panier
### Numéro de l'US
US-14

### Description
**En tant que** utilisateur non authentifier  <br>
**je souhaite** voir l'entièreté de panier <br>
**afin** de savoir si ma commande est complète.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : je ne suis pas authentifier 
**Etant donné** que je ne suis pas authentifier ,   <br>
**Quand** je clique sur l'icon panier <br>
**Alors** je suis redirigé vers la page panier,<br>
**et** y lis que mon panier est vide avec un bouton m'invitant à être rediriger vers la page des produits pour en ajouter <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points

### Découpe en tâches
* Mettre en place la page affichant le panier


***

## Valider commande
### Numéro de l'US
US-15

### Description
**En tant que** utilisateur authentifier  <br>
**je souhaite** valider ma commande <br>
**afin** de la transmettre au boulanger.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : Mon panier n'est pas vide 
**Etant donné** que mon panier n'est pas vide,   <br>
**Etant donné** que j'ai définit une date de réception,   <br>
**Quand** je clique sur le bouton valider commande <br>
**Alors** ma commande est envoyée,<br>
**et** je suis redirigé vers une page me confirmant l'envoie de ma commande. <br>

#### Scénario 2 : Ma commande n'est pas valide
**Etant donné** ma commande n'est pas valide,   <br>
**Quand** je clique sur le bouton valider commande <br>
**Alors** ma commande n'est pas enregistrée envoyée,<br>
**et** je reçoit un message d'erreur <br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points

### Découpe en tâches
* Mettre en place la page de `checkout` 
* Mettre en place l'api de mise en db de la commande
* Mettre en place l'api d'envoie de message de confirmation
* Mettre en place le page de confirmation de commande
* Mettre en place le message d'erreur

***

## Mail de confirmation
### Numéro de l'US
US-16

### Description
**En tant que** utilisateur authentifier  <br>
**je souhaite** recevoir un mail de confirmation <br>
**afin** d'avoir une trace pour moi de ma commande.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : ma commande est enregistrée
**Etant donné** ma commande est enregistrée,   <br>
**Quand** je regarde mes mails <br>
**Alors** j'ai reçu un mail contenant ma commande et toutes ces informations,<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place l'envoie de mail



***
## Mail de notification
### Numéro de l'US
US-17

### Description
**En tant que** administrateur  <br>
**je souhaite** recevoir un mail <br>
**afin** d'être au courant des commandes reçues.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : Une commande est passée
**Etant donné** une commande est passée,   <br>
**Quand** je regarde mes mails <br>
**Alors** j'ai reçu un mail contenant une commande et toutes ces informations.<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
15 points

### Découpe en tâches
* Mettre en place l'envoie de mail



***

## Création d'un compte utilisateur
### Numéro de l'US
US-18

### Description
**En tant que** utilisateur non identifié  <br>
**je souhaite** créer un compte <br>
**afin** de pouvoir commander.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/register%20page.PNG)
### Critère d'acceptation : 

#### Scénario 1 adresse mail déjà existante
**Etant donné** mon adresse mail est déjà existante,   <br>
**Quand** je clique sur le bouton valider <br>
**Alors** Je reçois un message d'erreur.<br>

#### Scénario 2 adresse mail libre
**Etant donné** mon adresse mail est libre,   <br>
**Quand** je clique sur le bouton valider <br>
**Alors** Je suis rediriger vers la page de connexion.<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
20 points

### Découpe en tâches
* Mettre en place la page d'inscription.
* Mettre en place la page de connexion.

***

## Envoi d'un message au boulanger
### Numéro de l'US
US-19

### Description
**En tant que** utilisateur identifié  <br>
**je souhaite** envoyé un message à l'administrateur <br>
**afin** de communiquer avec l'administrateur.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/message%20boulanger.PNG)
### Critère d'acceptation : 

#### Scénario 1 le message contient un sujet et un message
**Etant donné** le message contient un sujet et un message,   <br>
**Quand** je clique sur le bouton envoyé <br>
**Alors** Je reçois un message de succès.<br>

#### Scénario 2 le message ne contient pas tout ce qu'il faut ( sujet et message)
**Etant donné** le message ne contient pas tout ce qu'il faut,   <br>
**Quand** je clique sur le bouton envoyé<br>
**Alors** Je reçois un message d'erreur.<br>

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place la section de message



***

## Supprimer une commande passée
### Numéro de l'US
US-20

### Description
**En tant que** utilisateur identifié  <br>
**je souhaite** supprimer une commande déjà passée <br>
**afin** qu'elle ne soit plus prise en compte.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/mon%20compte.PNG)
### Critère d'acceptation : 

#### Scénario 1 : la commande existe
**Etant donné** la commande existe,   <br>
**Quand** je clique sur le bouton supprimer<br>
**Alors** la page des commandes est mis à jour .<br>
**et** je ne vois plus cette commande.


### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place la section de message



***

## Conditions Générales de ventes
### Numéro de l'US
US-21

### Description
**En tant que** administrateur  <br>
**je souhaite** avoir une page de conditions générale de vente <br>
**afin** d'être en ordre avec la loi.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/cdv.PNG)
### Critère d'acceptation : 

#### Scénario 1 : le site fonctionne
**Etant donné** le site fonctionne,   <br>
**Quand** je clique sur le CDV <br>
**Alors** Je suis redirigé vers la page de conditions générales de vente .<br>



### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
5 points

### Découpe en tâches
* Mettre en place la page de conditions générale de vente


***

## Date de réception commande
### Numéro de l'US
US-22

### Description
**En tant que** utilisateur authentifié  <br>
**je souhaite** pouvoir choisir la date de réception de ma commande dans les date proposée par la boulangerie <br>
**afin** de la prévoir à un moment qui m'arrange.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/dateorder.PNG)
### Critère d'acceptation : 

#### Scénario 1 : Je choisi une date valide
**Etant donné** que j'ai choisi une date valide,   <br>
**Quand** je clique sur suivant <br>
**Alors** Je suis redirigé vers la page de vérifications de ma commande .<br>

#### Scénario 2 : Je choisi une date non valide
**Etant donné** que j'ai choisi une date non valide,   <br>
**Quand** je clique sur suivant <br>
**Alors** Je vois apparaitre une alerte me demandant de choisir une date valide .<br>


### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place la page de choix de date

***

## Informations générales boulangerie
### Numéro de l'US
US-23

### Description
**En tant que** utilisateur non authentifié  <br>
**je souhaite** avoir les informations générales de la boulangerie ( horaire, adresse,...) <br>
**afin** d'être le plus renseigné sur la boulangerie.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : je suis sur la page d'acceuil
**Etant donné** que je suis sur la page d'acceuil,   <br>
**Quand** je navigue sur cette page<br>
**Alors** je vois les informations générales de la boulangerie.<br>




### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place la section d'informations générales.


## Meilleurs ventes
### Numéro de l'US
US-23

### Description
**En tant que** utilisateur authentifié  <br>
**je souhaite** être informé des meilleurs ventes. <br>
**afin** d'être aidé dans mon choix.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/meilleur%20vente%20connect%C3%A9.PNG)
### Critère d'acceptation : 

#### Scénario 1 : je vois un produit qui m'intéresse
**Etant donné** je vois un produit qui m'intéresse,   <br>
**Quand** je clique sur ajouter au panier <br>
**Alors** je vois que mon panier contient un produit en plus.<br>




### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre en place la section des meilleurs ventes


## Meilleurs ventes
### Numéro de l'US
US-24

### Description
**En tant que** utilisateur non authentifié  <br>
**je souhaite** être informé des meilleurs ventes. <br>
**afin** d'être aidé dans mon choix.

#### Maquettes
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/meilleurs%20ventes.PNG)
### Critère d'acceptation : 

#### Scénario 1 : Affichage des meilleures ventes
**Etant donné** que le site web garde l'historique des ventes,   <br>
**Quand** je vois la section des meilleurs ventes<br>
**Alors** je vois les produits les plus vendus. <br>




### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 points

### Découpe en tâches
* Mettre la section des meilleures ventes