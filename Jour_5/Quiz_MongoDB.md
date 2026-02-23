# QUIZ — MongoDB (10 Questions) : Réponses

---

## 1️⃣ Différence fondamentale entre modèle relationnel et modèle document

* **Modèle relationnel (SQL)** : les données sont organisées dans des **tables** structurées avec lignes et colonnes. Le schéma est généralement strict et les liens entre tables passent par des clés étrangères et des jointures.
* **Modèle document (MongoDB)** : les informations sont stockées dans des **documents JSON/BSON**, pouvant contenir des structures imbriquées. Le schéma est plus souple et les données liées peuvent être regroupées dans un même document.

---

## 2️⃣ L'opérateur `$group`

L’étape `$group` sert à rassembler des documents selon un champ et à appliquer des opérations d’agrégation comme `$sum`, `$avg` ou `$count`.

**Équivalent en SQL :** `GROUP BY`

```js
// MongoDB
db.taxi.aggregate([
  { $group: { _id: "$zone", total: { $sum: "$montant" } } }
])

-- SQL
SELECT zone, SUM(montant)
FROM taxi
GROUP BY zone;
```

---

## 3️⃣ Différence entre `$match` et `find()`

* **`find()`** : méthode de requête simple exécutée directement sur une collection.
* **`$match`** : étape utilisée dans un **pipeline d’agrégation** (`aggregate()`), permettant de filtrer les documents avant d’autres opérations comme `$group` ou `$lookup`.

```js
// Requête simple
db.taxi.find({ zone: "Paris" })

// Pipeline d’agrégation
db.taxi.aggregate([
  { $match: { zone: "Paris" } },
  { $group: { _id: "$chauffeur", total: { $sum: "$montant" } } }
])
```

---

## 4️⃣ Pourquoi MongoDB n'impose pas de schéma strict ? Quels risques ?

**Avantage :** grande flexibilité. Les documents peuvent évoluer facilement et contenir des structures différentes selon les besoins.

**Risques :**

* incohérences de types ou de noms de champs,
* absence de contraintes d’intégrité fortes,
* requêtes qui manquent certaines données,
* complexité accrue lorsque le projet grandit sans règles de modélisation claires.

---

## 5️⃣ Embedding vs Referencing

* **Embedding** : les données associées sont intégrées directement dans le document principal. Cela accélère la lecture puisqu’un seul accès suffit.
* **Referencing** : le document contient seulement une référence (`_id`) vers une autre collection, ce qui évite la duplication mais nécessite parfois une jointure via `$lookup`.

**Principe courant :**

* embedding si les données sont petites et souvent consultées ensemble,
* referencing si elles sont volumineuses ou partagées par plusieurs documents.

---

## 6️⃣ L'opérateur `$lookup`

`$lookup` permet de relier deux collections au sein d’un pipeline d’agrégation, un peu comme une jointure.

**Équivalent SQL :** `JOIN`

```js
// MongoDB
db.commandes.aggregate([
  {
    $lookup: {
      from: "clients",
      localField: "client_id",
      foreignField: "_id",
      as: "infos_client"
    }
  }
])

-- SQL
SELECT *
FROM commandes
JOIN clients
ON commandes.client_id = clients._id;
```

---

## 7️⃣ Pourquoi Mongo est performant pour les données semi-structurées ?

* Le format **BSON** gère naturellement les objets imbriqués et les tableaux.
* Les documents peuvent contenir des champs variables sans migration de schéma.
* Une lecture récupère souvent toute l’information en une seule opération.
* Le système supporte nativement la montée en charge horizontale grâce au **sharding**.

---

## 8️⃣ Différence entre `insertOne()` et `updateOne()`

* **`insertOne()`** ajoute un nouveau document dans la collection.
* **`updateOne()`** modifie un document existant correspondant à un filtre. Si aucun document ne correspond, rien n’est modifié, sauf si l’option `upsert: true` est utilisée.

```js
// Insertion
db.taxi.insertOne({ chauffeur: "Paul", montant: 15.5 })

// Mise à jour
db.taxi.updateOne(
  { chauffeur: "Paul" },
  { $set: { montant: 20.0 } }
)
```

---

## 9️⃣ Pourquoi l'indexation est critique dans Mongo ? Comment créer un index ?

Sans index, la base doit parcourir tous les documents pour trouver un résultat, ce qui devient très lent avec de gros volumes.

Avec un index (généralement basé sur une structure de type **B-Tree**), MongoDB peut localiser les données beaucoup plus rapidement.

```js
// Création d'un index
db.taxi.createIndex({ zone: 1 })

// Liste des index
db.taxi.getIndexes()
```

---

## 🔟 Dans quel cas MongoDB est moins adapté que Neo4j ?

MongoDB est moins efficace lorsque les données reposent fortement sur des **relations complexes** entre entités. Par exemple :

* moteurs de recommandation,
* réseaux sociaux,
* analyse de fraude,
* calcul de chemins ou de connexions.

Dans ces cas, une base orientée graphe comme **Neo4j** est optimisée pour parcourir rapidement les relations.

---

## 🎓 Bonus — Système de recommandation Taxi : SQL, Mongo ou Neo4j ?

La solution la plus naturelle est généralement **Neo4j**.

Un système de recommandation implique des relations entre :

* passagers,
* zones de départ et d’arrivée,
* chauffeurs,
* créneaux horaires.

**Limites du SQL :** les analyses relationnelles profondes nécessitent de nombreuses jointures imbriquées, souvent lourdes à exécuter.

**Limites de MongoDB seul :** bien adapté au stockage des trajets et profils, mais l’exploration des relations demanderait de multiples `$lookup`, peu efficaces pour des graphes complexes.

**Atout d’un graphe :**

* entités modélisées comme nœuds,
* interactions représentées par des relations,
* requêtes de type exploration ou recommandation exécutées efficacement.

**Architecture souvent utilisée en production :**

* MongoDB → stockage opérationnel des courses
* Neo4j → analyse des relations et recommandations
* Base SQL → reporting et indicateurs métier.