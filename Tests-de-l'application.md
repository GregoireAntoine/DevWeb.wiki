# Présentation globale des tests

Tests unitaires : Nous utilisons le module unitest. Python unittest est un framework de test intégré pour tester le code Python. Il dispose d'un lanceur de test, ce qui nous permet d'exécuter les tests sans trop d'effort. Ainsi, nous pouvons utiliser la fonction intégrée Test de l'unité module pour tester sans utiliser les modules tiers. Et  Nous utilisons Karma pour Angular .Nous utilisons karma car c'est le module de test standard d'Angular.

Tests end-to-end : Nous utilisons le module unitest. Python unittest est un framework de test intégré pour tester le code Python. Il dispose d'un lanceur de test, ce qui nous permet d'exécuter les tests sans trop d'effort. Ainsi, nous pouvons utiliser la fonction intégrée Test de l'unité module pour tester sans utiliser les modules tiers.

Test d'intégration :

## Tests unitaires : Bilan

[A indiquer : 
- 8
- La méthodologie pour le choix des valeurs des inputs se base pour une partie des tests en django sur la récupération de donées directement depuis la base de données. Cela permet de conserver l'intégrité des tests tout au long de l'existence du projet. Ensuite certains tests ont des valeurs prédéfinies car nous vérifions le traitement spécifique lors d'un cas précis de données reçues.
- 
|Test|Input|Output|
|-----|-----|-----|
|test_product_category_exist|patisserie|patisserie|
|ProductTests|baguel|baguel, patisserie|
|test_getproduct_with_authentification|`s.get("http://127.0.0.1:8000/api/product?available_on_website=True" )`|200,"application/json"|
|test_getproduct_without_authentification|`product_response = self.client.get("http://127.0.0.1:8000/api/product?available_on_website=True")`|403,"application/json"|
|test_create_order|`order = s.post("http://127.0.0.1:8000/api/order", json=data)`|201|


- si possible la couverture des tests concernés.  
- [Lien code de test](https://github.com/GregoireAntoine/DevWeb/tree/main/boulangerie/boulangerie/tests)


## Tests d'intégration : Bilan 

[Idem]


## Tests end-to-end : Bilan 

2

## Bilan général des tests

[Analyse de la qualité de la validation du projet]

# Tests individuels

## Etudiant 1

[Bilan personnel de la réalisation des tests de l'US implémentée. ]
[Lien vers le code de test produit par l'étudiant]
[Tableau de valeurs input/output utilisés pour chaque test]

