## API Product

En commençant par un résumé des ressources, avec un lien vers la section correspondante
* la ressource est l'ensemble des produits proposés par le boulanger.
* GET api/product : Fournit toutes les informations de tous les produits avec un available_on_website = True présent dans la table product
* Aucuns paramètres disponibles pour préciser la requête.
* cURL : `curl --location --request GET 'http://127.0.0.1:8000/api/product' \
--header 'Authorization: Basic Z3JlZ29pcmU6YW50b2luZTIx'`
* Réponse : [Réponse API product 1](https://github.com/GregoireAntoine/DevWeb/wiki/Reponse-API)

## API productcategory

En commençant par un résumé des ressources, avec un lien vers la section correspondante
* la ressource est l'ensemble des categorys de produits proposés par le boulanger.
* GET api/productcategory : Fournit toutes les categorys de produits avec un available_on_website = True présent dans la table productcategory.
* Aucuns paramètres disponibles pour préciser la requête.
* cURL : `curl --location --request GET 'http://127.0.0.1:8000/api/productcategory' \
--header 'Authorization: Basic Z3JlZ29pcmU6YW50b2luZTIx'`
* Réponse : [Réponse API productcategory 2](https://github.com/GregoireAntoine/DevWeb/wiki/Reponse-API)
