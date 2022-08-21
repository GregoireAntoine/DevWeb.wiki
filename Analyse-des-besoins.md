# Description générale du projet

1. Contexte

Le boulanger commence à perdre trop de temps à prendre les nombreuses commandes passées par téléphone et souhaite se décharger de cette masse de travail grâce à un site web sur lequel les clients pourraient commander.

2. Présentation du client et de son domaine d'activité

Le client est un boulanger dans la région de Mazy. Cette boulangerie propose à la vente du pain blanc, pain gris, baguette blanche, baguette grise, et quelques viennoiseries. Les clients peuvent soit se rendre dans la boulangerie et y acheter directement les produits qu'ils veulent, soit passer leur commande par téléphone pour ensuite se rendre en boutique, payer et récupérer leur commande. 

3. Description du besoin

Le client souhaite réduire la perte de temps générée par la réception des commandes par téléphone. Il souhaite donc avoir un site web sur lequel sera repris la totalité des articles proposés à la vente dans sa boulangerie. Il souhaite que les clients puissent sélectionner les articles qu'ils veulent commander et spécifier la date à laquelle ils désirent réceptionner leur commande. Cette date sera contrainte au jours d'ouverture de la boulangerie ainsi qu'à un délai de réception de commande de 1j. Ce qui donne réception minimum 1j après le jour de commande et pas de réception le mardi. 

Le boulanger souhaite avoir accès à un tableau reprenant les commandes avec les produits et dates de chacune d'elles

4. Objectif / valeur ajoutée du projet pour le client

L'objectif de ce projet est de permettre au boulanger de se consacrer pleinement au métier d'artisan boulanger et de ne plus passer son temps au téléphone à répondre aux clients qui veulent passer commande.

5. Contraintes

Le client désir avoir ce système en place dès la rentrée scolaire 2022-2023

# Contacts avec le client
1.Organisation des interactions
 Un seul élève est dans charge des interactions avec le client celle-ci s'effectue chaque dimanche des mois de juillet et août. Lors de ces rencontres, l'étudiant en charge se présente chez le boulanger et passe 1h avec lui afin de faire le point sur : 

- ce qui a été réalisé
- ce qu'il faut modifier dans ce qui a été réalisé
- ce qui va être fait 
- ce qu'il faut modifié sur ce qu'il va être fait

2.Compte-rendu des contacts avec le client

| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|01/07/2022|Fonctionnalité du site |Décision des tâches que le site devra pouvoir effectuer|
| 03/07/2022 | Réflexion sur le design| Choix des couleurs et des templates|
|10/07/2022|Discussion ajout d'autres fonctionnalités et Récupération de tout les produits que le boulanger veut mettre sur le site | Validation du client pour autres fonctionnalités|
|17/07/2022|Démo de la page qui affiche les produits | Client demande page plus aéré|
| 24/07/2022   |Démo de la page qui affiche les produits, le tri des produits par catégorie       | Validation de la satisfaction des attentes du client|
|07/08/2022|Démo du panier et page d'acceuil |Validation de la satisfaction des attentes du client|
|14/08/2022|Démo de l'envoie de la commande et de django admin lui permettant de voir toutes ces commandes|Validation de la satisfaction des attentes du client|
|21/08/2022|Présentation du site en ligne et explication de son utilisation | Client satisfait |


# [Backlog](https://github.com/GregoireAntoine/DevWeb/wiki/Backlog)

# Conception de l'UI

1. Présentation des principes de conception UI/UX 

Pour la partie UI, premièrement, pour éviter à l'utilisateur de rentrer des informations incorrectes ( pas au bon format pour les dates, inexistantes dans la base de données,...), nous avons décidé d'utiliser un maximum de bouton qui doivent être clair quant à leur utilité. Mais aussi d'utiliser des outils fournit par le cadre de travail Angular pour la récupération de certaines données tel que les dates par exemple. 

Le site sera d'abord constitué d'une page d'acceuil reprenant les informations globales de la boulangerie, les horaires, l'adresse, des textes accrocheurs et quelques images. 

Nous avons essayé de penser le site de la façon la plus intuitive possible. Le site est structuré en page ne contenant que peu d'informations. Les entrées que l'utilisateur peut faire sur chacune de ces pages sont réduites au strict minimum. Nous avons aussi penser le site de façon à ce qu'il respecte la procédure de commande par téléphone de la boulangerie : 

1. Il réfléchit à l'ensemble des articles que la boulangerie propose.
2. Il choisit et garde en mémoire (ici dans un panier) les articles qu'il souhaite.
3. Il choisit la date à laquelle la commande doit être prête.
4. Il vérifie que ça commande est correct et complète.
5. Il la valide et reçoit confirmation que ça commande a bien été prise en compte.

Toutes ces étapes mis à part la 1 et 2 sont à chaque fois des pages distinctes. Ce qui permet à l'utilisateur de ne devoir faire qu'une chose à la fois. Aussi le site est construit de façon à ce que le client ne puisse pas passer à l'étape 3 si l'étape 2 n'est pas effectué ( panier vide ). De même pour toute les autres étapes. Pour pouvoir avoir accès à une page d'une étape de commande toute les autres étapes doivent avoir été effectuées.

Nous avons choisi de mettre en place un système de fil d'Ariane afin que l'utilisateur sache à qu'elle étape de la commande il se trouve. 

Evidemment notre site reprends les standards des sites de e-commerces comparable d'un point de vue visuel. Ces standard sont surtout dans le placement des boutons présent sur chacun de ces sites, le tableau correspondant au panier, la barre de navigation. les boutons de validations seront toujours à droite et ceux de non validation à gauche. Les boutons de suppression seront de couleur rouge. Les totaux seront en gras. le bouton d'accès à la page de connection sera à droite sur la barre de navigation. Les bouton de navigation vers autres page seront sur la gauche de la barre de navigation. Le nom de la boulangerie sera le premier bouton à gauche de la barre de navigation et dirigera l'utilisateur vers la page d'acceuil. Le panier sera sur la droite des boutons de navigations de la barre de navigation 

Avec notre client nous avons décider d'opté pour un design simple, clair et sobre. que nous expliquons dans la partie design située ci-dessous. 

2. Design 

Simple de par ça présentation qui ne présente pas de pages contenant des dizaines voir centaines d'éléments distincts. Clair de par sa mise page. Les informations importe se trouvent au début de la page directement sous les yeux du client. Ainsi il ne doit pas chercher après diverses informations qu'il souhaiterait. Un design sobre sans l'utilisation de couleurs flashy et de forme extravagante permet à un site de ne pas vieillir trop vite du point de vue du design.

Page de connexion 

![page de connexion](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/298965872_433035848789762_4963138027736890583_n.png)

Page d'enregistrement

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/register%20page.PNG)

Page de vérification de commande

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/Checkout.PNG)

Page d'entré de la date de récupération

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/dateorder.PNG)

Page affichant les produits à l'utilisateur

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/ecran%20de%20produit.PNG)

Page permettant l'envoie d'un message au boulanger

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/message%20boulanger.PNG)

Page affichant le panier 

![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/panier.PNG)

