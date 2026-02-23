**Data Quality Dashboard**

---

**1. Pourquoi mesurer le taux de rejet est plus important que le nombre brut de lignes rejetées ?**

Un nombre brut ne donne pas de perspective. Rejeter 1 000 lignes peut être critique si le dataset contient 10 000 lignes (10 %), mais presque négligeable sur 1 000 000 de lignes (0,1 %). Le taux de rejet apporte un indicateur comparable dans le temps, entre différentes sources ou environnements.

---

**2. Si le taux de rejet passe de 3 % à 18 % en une journée, quelles hypothèses peux-tu formuler ?**

Plusieurs explications possibles :

* **Modification de la source de données** : nouveau fournisseur, nouveau format de fichier ou changement de structure.
* **Problème en amont** : une application envoie soudainement des données incorrectes ou incomplètes.
* **Règle de validation trop stricte** : une nouvelle contrainte a été ajoutée dans le pipeline et bloque des cas auparavant acceptés.
* **Incident ponctuel** : fichier tronqué, export incomplet ou erreur lors du transfert.
* **Présence de données de test** : des données non destinées à la production ont été mélangées au flux réel.

---

**3. Quelle transformation Hop permet de calculer des agrégations comme AVG, COUNT ou MAX ?**

La transformation **Group By** permet de regrouper les enregistrements selon une ou plusieurs clés et d’appliquer des fonctions d’agrégation telles que COUNT, AVG, SUM, MIN ou MAX. Son fonctionnement est comparable à une clause GROUP BY en SQL.

---

**4. Quelle différence entre :**

* **COUNT(*)**
  Compte toutes les lignes présentes dans le résultat, indépendamment de la présence de valeurs NULL.

* **COUNT(colonne)**
  Compte uniquement les lignes où cette colonne possède une valeur.
  La différence entre COUNT(*) et COUNT(colonne) indique donc combien de valeurs sont manquantes.

---

**5. Pourquoi un dashboard de qualité doit-il être historisé ?**

Une observation ponctuelle n’est pas suffisante pour comprendre l’évolution de la qualité des données. L’historique permet notamment de :

* repérer des dégradations progressives,
* comparer la situation avant et après un changement technique,
* réaliser des audits sur la durée,
* identifier des problèmes récurrents à certains moments.

Sans historique, il est difficile de savoir si une anomalie est récente ou ancienne.

---

**6. Quel est le risque d'utiliser uniquement la moyenne pour analyser total_amount ?**

La moyenne est très sensible aux valeurs extrêmes. Une seule transaction très élevée peut faire grimper fortement l’indicateur et donner une vision trompeuse de la réalité. Pour une analyse fiable, il est préférable de regarder aussi la médiane, les valeurs minimum et maximum ainsi que la dispersion des données.

---

**7. À partir de quel seuil une donnée devient-elle un problème ?**

Qui décide ce seuil ?

Le seuil dépend du contexte métier. Dans certains cas, 1 % d’erreurs peut être tolérable, alors que pour des données financières ce serait critique.
La définition de ces limites se fait généralement en collaboration entre les équipes métier et les équipes data, en fonction des risques et des impacts.

---

**8. Quelle différence entre :**

* **Métrique descriptive**
  Elle décrit simplement l’état des données.
  Exemple : moyenne du champ total_amount, valeur maximale observée ou pourcentage de valeurs nulles.

* **Métrique d’alerte**
  Elle est associée à un seuil qui déclenche une action lorsque celui-ci est dépassé (notification, alerte, blocage du pipeline, etc.).

---

**9. Pourquoi exporter les métriques dans une table SQL peut être préférable à un CSV ?**

Un fichier CSV est facile à produire mais limité pour l’analyse. Une base SQL permet :

* d’exécuter des requêtes complexes sur l’historique,
* de croiser ces métriques avec d’autres tables,
* de gérer les droits d’accès,
* d’alimenter directement des outils de BI,
* et de gérer des volumes importants de données plus efficacement.

---

**10. Si les données sont propres mais incohérentes d'un point de vue métier, le dashboard le détectera-t-il ? Pourquoi ?**

Pas nécessairement. Les indicateurs techniques détectent surtout des problèmes structurels : valeurs manquantes, formats incorrects, types invalides ou doublons.
Une incohérence métier peut rester invisible si elle respecte techniquement le schéma. Par exemple, un remboursement supérieur au montant d’achat ou une date de livraison antérieure à la commande. Pour identifier ces cas, il faut définir explicitement des règles métier dans le pipeline ou dans les contrôles de qualité.
