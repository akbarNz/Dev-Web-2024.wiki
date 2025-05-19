# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

-Node.js

-Express

## 1.1 Justification du choix 

### Node.js
**Pourquoi Node.js ?**

Node.js est un environnement d’exécution qui permet d’exécuter du JavaScript sur un serveur.

 Comparaison avec d’autres environnements :
- Django (Python) : framework complet mais plus monolithique, moins orienté API-first.

- Spring Boot (Java) : très robuste mais plus lourd et long à mettre en place pour des projets de taille moyenne.

- Ruby on Rails : rapide mais moins populaire aujourd’hui et moins orienté JS.

  Avantages spécifiques :
- Uniformité du langage avec les technologies frontend.

- Fonctionne de manière asynchrone donc si une requête est plus longue que prévue d'autres requêtes pourront quand même être effectuées en utilisant toujours q'un seul thread.

- Gère efficacement un volume élevé de requêtes.

- Utilisé par des plateformes comparables (Uber par exemple).

Sources : 
- https://seclgroup.com/companies-use-node-js/
- https://moodle.ephec.be/mod/folder/view.php?id=620226

### Express
**Pourquoi Express ?**
Express est un framework node.js léger qui permet de construire des APIs REST de manière rapide et claire.

 Alternatives :

- NestJS : Plus compliqué à prendre en main et vu l'entièreté de nouvelle technologies utilisé nous avons pris la décisions de partir sur le framework le plus simple et performant

 Avantages spécifiques :

- Très facile d'utilisation.

- Très performant.

Source : 
- https://expressjs.com/fr/
- https://www.codeur.com/blog/nodejs-framework/

# 2. Backend : base de données

- Postgresql

## 2.1 Justification du choix 

### PostgreSQL :

**Pourquoi PostgreSQL ?**

PostgreSQL est un SGBD puissant et parfaitement adapté à notre projet car est un type de base de données relationnel qui correspond parfaitement à notre besoin d'avoir des tables liés entre elle telle que les tables :

- studios,

- artistes,

- réservations,

- favoris, etc.

 Comparaison avec des alternatives : 

- MongoDB (NoSQL) : Mauvais choix pour notre projet car ici la relation entre entités est centrale, donc PostgreSQL est plus cohérent.

  Avantages spécifiques :
- Support des transactions ACID, essentiel pour gérer les réservations sans erreurs.

- Possibilité de disposer de ‘vues' (tables virtuelles résultantes d'une requête SQL de type SELECT...).

- 100 % open source.

Sources : 
- https://aws.amazon.com/fr/compare/the-difference-between-mongodb-and-postgresql/
- https://data.sigea.educagri.fr/download/sigea/supports/PostGIS/distance/perfectionnement/M01_rappels_et_concepts/co/10_avantages_inconvenients.html
- https://www.ibm.com/fr-fr/topics/postgresql

# 3. Frontend

**[Technologies choisies avec justification]**

## 3.1 Justification du choix 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

Exemples de ce qu'il ne faut pas faire : 
"Nous avons choisi Django" 
- "parce que nous avons fait du Python en Q1 "
- "parce que nous avions envie d'apprendre cette technologique "
- "parce que c'est une technologie très utilisée sur Internet ]

# 4. Autres choix

