**1. ERROR / WARNING / INFO**

* **ERROR** : un problème critique s’est produit. Le traitement peut s’interrompre ou certaines données sont rejetées.
* **WARNING** : une situation anormale est détectée mais le processus continue malgré tout.
* **INFO** : simple message de suivi indiquant le déroulement normal du pipeline.

---

**2. Pipeline qui "ne plante pas" mais défectueux**

Un pipeline peut s’exécuter sans erreur tout en produisant un résultat incorrect. Par exemple, une condition de filtrage trop restrictive ou une jointure qui ne trouve aucune correspondance peut supprimer des lignes sans générer d’alerte.

---

**3. Identifier la transformation la plus lente**

Dans le panneau d’exécution, l’onglet **Metrics** permet d’observer la durée d’exécution de chaque étape. La transformation avec la valeur **Duration** la plus élevée est généralement celle qui ralentit l’ensemble du pipeline.

---

**4. Chute soudaine de lignes sans erreur**

Cela peut provenir d’un filtre trop strict, d’une jointure qui ne trouve pas de correspondances ou d’une règle de validation qui exclut beaucoup d’enregistrements sans produire d’erreur explicite.

---

**5. Logs indispensables la nuit**

Lorsqu’aucun opérateur ne surveille les traitements, les journaux deviennent la seule source d’information pour comprendre un incident : moment exact du problème, étape concernée et nature de l’échec.

---

**6. Log système vs audit métier**

* **Log système** : informations techniques destinées aux équipes techniques (erreurs, performances, traces d’exécution).
* **Audit métier** : informations orientées activité, utiles pour le suivi fonctionnel (volumes traités, rejets, exécution d’un pipeline donné).

---

**7. Pourquoi simuler une erreur volontairement**

Provoquer une erreur contrôlée permet de comprendre comment les messages apparaissent dans les logs et où trouver l’information pertinente. C’est un entraînement utile avant de devoir diagnostiquer un incident réel.

---

**8. Détecter un goulot d'étranglement**

L’analyse se fait dans les **Metrics** : la durée d’exécution de chaque étape permet de repérer celle qui ralentit le flux. On peut également comparer le nombre de lignes en entrée et en sortie pour identifier un traitement inefficace.

---

**9. Centraliser les logs**

Rassembler tous les journaux dans un même système facilite l’analyse globale : corrélation entre pipelines, détection automatique d’incidents et conservation de l’historique sans devoir consulter de multiples fichiers.

---

**10. Informations minimales dans l'audit (2h du matin)**

* Heure de début et de fin du traitement
* Nom ou identifiant du pipeline
* Volume de données traitées et rejetées
* Code et description de l’erreur éventuelle
* Étape précise où le problème est survenu.
