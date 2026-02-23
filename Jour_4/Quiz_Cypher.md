**QUIZ Cypher — 10 Questions & Réponses**

---

**1. Quelle différence entre CREATE et MERGE ?**

`CREATE` ajoute systématiquement un nouveau nœud ou une nouvelle relation, même si un élément identique existe déjà, ce qui peut produire des doublons.
`MERGE`, lui, cherche d’abord un élément correspondant. S’il existe, il l’utilise ; sinon il le crée. Cette approche est plus sûre pour des pipelines ETL car elle évite les duplications.

---

**2. Pourquoi Cypher est un langage déclaratif ?**

Avec Cypher, on exprime le résultat attendu plutôt que les étapes détaillées pour y parvenir. Le moteur de la base de données décide ensuite du plan d’exécution le plus efficace, de manière similaire au fonctionnement du SQL dans les bases relationnelles.

---

**3. Que signifie `MATCH (a)-[:REL]->(b)` ?**

Cette instruction recherche tous les nœuds `a` reliés à des nœuds `b` par une relation de type `REL`.
La flèche indique la direction de la relation, de `a` vers `b`.

---

**4. Quelle différence entre COUNT(*) et COUNT(DISTINCT) ?**

`COUNT(*)` comptabilise toutes les lignes retournées par la requête, y compris celles qui représentent des répétitions.
`COUNT(DISTINCT x)` ne compte que les valeurs différentes de `x`. Ainsi, si plusieurs trajets mènent vers la même zone, ils seront regroupés dans le calcul distinct.

---

**5. Pourquoi WITH est-il nécessaire ?**

`WITH` sert à transmettre les résultats intermédiaires dans une requête. Il agit comme une étape de transition permettant d’enchaîner des opérations : filtrage, agrégation ou nouveaux `MATCH`.

---

**6. Comment éviter les doublons dans un ETL graphe ?**

La pratique courante consiste à utiliser `MERGE` plutôt que `CREATE`, et à définir des contraintes d’unicité sur certaines propriétés clés. De cette manière, chaque entité importante n’est créée qu’une seule fois.

---

**7. Quelle différence entre relation SQL et relation graphe ?**

Dans un modèle relationnel, les liens entre entités sont reconstruits via des jointures entre tables, souvent coûteuses en calcul.
Dans un graphe, la relation est stockée directement entre les nœuds, ce qui permet de naviguer dans les connexions beaucoup plus efficacement.

---

**8. Pourquoi les graphes sont puissants pour la fraude ?**

Les activités frauduleuses apparaissent souvent dans les interactions entre acteurs : comptes liés, transactions suspectes, réseaux de complicité. Les bases de données graphe facilitent l’exploration rapide de ces relations et la détection de motifs suspects.

---

**9. Que fait DETACH DELETE ?**

Cette commande supprime un nœud ainsi que toutes les relations qui lui sont attachées. Sans `DETACH`, la suppression échoue si des relations existent encore.

---

**10. Pourquoi un graphe est plus naturel pour modéliser des réseaux ?**

De nombreux systèmes réels reposent sur des connexions : relations sociales, transport, recommandations, etc. Le modèle graphe représente directement ces liens, ce qui correspond mieux à la structure réelle des données que les tables relationnelles.
