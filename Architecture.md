# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

Voici comment est organisé notre backend : 

![image](https://github.com/user-attachments/assets/7f0775ce-4d33-4307-b3c7-e553e5ebbebf)

Différents dossiers tels que : 

- **Controllers** : Les controllers avec les commandes vers notre base de donnée.
- **Middleware** : qui s'occupe de la partie dédiée à l'authentification.
- **Routes** : Comme son nom l'indique, sert pour ramener les différentes routes dans les différents fichiers.

Ainsi que différents fichiers : 

- **.env** : qui recense tous les points sensibles tels que les mots de passe ou nos clés api.
- **db** : Qui permet de faire la connexion avec la base de donnée.
- **firebase** : Qui permet de faire la connexion avec la base de donnée firebase pour notre projet d'électronique.
- **server** : qui est le point centrale de notre application. Permet la gestion entre le côté backend et frontend.

## 1.2 Diagramme de classes UML

![image](https://github.com/user-attachments/assets/675766ca-6967-40a5-9ed0-d12f689d6d4a)

Cette base de données semble être conçue pour gérer un système de réservation de studios. Elle comprend 6 tables principales :

La table "client" stocke les informations utilisateurs (nom, email, téléphone, photo, mot de passe, authentification à deux facteurs).
La table "studio" contient les détails des studios disponibles (nom, description, adresse, coordonnées GPS, prix par heure, équipements, photos).
La table "reservation" gère les réservations avec date, nombre de personnes, heures de début/fin, statut et prix total.
La table "avis" permet aux clients de laisser des évaluations avec une note et date de création.
La table "favori" enregistre les studios favoris des clients.
La table "villes" liste probablement les villes disponibles avec leurs codes postaux.

Les relations entre tables sont établies par des clés étrangères (client_id, studio_id), permettant de savoir qui a réservé quel studio, qui a laissé quel avis, etc.

# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

![image](https://github.com/user-attachments/assets/ec21f050-f056-4b1b-a6e5-a282d8ab2bc8)
![image](https://github.com/user-attachments/assets/b74bf81e-096e-4af3-b292-26897946a898)


## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

# 3. Frontend

## 3.1 Organisation du code

Voici l'organisation de notre frontend : 

![image](https://github.com/user-attachments/assets/8741790a-e8f5-412a-98c0-84b3ac88385c)

Dossiers

node_modules/ - Dépendances du projet
public/ - Fichiers statiques accessibles directement
src/ - Code source de l'application

_mocks_/ - Simulations pour les tests
components/ - Composants React réutilisables
styles/ - Fichiers de styles CSS


Fichiers racine

favicon.ico - Icône du site web
index.html - Point d'entrée HTML
logo192.png/logo512.png - Logos pour différentes résolutions
manifest.json - Configuration PWA
robots.txt - Instructions pour les robots d'indexation
zikfreek_VF.png - Image du projet

Fichiers src

App.js - Composant principal de l'application
App.test.js - Tests unitaires pour App
index.js - Point d'entrée JavaScript
logo.svg - Logo vectoriel
reportWebVitals.js - Mesure des performances web
setupProxy.js - Configuration du proxy de développement
setupTests.js - Configuration de l'environnement de test

Configuration

package-lock.json - Verrouillage des versions de dépendances
package.json - Configuration du projet et dépendances

## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

Version 1 : 

![image](https://github.com/user-attachments/assets/05e5deae-7c99-49aa-a88f-7eaded67c9b8)

Version 2 : 

![image](https://github.com/user-attachments/assets/c860ee01-061f-40f4-ab61-cf21a1330042)

Version 3 : 

![image](https://github.com/user-attachments/assets/776601df-3bfe-4075-bfda-5a7c69de00e6)

Version 4 : 

![image](https://github.com/user-attachments/assets/47d2f05f-d59e-42a0-9d11-868cf8d67c8c)

Version Finale : 

![image](https://github.com/user-attachments/assets/f792de13-45cd-4cfe-82ac-fde3d68261d5)

