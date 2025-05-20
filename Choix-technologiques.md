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

PostgreSQL est un SGBD puissant et parfaitement adapté à notre projet, car est un type de base de données relationnel qui correspond parfaitement à notre besoin d'avoir des tables liées entre elle telle que les tables :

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

- React

## 3.1 Justification du choix 

[Cette justification (et toutes celles qui suivent) doit être argumentée avec indication des sources utilisées (par ex. lien vers la biblio spécifiant le n° de la ressource). Elle doit mentionner les technologies concurrentes et indiquer en quoi celle choisie se démarque des autres.  Le choix effectué ne doit pas être trivial.  

### C'est quoi React : 
React est une bibliothèque open source qui a été développé par facebook en 2013. React est souvent utilisé pour créer des sites à page unique (SPA). Il est capable de gérer les couches de vues des applications web et mobile. React à une liaison de données unidirectionnelle, c'est-à-dire que sa structure passe du parent à l'enfant. 

### Pourquoi choisir React : 

React est excessivement léger, il est facile à apprendre et à mettre en place. De plus, durant le développement, il est possible d'utiliser des bibliothèques tierces.

Simple à apprendre. En effet, React st connu pour sas simplicité de compréhension et donc de lancement dans un projet. La bibliothèque est adaptée au SEO, et est concentrée sur la rapidité de rendu. Les entreprises prennent donc react pour la rapidité d'affichage et de chargement.

Code réduit. Pour continuer, avec React, vous avez un code similaire à la fois pour le côté client et pour le côté serveur. Par conséquent, en utilisant React n bénéficie d'une rapidité accrue et ça rend le site plus attrayant.

### Le grand concurrent de React :  

Il s'agit d'Angular. Angular est une plateforme opensource basée sur du TypeScript et un framework développé par Google. Angular comme React ne travail que sur des SPA (Single Page). Mais la grande différence est qu'il utilise la liaison de donnée bidirectionnelle. C'est-à-dire que quand une modification est réalisée et enregistrée, la valeur de la propriété est automatiquement mise à jour.

### Tableau comparatif de l'utilisation de React VS Angular : 


Paramètres | Angular | React
-- | -- | --
Type | Framework complet | Bibliothèque JavaScript
Type de DOM | DOM réel | DOM virtuel
Liaison de données | Liaison de données bidirectionnelle | Liaison de données unidirectionnelle
Écrit en | Typescript | JavaScript
Modèles | JSX + J% (ES5/ES6) | HTML + TypeScript
Abstraction | Moyenne | Forte
Inclusion de la bibliothèque JavaScript dans le code source | Impossible | Faisable
Modèle | Modèle MVC | DOM virtuel
Test et débogage | Solution complète dans un seul outil | Nécessite un ensemble d’outils supplémentaires
Liberté | Limitée | Permet un choix de bibliothèques, d’architecture et d’outils

Sources : 

- https://kinsta.com/fr/blog/angular-vs-react/#angular-vs-react--une-comparaison-en-profondeur
- https://search.brave.com/search?q=Pourquoi+prendre+react+et+pas+angular&source=csChrome&summary=1&conversation=9fa04b7d3b375e1a55fa3f

