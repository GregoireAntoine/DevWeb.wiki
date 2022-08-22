# Choix du serveur d'hébergement
Nous avons opté pour un vps et non un serveur entier au vu du peu de trafic et de données que générera le site web. 

Configuration matériel :  
- 1vCore
 - Ram 2GO
- Espace disque 40 GO SSD NVME
- connexion 250mbit/s

Services inclus : 
- Anti-DDos
- KVM
- Root access
- API
- adress ipv4 : 1
- Monitoring et Interventions 24/7
Prix : 
5.52€ TTC/mois

Nous avons choisi d'utiliser un vps chez ovh car c'est une compagnie bien connue et réputée pour ses vps à un prix très abordable. Les vps présentent toutes les caractéristiques minimums nécessaires à la réalisation de ce projet que ce soit en terme de puissance ou d'espace de stockage.

De plus si l'espace de stockage venait à manquer, il est possible dans acheter du supplémentaire.


# Technique de déploiement
Pour le déploiement, nous avons suivi une approche Big Bang.

Dans une approche Big Bang, le service est déployé pour l’ensemble des utilisateurs en une seule fois. Cette option est utilisée pour les changements sur les applications et lorsque la cohérence du service sur l’ensemble des utilisateurs est primordiale.

Le code est déployé / mis à jour quand une nouvelle fonctionnalité du site web a été programmée et testée.

### Etapes du déploiement d'une nouvelle fonctionnalité. : 
![](https://github.com/GregoireAntoine/DevWeb/blob/main/image%20wiki/sch%C3%A9ma%20deploiement.PNG)
1. Développement
2. Test
3. Mise en commun du code sur git
4. Déploiement
5. Vérification