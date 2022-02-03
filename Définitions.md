# Définitions

## Hyperparamètre

Un hyperparamètre permet d'ajuster la régularisation à appliquer durant un apprentissage. Il applique une contrainte au modèle.

C'est un paramètre d'un algorithme d'apprentissage (et pas un paramètre du modèle). En tant que tel, il n'est pas affecté par l'algorithme d'apprentissage lui-même ; il doit être défini avant l'entraînement et doit rester constant pendant.

Augmenter la valeur d'un hyperparamètre permet de réduire l'overfitting.

Réduire la contrainte sur un modèle permet de diminuer l'underfitting (cad réduire l'hyperparamètre de régularisation).

## Régularisation

Contraindre un modèle pour le rendre plus simple et réduire le risque d'overfitting.

Il faut trouver le bon équilibre entre un ajustement parfait des données d'entraînement et garder le modèle suffisamment simple pour s'assurer qu'il se généralisera bien.