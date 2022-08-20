|Titre|Product Backlog Item|Utilisateur|
|-----|-----|-----|
|Authentification du client|En tant que utilisateur, je souhaite me connecter à mon compte afin de pouvoir commander des produits et consulter les informations de mon compte.|Utilisateur|
|Consultation du compte|En tant que utilisateur enregistré, je souhaite consulter mon compte afin de pouvoir consulter son compte et ses commandes passées.|Utilisateur enregistré|
|||

# Liste des utilisateurs

* Administrateur : Il s'agit du boulanger. Il aura un accès à l'administrateur, à son site internet.

* Utilisateur enregistré : Il s'agit d'un client qui désire passer une commande. 

* Utilisateur : Il s'agit du visiteur ou futur client qui désire voir les produits qui sont disponible dans sa boulangerie.

# User Stories


## Authentification de l'utilisateur 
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

## Consultation du compte

### Numéro de l'US
 US-02

### Description
**En tant que** client, <br>
**je souhaite** consulter mon comtpe <br>
**afin de** pouvoir consulter son compte et ses commandes passées.

#### Maquettes


### Critère d'acceptation : 
#### Scénario 1 : Authentifié
**Etant donné** que je suis authentifié<br>
**Quand** je clique sur le bouton "Mon Compte"<br>
**Alors** je suis redirigé vers la page avec mon compte <br>
**et** je peux consulter les détails de mon compte et mes commandes.<br>

#### Scénario 2 : Non Authentifié 
**Etant donné** que je ne suis pas authentifié<br>
**Quand** je clique sur le bouton Login<br>
**Alors** je suis redirigé sur la page Login <br>
**et** je peux m'authentifier.

### Definition of done
* Product owner accepte l'US.
* Les critères d'acceptances sont respectés.
* Test unitaire réussi.
* Test fonctionnel réussi
* Revue de code

### Estimation du temps 
10 Points

### Découpe en tâches
* Création d'une page de connexion.




***

## Ajout d'un produit
### Numéro de l'US
US-03

### Description
** En tant qu'** administrateur<br>
**je souhaite** ajouter un produit <br>
**afin** qu'il soit disponible à la vente en ligne.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : Le produit n'existe pas dans le système
**Etant donné** que le produit n'existe pas dans le système<br>
**Quand** je clique sur ajouter<br>
**Alors** je vois apparaitre un message de succès <br>

#### Scénario 2 : Le produit existe dans le système
**Etant donné** que le produit existe dans le système<br>
**Quand** je clique sur ajouter<br>
**Alors** je vois apparaitre un message d'erreur <br>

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

## Voir l'ensemble des produits
### Numéro de l'US
US-04

### Description
** En tant qu'**administrateur  <br>
**je souhaite** voir l'ensemble de mes produits <br>
**afin** de coir ce qui est disponible dans mon catalogue.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : J'ai des produits dans mon catalogue
**Etant donné** qu'il existe des produits<br>
**Quand** j'accède à la page listant les produits<br>
**Alors** je vois apparaitre la liste des produits présent dans mon catalogue en ligne <br>
#### Scénario 2 : Je n'ai aucuns produits dans mon catalogue
**Etant donné** qu'il n'existe aucun produit<br>
**Quand** j'accède à la page listant les produits<br>
**Alors** je vois apparaitre un chiffre 0 m'indiquant qu'il n'y a aucuns produits. <br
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

## Mettre à jour un produit
### Numéro de l'US
US-05

### Description
** En tant qu'**administrateur, <br>
**je souhaite** mettre à jour un produit  <br>
**afin** de maintenir mon catalogue à jour (modification de prix, modification d'images, accessibilité sur le site)

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : Mise à jour du produit
**Etant donné** que le produit contient certaines données caractéristiques<br>
**Quand** je modifie ces données et clique sur le bouton valider <br>
**Alors** je vois apparaitre la liste des produits présent dans mon catalogue en ligne <br>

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


## Rechercher un produit avec son nom

### Numéro de l'US
US -06

### Description
** En tant qu'**administrateur, <br>
**je souhaite** rechercher un produit dans l'administration grâce à son nom, <br>
**afin**  de gagner du temps dans mes recherches.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : Le produit existe 
**Etant donné** que le produit existe<br>
**Quand** je le cherche avec son nom <br>
**Alors** je vois apparaitre la liste des produits présent dans mon catalogue en ligne <br>

#### Scénario 2 : Le produit n'existe pas 
**Etant donné** que le produit n'existe<br>
**Quand** je le cherche avec son nom <br>
**Alors** je vois apparaitre la liste avec écrit "0 products" <br>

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

## Création utilisateur droit administrateur
### Numéro de l'US
US-07

### Description
** En tant qu'**administrateur <br>
**je souhaite** créer des utilisateurs avec des profils administrateurs <br>
**afin** de m'aider dans la gestion du site.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur existe déjà 
**Etant donné** que l'utilisateur existe déjà <br>
**Quand** je modifie son profil pour lui donner les droits d'administration <br>
**Alors** je vois apparaitre un message de succès <br>

#### Scénario 2 : L'utilisateur n'existe pas
**Etant donné** que l'utilisateur n'existe pas<br>
**Quand** je créer son compte <br>
**Alors** je vois apparaitre un message de succès <br>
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

***

## Suppression utilisateur 
### Numéro de l'US
US-08

### Description
** En tant qu'**administrateur <br>
**je souhaite** supprimer un compte utilisateur <br>
**afin** de respecter la lois européenne RGPD.

#### Maquettes

### Critère d'acceptation : 

#### Scénario 1 : L'utilisateur existe  
**Etant donné** que l'utilisateur existe  <br>
**Quand** je sélectionne un utilisateur,<br>
**et** que je clique sur supprimer, <br>
**Alors** je vois apparaitre un message de succès,<br>
**et** je ne vois plus le compte ni ses informations. <br>

#### Scénario 1 : L'utilisateur n'existe pas
**Etant donné** que l'utilisateur n'existe pas<br>
**Quand** je créer son compte <br>
**Alors** je vois apparaitre un message de succès <br>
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
US-08

### Description
** En tant qu'**administrateur <br>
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




### US 1 page produits

En tant que utilisateur du site de la boulangerie je souhaite avoir accès à l'ensemble des produits que me propose la boulangerie sous forme de tableau avec leurs noms, prix, photos afin de pouvoir voir les produits et me faire une idée de ce que je désire et pouvoir les ajouter à mon panier. 

Critère d'acceptation : 
* aucuns

(Grégoire Antoine)
### US 2 page produits tri des produits

En tant que client de la boulangerie je souhaite avoir accès à un type spécifique de produits afin d'accélérer ma commande et de ne pas passer mon temps à chercher le produit que je désire parmi les dizaines de produits proposés. 
Critère d'acceptation : 
* être sur la page des produits ou être sur la page d'une catégorie de produit

(Grégoire Antoine)

### US 3 Mise en place du panier

En tant que client de la boulangerie je souhaite avoir un endroit où stocker tout les produits que je désire afin de ne pas faire plusieurs commande mais tout rassembler en une seule commande.

Critère d'acceptation : 
* aucuns

(Grégoire Antoine)
### US 4 Ajout de produit au panier
En tant que client, je souhaite pouvoir ajouter une quantités des produits que je veux dans mon panier  afin de pouvoir avoir une commande complète.

Critère d'acceptation : 
* aucuns

(Grégoire Antoine)
### US 5 panier voir

En tant que client de la boulangerie je souhaite avoir la possibilité de voir mon panier afin d'être sur que j'ai pas oublié de produits ou que je n'ai pas ajouter des produits que je ne désire pas.

Critère d'acceptation : 
* Avoir ajouter des produits dans son panier

(Grégoire Antoine)



### US 6 date de commande

En tant que client de la boulangerie je souhaite pouvoir choisir la date de réception de ma commande afin de pouvoir la retirer à un moment ou je suis disponible et le jour ou j'en ai besoin.

Critère d'acceptation : 
* Avoir ajouter des produits dans son panier
* Avoir valider le contenu de son panier.

(Grégoire Antoine)

### US 7 page récapitulative

En tant que client de la boulangerie je souhaite avoir un récapitulatif de ma commande avant de la valider afin de m'assurer de la bonne teneur de mon panier et de la date que j'ai renseignée.

Critère d'acceptation : 
* Avoir ajouter des produits dans son panier
* Avoir valider le contenu de son panier.
* Avoir choisi une date valide 
* Avoir enregistré la date

(Grégoire Antoine)

### US 8 page confirmation

En tant que client de la boulangerie je souhaite avoir un message de confirmation afin de m'assurer que ma commande à bien été réceptionnée et enregistré dans la base de donnée.

Critère d'acceptation : 
* Avoir ajouter des produits dans son panier
* Avoir valider le contenu de son panier.
* Avoir choisi une date valide 
* Avoir enregistré la date
* Etre logger
* Avoir envoyé sa commande via le bouton sur la page checkout
* Il faut que la commande s'enregistre sans retour d'erreur de la base de donnée.

(Grégoire Antoine)
### US 9 Envoie d'un email avec la commande du client
En tant que client, je souhaite recevoir un mail reprenant toute ma commande afin de garder une trace de celle-ci autre part que sur internet.

Critère d'acceptation : 
* Avoir ajouter des produits dans son panier
* Avoir valider le contenu de son panier.
* Avoir choisi une date valide 
* Avoir enregistré la date
* Etre logger
* Avoir envoyé sa commande via le bouton sur la page checkout
* Il faut que la commande s'enregistre sans retour d'erreur de la base de donnée.

### US 10 Page commande voir les commandes ( clients ) 
En tant que client je souhaite voir les commandes passée précédemment afin de me rappeler mes anciennes commandes et voir celle qui sont en cours et si nécessaire pouvoir les supprimer.


Critère d'acceptation : 
* Etre logger
* Avoir déjà passé des commandes 
* Avoir des commandes en cours
* Ne pas avoir supprimé toutes ces commandes en cours et anciennes commandes.

(Grégoire Antoine)

### US 11 Forum de discussion
En tant que client je souhaite pouvoir contacter mon boulanger via un forum afin de ne pas le déranger par téléphone et recevoir plus d'informations. ou simplement lui faire passer un message.

Critère d'acceptation : 
* Etre logger

(Grégoire Antoine)



En tant que utilisateurs, utilisateurs enregistré je souhaite avoir accès au tendance de vente afin d'avoir envie d'acheter.





### 
(Grégoire Antoine)