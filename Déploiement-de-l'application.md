# Choix du serveur d'hébergement

Nous avons choisis d'utiliser le vps dédier au projet Admin 2. Le prix de ce vps est de 5 euros par mois. Le nom de domaine est d'une valeur de 5€/an. Sur ce vps nous avons installer un serveur nginx. Nous avons installer Django sur ce serveur. Nous avons choisi celui-ci étant donné que pour utiliser les fonctionnalité de bases il est gratuit. 
[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

# Technique de déploiement
Lors de la récéption du vps il fau d'abord installer nginx et postegrsql. 
Pour installer nginx : 
`* sudo apt update`
`* sudo apt install nginx`

pour installer postegrsql : 

`* sudo apt-get install wget ca-certificates`
`* wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`
`* sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'`
`* sudo apt-get update`
`* sudo apt-get update`
`* sudo apt-get install postgresql postgresql-contrib`


[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]