# Scikit-Learn Design

L'API (Application Programming Interface) Scitkit-Learn est remarquablement bien conçue. Voici ses principaux principes de conception :

## Cohérence (*Consistency*)

Tous les objets partagent une interface simple et cohérente

### Estimateurs

*Tout objet qui permet d'estimer des paramètres basés sur un JdD* est appelé un **estimateur** (ex : `imputer` est un estimateur). L'estimation elle-même est réalisée par la méthode `fit()` qui ne prend qu'un JdD en paramètre (2 dans le cas d'apprentissage supervisé ; JdD + labels).

*Tout autre paramètre requis pour guider le processus d'estimation*  est considéré comme un **hyperparamètre** et il *doit être défini comme une instance variable* (généralement via un paramètre du constructeur).

### Transformateurs

*Certains estimateurs peuvent également tansformer un JdD* ; ces derniers sont appelés des **transformateurs**. La transformation est réalisée par la méthode `tansform()` avec le JdD à transformer en paramètre. Cette transformation *dépend généralement des paramètres appris*, comme c'est le cas pour un `imputer`.

Tous les transformateurs ont la méthode `fit_transform()` qui est équivalente à appeler `fit()` puis `transform()` (mais le plus souvent, `fit_transform` est optimisée et s'exécute beaucoup plus vite).

### Prédicteurs

Enfin, certains *estimateurs, pour un JdD donné, son capables de faire des prédictions : on les appelle des **prédicteurs**.

Un prédicteur a une méthode `predict()` qui prend un JdD de nouvelles instances et retourne un JdD avec les instances correspondantes.

Il a également une méthode `score()` qui mesure la qualité des prédictions, pour un JdD donné (et les labels correspondants, dans le cas d'apprentissage supervisé).

## Inspection

*Tous hyperparamètres des estimateurs sont accessibles directement via les instances de variables publiques* (ex : `imputer.strategy`), et *tous les paramètres appris des estimateurs sont accessibles via des instances de variables publiques* avec le suffixe "_" (ex : `imputer.statistics_`)

## Non-prolifération des classes

Les **JdD sont représentés** en tant que **tableau NumPy** ou **matrice creuse** (*Sparse Matrix*), plutôt qu'en tant que classes fabriquées soi-même. Les **hyperparamètres** sont des *nombres* ou des *chaînes de caratctères*.

## Composition

Les blocs existants sont réutilisés autant que possible. Par exemple, il est facile de créer un estimateur d'un pipeline à partir d'une séquence arbitraire de transformateurs, suivis par un estimateur final.

## Valeurs par défaut

Scikit-Learn fournit un nombre raisonnable de valeurs par défaut pour ses paramètres, rendant facile la création rapide d'un système de travail de base.