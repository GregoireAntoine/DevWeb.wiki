# Choix du serveur d'hébergement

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

Nous avons choisis d'utiliser un vps chez ovh car c'est une compagnie bien connue et réputée pour ses vps à un prix très abordable. Les vps présente toute les caractéristiques minimums nécessaires à la réalisation de ce projet. 


# Technique de déploiement
Pour le déploiement nous avons suivi une approche Big Bang.

Dans une approche Big Bang, le service est déployé pour l’ensemble des utilisateurs en une seule fois. Cette option est utilisée pour les changements sur les applications, et lorsque la cohérence du service sur l’ensemble des utilisateurs est primordiale.

Le code est déployé / mis à jour quand une nouvelle fonctionnalité du site web à été programmé et testée.

### Etapes du déploiement d'une nouvelle fonctionnalité. : 
1. Développement
2. Teste
3. Déploiement
4. Vérification