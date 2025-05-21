# Résumé coaching 6.a
```diff
+ Le groupe a pu mettre en ligne l'application développée dans son état actuel.
+ Le groupe peut expliquer ce qu'il a dû faire pour héberger et déployer, et justifier les choix. 

+ Le groupe présente sur le wiki le choix qui a été posé pour héberger l'application web : fournisseur, configuration matérielle, prix, garantie, plateforme logicielle, …
+ Le groupe présente sur le wiki la configuration du serveur utilisée et la justifie. 
+ Les étudiants présentent sur le wiki la manière dont le code est déployé en production : moment, étapes, outils et protocoles utilisés, …  
+ Le groupe explique dans le wiki l'automatisation (CI/CD) qui aurait été mis en place.
```
## 1. Choix du serveur d'hébergement

Pour le déploiement, nous avons décidé de le faire sur le vps fournit par l'éphec. Pour ce faire, nous avons donc mis en place notre architecture de fichier comme ceci : 

![image](https://github.com/user-attachments/assets/7a1e8cda-9807-439e-b9e3-141e6bef6ce0)

Dans ce dossier nommé `site_dev` nous retrouvons différents dossiers et fichiers tels que : 

- Fichier_DB : concerne le fichier contenant notre base de donnée.
- backend : dossier contenant tous les fichiers pour le backend
- compose.yml : qui nous sert à construire notre projet pour le déployer.
- frontend : dossier qui sert à stocker les fichiers utiles pour le frontend 
- nginx.conf : qui nous sert de fichier de configuration pour le proxy, le https, le ssl/tls, etc...

Ensuite, nous avons des dossiers et fichiers dans le dossier /backend : 

![image](https://github.com/user-attachments/assets/1cf7027d-547b-4b48-b6e5-58134caacaad)

- DockerFile : ce fichier est utilisé pour créer un container afin de construire notre application.
- Controllers : ce dossier est utile pour recentrer tout le code communiquant avec la base de donnée.
- db : configuration de la connexion avec la db.
- firebase : fichier de configuration pour se connecter à firebase
- middleware : dossier contenant des fichiers pour l'authentification.
- routes : dossier contenant tous les fichiers des routes qui communique avec les controllers et donc la db.
- server : ce fichier nous sert de point d'entrée communique avec le front comme le back

Pour terminer, nous avons un dossier /frontend : 

![image](https://github.com/user-attachments/assets/b2456baa-e361-44f0-a16b-689d2b2c3324)

- DockerFile : ce fichier est utilisé pour créer un container afin de construire notre application.
- public : ce dossier gère les différentes parties de notre application react tel que le favicon, la SPA, etc..
- src : dans ce dossier, nous avons des sous dossiers : 

![image](https://github.com/user-attachments/assets/531a9610-f90d-45a7-93a7-89fff6ad4400)

Les plus importants sont : 
- components : qui gère tous les fichiers en .js pour notre application.
- styles : qui gère le côté css de l'application.
- App : qui est la SPA de notre site.

Voici la configuration de nos Dockerfile : 

/backend : 

![image](https://github.com/user-attachments/assets/1ce107cc-63a5-465d-b725-600244b52c39)

/frontend : 

![image](https://github.com/user-attachments/assets/1368d483-bc27-44ba-8a84-689142d64c08)

et notre compose.yml pour build et déployer notre application : 

![image](https://github.com/user-attachments/assets/a409cbb3-e9c6-4769-b6a1-078380a5a2f5)

Une fois que l'application est up vous pouvez vous rendre sur cette adresse : 

https://www.l2-10.ephec-ti.be/

et vous aurez ce bel aperçu : 

![image](https://github.com/user-attachments/assets/5cf99767-0d11-4f2e-9ab1-a5d3ac296db5)



## 2. Automatisation (CI/CD)

Cela n'a pas été mis en place

## 3. Déploiement temporaire sur Render

Avant de déployer sur le VPS, nous avons rencontré quelques difficultés à faire fonctionner notre application. Dans le cas où nous ne serions pas capables de la faire fonctionner sur le VPS, nous avons donc décidé de la déployer sur une plateforme tierce, en l’occurrence Render, où il est possible de déployer à la fois la base de données, le site web et l’API.
Pour cela, il suffisait de lier notre repository GitHub et de spécifier quel dossier nous souhaitions déployer : le dossier backend pour l’API, et le dossier frontend pour le site web (l’adresse de l’API étant bien sûr cachée dans un fichier .env, que l’on peut définir directement sur la plateforme).

![image](https://github.com/user-attachments/assets/86188aa6-2a28-42c2-99b5-582ae7d8f2e8)

![image](https://github.com/user-attachments/assets/e4412d9b-1a17-411e-9b12-6d82c4ac63ad)

La base de données fonctionnait un peu différemment. Nous utilisions une connexion SSH pour y accéder depuis notre application PgAdmin en local, ce qui nous permettait de créer les tables. Par la suite, l’API utilise cette même connexion SSH pour communiquer avec la base de données.
Le lien vers la base est bien entendu stocké dans un fichier .env, qui n’est pas partagé publiquement sur GitHub, mais que l’on peut configurer directement sur la plateforme Render.

![image](https://github.com/user-attachments/assets/8dc0f644-d60a-4062-926a-acccca8b6549)
