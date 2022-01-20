# Scikit-Learn Design

L'API (Application Programming Interface) Scitkit-Learn est remarquablement bien conçue. Voici ses principaux principes de conception :

## Cohérence (*Consistency*)

Tous les objets partagent une interface simple et cohérente

### Estimateurs

**Tout objet qui permet d'estimer des paramètres basés sur un JdD** est appelé un *estimateur* (ex : *imputer* est un estimateur). L'estimation elle-même est réalisée par la méthode `fit()` qui ne prend qu'un JdD en paramètre (2 dans le cas d'apprentissage supervisé ; JdD + labels).

### Transformateurs

### Prédicteurs

## Inspection

## Non-prolifération des classes

## Composition

## Valeurs par défaut