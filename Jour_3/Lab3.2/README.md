Lab_2 — Calcul du taux de rejet

Présentation rapide

Pipeline Hop : Lab2.hpl — sert à déterminer le nombre de lignes valides, celles rejetées, ainsi que le pourcentage de rejet.

Fichier source : data.csv

Questions / notes associées : QUIZ 2 — LAB 3.md

Exécution

Ouvrir le pipeline Lab2.hpl dans Apache Hop.

Lancer l’exécution du pipeline.

Les résultats sont écrits dans les dossiers configurés dans le workflow (clean / rejected / totals).

Éléments clés

Le tri des données se fait dans la transformation Filter rows, avec des règles basées sur total_amount, passenger_count et les dates.

Les totaux sont calculés via des transformations Group By afin d’obtenir :

le nombre d’entrées valides,

le nombre d’entrées rejetées.

Le pourcentage de rejet est ensuite calculé avec deux transformations Calculator (addition puis division).