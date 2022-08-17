# Choix du serveur d'hébergement

Nous avons choisis d'utiliser le vps dédier au projet Admin 2. Le prix de ce vps est de 5 euros par mois. Le nom de domaine est d'une valeur de 5€/an. Sur ce vps nous avons installer un serveur nginx. Nous avons installer Django sur ce serveur. Nous avons choisi celui-ci étant donné que pour utiliser les fonctionnalité de bases il est gratuit. 
[Présentation et justification du serveur choisi : configuration matérielle, prix, garanties fournies par le fournisseur, ...]

# Technique de déploiement
Lors de la récéption du vps il fau d'abord installer nginx et postegrsql. 
Pour installer nginx : 
* `sudo apt update`
* `sudo apt install nginx`

pour installer postegrsql : 

* `sudo apt-get install wget ca-certificates`
* `wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -`
* `sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'`
* `sudo apt-get update`
* `sudo apt-get update`
* `sudo apt-get install postgresql postgresql-contrib`

Créer un dossier pour votre projet : 
* `mkdir nom du projet`

Vous devez ensuite créer une base de donnée : 
* `sudo -u postgres psql`
* `CREATE DATABASE boulangerie;`
* `CREATE USER django WITH PASSWORD 'motdepassefort';`
* `GRANT ALL PRIVILEGES ON DATABASE boulangerie TO django;`

Ensuite vous devez installer un environnement virtuel et l'activer : 

* `apt-get install python3-pip -y`
* `pip3 install virtualenv`
* `source .venv/Scripts/activate`

aller dans le dossier du projet et récupérer les fichier de git avec une connexion ssh : 
* Etablir la connexion ssh
* git pull

Récupérer les données de django  : 

* python manage.py commitstatic

Modifier le fichier /etc/nginx/sites-enabled/default avec : 

`server {
  server_name 127.0.0.1 yourhost@example.com;
  access_log /var/log/nginx/domain-access.log;
  location / {
    proxy_pass_header Server;
    proxy_set_header Host $http_host;
    proxy_redirect off;
    proxy_set_header X-Forwarded-For  $remote_addr;
    proxy_set_header X-Scheme $scheme;
    proxy_connect_timeout 10;
    proxy_read_timeout 10;
    This line is important as it tells nginx to channel all requests to port 8000.
    We will later run our wsgi application on this port using gunicorn.
    proxy_pass http://127.0.0.1:8000/;
  }
}`

installer gunicorn : `pip install gunicorn`

lancer gunicorn  : `gunicorn wsgi -b 127.0.0.1:8000 --pid /tmp/gunicorn.pid --daemon`

rendez vous à l'adresse : `votreip:8000/admin`

[Schéma + explication de la méthodologie de déploiement du code sur le serveur.  Quand le code est-il déployé/mis à jour?  Quelles sont les étapes?  Les outils utilisés?  Avez-vous mis de l'automatisation en place? ]