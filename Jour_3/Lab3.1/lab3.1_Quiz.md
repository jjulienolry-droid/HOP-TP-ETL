**QUIZ 1 — LAB 3.1**

**Pipeline robuste Taxi**

---

**1. Quelle est la différence fondamentale entre une erreur de transformation et une ligne invalide métier ?**

Une erreur de transformation correspond à un problème technique qui empêche le traitement de la donnée (format incorrect, conversion impossible, etc.).
Une ligne invalide métier, au contraire, peut être traitée techniquement mais ne respecte pas une règle fonctionnelle définie par le métier.

---

**2. Pourquoi est-il dangereux de laisser passer des total_amount < 0 dans un pipeline de production ?**

Autoriser des montants négatifs peut fausser les calculs financiers comme les totaux ou les moyennes. Cela peut aussi dégrader la fiabilité des tableaux de bord et masquer des anomalies ou des pertes de revenus.

---

**3. Explique la différence entre :**

* **un rejet technique :**
  Il se produit lorsque la donnée ne peut pas être interprétée correctement par le système.
  Exemple : une date écrite `2023-02-30`, qui n’existe pas.

* **un rejet métier :**
  La donnée est valide techniquement mais incohérente d’un point de vue métier.
  Exemple : un trajet avec 0 km parcouru mais un tarif de 50 €.

---

**4. Pourquoi un pipeline doit-il être rejouable (idempotent) ?**

Donne un scénario réel où cela devient critique.

Un pipeline idempotent garantit qu’exécuter plusieurs fois le même traitement sur les mêmes données donne toujours le même résultat, sans créer de doublons ni d’incohérences.

**Exemple concret :**
Si un traitement s’arrête à cause d’une panne serveur au milieu du chargement, il doit être possible de le relancer sans réinsérer les données déjà chargées avant l’incident.

---

**5. Que se passe-t-il si le schéma du CSV change (nouvelle colonne, colonne supprimée) ?**

Comment anticiper cela dans Hop ?

Le pipeline peut échouer à cause d’un mauvais mapping ou bien associer les mauvaises valeurs aux colonnes.

Pour limiter ce risque dans Hop, on peut activer la gestion des erreurs sur l’étape d’entrée et privilégier l’association des champs par nom plutôt que par position.

---

**6. Pourquoi est-il préférable de séparer les flux "clean" et "rejected" plutôt que de simplement supprimer les lignes invalides ?**

Supprimer directement les lignes problématiques entraîne une perte d’information.
En séparant les flux, on peut analyser les erreurs, conserver une trace pour audit et éventuellement corriger puis réintégrer ces données.

---

**7. Quelle transformation Hop permet de filtrer les lignes selon une condition logique ?**

La transformation **"Filter rows"**.

---

**8. Dans une architecture professionnelle, qui définit les règles de validation :**

* le data engineer
* le métier
* les deux ?

Explique.

Les deux interviennent. Les équipes métier formulent les règles fonctionnelles (par exemple : un montant ne peut pas être négatif), tandis que le data engineer les traduit en contrôles techniques dans le pipeline.

---

**9. Pourquoi ajouter un processing_timestamp peut être stratégique ?**

Ce champ permet de savoir à quel moment une donnée a été traitée ou chargée.
Il est utile pour l’audit, le suivi des traitements et les architectures incrémentales, notamment avec des modèles comme les SCD.

---

**10. Si ton pipeline traite 10 millions de lignes, quelle étape risque d’être la plus coûteuse en performance ?**

Les étapes dites bloquantes, qui doivent accumuler les données avant de continuer le traitement.
Par exemple le tri des lignes (**Sort rows**) ou certaines jointures lourdes mal optimisées, qui peuvent consommer beaucoup de mémoire et ralentir fortement le pipeline.
