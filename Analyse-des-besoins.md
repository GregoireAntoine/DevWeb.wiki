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

Le client désir avoir ce système en place dès la rentrée scolaire 2022

# Contacts avec le client

1. Organisation des interactions

2. Compte-rendu des contacts avec le client

3. Compte-rendu des contacts avec le client


| Date         | Eléments discutés     | Feedback du client |
|--------------|-----------------------|--------------------|
|01/07/2022|Fonctionnalité du site |Décision des tâches que le site devra pouvoir effectuer|
| 03/07/2022 | Réfléxion sur le design| Choix des couleurs et des templates|
|10/07/2022|Discussion ajout d'autres fonctionnalités et Récupération de tout les produits que le boulanger veut mettre sur le site | Validation du client pour autres fonctionnalités|
|17/07/2022|Démo de la page qui affiche les produits | Client demande page plus aéré|
| 24/07/2022   |Démo de la page qui affiche les produits, le tri des produits par catégorie       | Validation de la satisfaction des attentes du client|
|07/08/2022|Démo du panier et page d'acceuil |Validation de la satisfaction des attentes du client|
|14/08/2022|Démo de l'envoie de la commande et de django admin lui permettant de voir toutes ces commandes|Validation de la satisfaction des attentes du client|
|21/08/2022|Présentation du site en ligne et explication de son utilisation | Client satisfait |


# [Backlog](https://github.com/GregoireAntoine/DevWeb/wiki/Backlog)

# Conception de l'UI

1. Présentation des principes de conception UI/UX 

Pour la partie UI, premièrement, pour éviter à l'utilisateur de rentrer des informations incorrectes ( pas au bon format pour les dates, inexistantes dans la base de données,...), nous avons décidé d'utiliser un maximum de bouton qui doivent être clair quant à leur utilité. Mais aussi d'utiliser des outils fournit par le framework pour la récupération de certaines données tel que les dates par exemple. 

Le site sera d'abord constitué d'une page home reprenant les informations globales de la boulangerie, les horaires, l'adresse, des textes accrocheurs et quelques images.
Nous avons aussi réfléchis le site comme le chemin exact que fait le cerveau de l'utilisateur lorsque il passe sa commande part téléphone : 

1. Il réfléchit à l'ensemble des articles que la boulangerie propose.
2. Il choisit et garde en mémoire (ici dans un panier) les articles qu'il souhaite.
3. Il choisit la date à laquelle la commande doit être prête.
4. Il vérifie que ça commande est correct et complète.
5. Il la valide et reçoit confirmation que ça commande a bien été prise en compte.

Toutes ces étapes mis à part la 1 et 2 sont à chaque fois des pages distinctes. Ce qui permet à l'utilisateur de ne devoir faire que une chose à la fois et donc être sûr de ce qu'il fait. Aussi le site est construit de façon à ce que le client ne puisse pas passer à l'étape 3 si l'étape 2 n'est pas effectué ( panier vide ). De même pour toute les autres étapes. Pour pouvoir avoir accès à une page d'une étape de commande toute les autres étapes doivent avoir été effectuées.

Nous avons choisi de mettre en place un système de timeline afin que l'utilisateur sache à tout moment lors du processus de commande où il en est. 

Evidemment notre site reprends les standards des sites de e-commerces comparable d'un point de vue visuel. Ces standard sont surtout dans le placement des boutons présent sur chacun de ces sites, le tableau correspondant au panier, la navbar. 

Avec notre client nous avons décider d'opté pour un design simple et clair pour diverse raison. Premièrement Au moins le design est extravagant et sort de l'ordinaire au moins le site vieillira mal avec le temps. Ensuite Au plus un site est clair, au plus l'utilisateur aura facile à l'utiliser. Tout les choix fait par rapport au design du site sont beaucoup plus détaillé dans le chapitre suivant.

2. Design 

Le client n'avait pas énormément d'attente quant au design du site web. Nous en avons discuter avec lui et lui avons donc proposé une structure simple, clair et concise afin d'être sur de ne pas perdre les gens avec trop d'informations en même temps a même endroit. Dans ce design nous avons choisit la police par défaut des navigateurs afin de s'assurer premièrement qu'il n'y ai pas de bugs d'affichage si l'on utilisait une police trop lourde mais aussi comme dit précédement, au moins un site est extraordinaire dans son design au moins il vieillit vite. Voici les exemples choisit.

1. page reprenant les produits

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image1wiki.PNG)

2. la page pour modifier la composition de son panier 

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image2wiki.PNG)

3. la page de reprise de la date

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image3wiki.PNG)

4. récapitulatif des informations de la commande

![](https://github.com/GregoireAntoine/Dev-Web-2022/blob/main/image%20wiki/image4wiki.PNG)


