# Présentation globale des tests

**Tests unitaires :** 

Nous utilisons le module unitest. Python unittest est un framework de test intégré pour tester le code Python. Il dispose d'un lanceur de tests, ce qui nous permet d'exécuter les tests sans trop d'effort. Ce framework présente plusieurs avantages : 
- Facile à installer et configurer
- Bien documenté et bonne communauté
- Rapide pour l’exécution des tests quelques ms.

Pour la méthodologie, nous allons utiliser des assertequal afin de tester si la valeur reçue est bien celle que nous sommes censés recevoir.

**Tests end-to-end :** 

Nous utilisons l'outil nightwatch.js de selenium qui est un framework de tests end-to-end qui permet de tester une application via des commandes exécutées dans un environnement Node.js. Celui-ci utilise l'api webdriver pour automatiser les tests d'application web. Nous avons choisi d'utiliser ce framework car il possède : 
- Selenium qui est le leader dans l’automatisation de navigateur depuis quelques années
- Selenium qui est utilisable via plusieurs langages de programmation
- une syntaxe simple mais puissante.
- un lanceur de tests en ligne de commande qui permet d'exécuter les tests au complet, par groupe ou unitairement.
- il est construit pour l'intégration continue.
- il utilise des sélecteurs CSS ou de Xpath pour trouver et vérifier la présence d'éléments dans la page.
- il est simple d'ajouter nos propres commandes spécifiques à notre application.

Ces tests vont simuler un utilisateur sur le site web et simuler ces actions que nous définissons dans un fichier js étape par étape. Ce type de test va permettre de vérifier si les boutons et champs input sont au bon endroit, vérifier que les boutons font bien l'action attendue.

Test d'intégration :

## Tests unitaires : Bilan

- nombre de tests : 7
- La méthodologie pour le choix des valeurs des inputs se base pour une partie des tests en django sur la récupération de données directement depuis la base de données. Cela permet de conserver l'intégrité des tests tout au long de l'existence du projet. Ensuite, certains tests ont des valeurs prédéfinies car nous vérifions le traitement spécifique lors d'un cas précis de données reçues.
 
|Test|Input|Output|
|-----|-----|-----|
|test_product_category_exist|patisserie|patisserie|
|ProductTests|baguel|baguel, patisserie|
|test_getproduct_with_authentification|`s.get("http://127.0.0.1:8000/api/product?available_on_website=True" )`|200,"application/json"|
|test_getproduct_without_authentification|`product_response = self.client.get("http://127.0.0.1:8000/api/product?available_on_website=True")`|403,"application/json"|
|test_create_order|`order = s.post("http://127.0.0.1:8000/api/order", json=data)`|201|
|test_message|`data={'subject':"sujet","message":"le message"}`|200|
|test_message_rate|`data={'subjeect':"sujet","message":"le message"}`|500|

- le code coverage est très faible au vu du manque de temps pour tester tous les aspects du site web.  
- [Lien code de test python](https://github.com/GregoireAntoine/DevWeb/blob/main/boulangerie/boulangerie/tests)



## Tests d'intégration : Bilan 

[Idem]


## Tests end-to-end : Bilan 

- Nombre de tests : 2 
- Dans le cadre de tests end2end, nous avons choisi de tester certaines parties du site web. Ces parties nous paraissaient intéressantes à être testées. Nous avons donc pris comme valeurs d'input l'identifiant des différents éléments qui devaient faire partie des tests end2end. 
 
|Test|Input|Output|
|-----|-----|-----|
|Send message|Url, l'input du sujet du message, l'input du sujet du texte, le bouton d'envoi du message |ok|
|Add Cart non visible for non authenticate|Url, L'id du bouton d'ajout d'un produit au panier|ok|
- le code coverage est très faible au vu du manque de temps pour tester tout les aspects du site web.  
- [Lien code Add Cart non visible for non authenticate](https://github.com/GregoireAntoine/DevWeb/blob/main/test_boulangerie/tests/e2e_add_cart_non_visible.js)
- [Lien code test_message](https://github.com/GregoireAntoine/DevWeb/blob/main/test_boulangerie/tests/e2e_send_message.js)
## Bilan général des tests

- Les tests sont portés sur des points précis du projet. 
- Malgré le nombre des tests minimums ont été effectués

# Tests individuels

## Grégoire Antoine
- Mon US 18 est testée avec des tests unitaires et est sujet à un test end-to-end. Malgré l'absence de test pour l'entièreté du projet, mon US ainsi que 2 autres sont testées à travers les tests unitaires mis en place. Les tests end-to-ends tests deux fonctionnalités du site web bien distinctes.

Au vu de la quantité de travail nécessaire à al réalisation de ce projet je pense que le nombre de tests fournit est correct.

  
- [Lien code Add Cart non visible for non authenticate](https://github.com/GregoireAntoine/DevWeb/blob/main/test_boulangerie/tests/e2e_add_cart_non_visible.js)
- [Lien code test_message](https://github.com/GregoireAntoine/DevWeb/blob/main/test_boulangerie/tests/e2e_send_message.js)
- [Lien code de test python](https://github.com/GregoireAntoine/DevWeb/blob/main/boulangerie/boulangerie/tests)


Le tableaux des valeurs input et ouput se trouve dans les chapitres " Tests end-to-end : Bilan" et " Tests unitaires : Bilan " ci-dessus

