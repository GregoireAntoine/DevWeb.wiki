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

## API order
En commençant par un résumé des ressources, avec un lien vers la section correspondante
* la ressource envoyé est un tableaux avec les informations principales d'une order.
* POST api/order : envoye un tableau avec : date_order, date_takeaway,total_quantity et total_price
* Aucuns paramètres disponibles pour préciser la requête.
* cURL : `curl --location --request POST 'http://127.0.0.1:8000/api/order?date_order=12/10/2022&date_takeaway=12/10/2022&total_quantity=12&total_price=12' \
--header 'Content-Type: application/json' \
--header 'Authorization: Basic Z3JlZ29pcmU6YW50b2luZTIx' \
--data-raw '{"date_order":"2022-08-29", "date_takeaway":"2022-10-25","total_quantity":10,"total_price":12}'`
* Requête : [Requête API order 3](https://github.com/GregoireAntoine/DevWeb/wiki/Reponse-API)

## API orderline
En commençant par un résumé des ressources, avec un lien vers la section correspondante
* la ressource envoyé est un tableaux avec les informations principales d'une orderline.
* POST api/orderline : envoye un tableau avec : product_id, price et quantity.
* Aucuns paramètres disponibles pour préciser la requête.
* cURL :`curl --location --request POST 'http://127.0.0.1:8000/api/orderline' \
--header 'Authorization: Basic Z3JlZ29pcmU6YW50b2luZTIx' \
--header 'Content-Type: application/json' \
--data-raw '{"product_id": 2,"price": 20.0,"quantity": 2.0}
'`
* Requête : [Requête API orderline 4](https://github.com/GregoireAntoine/DevWeb/wiki/Reponse-API)

## API delete
En commençant par un résumé des ressources, avec un lien vers la section correspondante
* la ressource envoyé est un string qui a la valeur de la référence d'une commande.
* POST api/delete: envoye un number : ref.
* Aucuns paramètres disponibles pour préciser la requête.
* cURL :`curl --location --request GET 'http://127.0.0.1:8000/api/delete?=' \
--header 'Authorization: Basic Z3JlZ29pcmU6YW50b2luZTIx'`

## API message

En commençant par un résumé des ressources, avec un lien vers la section correspondante
* la ressource envoyé est un string qui a la valeur de la référence d'une commande.
* POST api/message: envoye un JSON avec comme clés message et subject.
* Aucuns paramètres disponibles pour préciser la requête.
* cURL : `curl --location --request POST 'http://127.0.0.1:8000/api/message?subject=oui&message=baguette' \
--header 'Authorization: Basic Z3JlZ29pcmU6YW50b2luZTIx' \
--header 'Content-Type: text/plain' \
--data-raw '{"subject": "test","message": "zebi"}'`

## API Bestsellers

En commençant par un résumé des ressources, avec un lien vers la section correspondante
* la ressource est les 3 produits les plus commandé.
* GET api/product : Fournit toutes les informations de tous les produits avec un available_on_website = True présent dans la table product et ayant un des 3 plus gros count_sold.
* Aucuns paramètres disponibles pour préciser la requête.
* cURL : `curl --location --request GET 'http://127.0.0.1:8000/api/bestsellers' \
--header 'Authorization: Basic Z3JlZ29pcmU6YW50b2luZTIx' \
--data-raw ''`
* Réponse : [Réponse API Bestsellers 5 ](https://github.com/GregoireAntoine/DevWeb/wiki/Reponse-API)