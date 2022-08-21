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

Afin de créer une expérience utilisateur qui répond aux besoins des utilisateurs, nous avons créer le site web en vérifiant/validant 6 étapes clés. Le but étant d'avoir une conception orienté utilisateur.

* Facilité d'accès
> * Appellation : Chaque bouton et chaque page ont étés appelés de façon claire et précise par rapport à ce qu'ils font ou traitent
> *  
> * 
* Accessibilité
> * Compatibilité avec tous les navigateurs : nous sommes assuré d'utiliser des technologies qui supporter par les navigateurs principaux tels que ( Google chrome, Safari, Mozilla Firefox, Opéra, Microsoft Edge )
> * Temps de réponse :  nous avons fait en sorte que le temps de réponse des différents éléments du site web soit le plus petit possible.
> * Facilité à comprendre le contenu et à se l’approprier : cela permet aux utilisateurs de ne pas être perdu sur le site et de toujours savoir où trouver l'information recherchée. 

* Attractivité
> * Palette de couleur et contraste : Nous avons utilisé la couleur de la boulangerie ( bleu clair ) en contraste avec beaucoup de blanc. Afin de faire ressortir les éléments importants de chaque pages du reste des éléments moins importants.
> * Elements graphiques : nous avons utilisez des éléments comme fontawesome ce qui nous permet d'intégrer des icônes qui sont très répendue et connue de beaucoup de gens. Cela nous permet d'être sur que les gens comprennent l'utilité des éléments présentant ces icônes au premier coup d'oeil.
> * Typographie :  Nous avons utiliser une typographie simple et que tout les navigateurs savent affiché.

* Ergonomie
> * Navigation : La navigation se fait via la barre de navigation qui est présente sur chaque page du site web. 
> * Structure : La structure à été pensé comme les grand sites de vente en ligne tels que amazon, rakuten,etc. Repsecter la structure identique à chacun d'eux permet de ne pas perdre l'utilisateur dans l'utilisation du site web.
> * Cohérence : je me suis basé sur un framework bootstrap et donc ce framework apporte de l'homogényté et de la cohérence de part le faite qu'il nous permet d'utiliser les mêmes composants à différents endroits du site.

* Crédibilité
> * Conformité : Le site présente une page de condition de vente obligatoire pour cette catégorie de site.
> * Contenu vérifiable : Les différentes informations sur la boulangerie que contient la page home sont vérifiable sur internet que ce soit l'horaire ou l'adresse.
> * Choix approprier pour atteindre les objectifs : Chaque éléments dont l'utilisateur aura besoin pour réaliser une action sera au format le plus adapté afin que celui-ci sache tout de suite comment s'y prendre.

* Pertinence
> * 
> *
> *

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

