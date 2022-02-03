# Définitions

## Hyperparamètre

Un hyperparamètre permet d'ajuster la régularisation à appliquer durant un apprentissage. Il applique une contrainte au modèle.

C'est un paramètre d'un algorithme d'apprentissage (et pas un paramètre du modèle). En tant que tel, il n'est pas affecté par l'algorithme d'apprentissage lui-même ; il doit être défini avant l'entraînement et doit rester constant pendant.

Augmenter la valeur d'un hyperparamètre permet de réduire l'overfitting.

Réduire la contrainte sur un modèle permet de diminuer l'underfitting (cad réduire l'hyperparamètre de régularisation).

## Mesures de performance

Pour savoir quelles valeurs vont permettre à notre modèle d'avoir les meilleures performances.

### Utility function

Également appelé *fitness function*. Mesure combien le modèle est **bon**.

### Fonction de coût (*cost function*)

Mesure combien le modèle est **mauvais**.

## Modèle

Le mot "modèle" peut faire référence à un type de modèle (par exemple, la régression linéaire), à ​​une architecture de modèle entièrement spécifiée (par exemple, la régression linéaire avec une entrée et une sortie) ou au modèle formé final prêt à être utilisé pour les prédictions. 

La sélection de modèle consiste à choisir le type de modèle et à spécifier complètement son architecture. Former un modèle signifie exécuter un algorithme pour trouver les paramètres qui lui permettront de mieux s'adapter aux données de formation (et de faire de bonnes prédictions sur de nouvelles données).

## Régularisation

Contraindre un modèle pour le rendre plus simple et réduire le risque d'overfitting.

Il faut trouver le bon équilibre entre un ajustement parfait des données d'entraînement et garder le modèle suffisamment simple pour s'assurer qu'il se généralisera bien.