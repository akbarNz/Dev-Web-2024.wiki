# Résumé coaching 5.a
```diff
+ Les choix de conception de l'API sont expliqués sur le Wiki : Ressources exposées, choix de nommage, technologie utilisée… Les noms et conventions utilisés sont cohérents.
+ La documentation de l'API est accessible depuis le Wiki.  Elle est claire et bien organisée. 
"Pour chaque ressource, une section détaille au moins : 
* la description de la ressource
* les endpoints associés et les méthodes pour y accéder
* les éventuels paramètres disponibles
* un exemple de requête
* un exemple de réponse"
+ L'API respecte globalement les principes REST
+ Le groupe peut présenter un exemple fonctionnel de endpoint de l'API (par ex. avec curl).  Tous les étudiants peuvent en expliquer le fonctionnement.  
+ Le groupe utilise un outil adéquat dédié pour tester son API lors du développement

```
## 1. Choix de conception pour l'API

Pour l'api que nous avons décidé d'utiliser, nous partons sur de la connectivité entre Postgre et notre page web. Pour cela nous utilisons Express combiné avec NodeJS. 

## 2. Documentation de l'API

On utilise différentes manière notre API : 

1) La connexion à la base de données.

![image](https://github.com/user-attachments/assets/e01c75b8-ff16-4ccf-9967-b036efe3e150)

###Explications : 

1) On crée une constante pool qui est associé à une class Pool qui est une classe du module pg (nodes-postgre) et qui permet de gérer la connexion entre node et Postgre.

2) Dans la class Pool, on définit _user_ qui est le nom de l'utilisateur qui utilise postgre. postgres qui est un super-utilisateur au sein de postgre.

3) Ensuite, on définit _host_ qui nous informe que la base de donnée tourne en local sur la machine.

4) _database_, qui est le nom de la base de données qui est utilisé.

5) _password_, le mot de passe enregistré pour utiliser la base de données.

6)_port_, est le port sur lequel la base de données tourne.

Par la suite, nous utilisons aussi notre api pour récupérer des données dans Postgre comme sur cet exemple : 

![image](https://github.com/user-attachments/assets/052c078c-dd69-42fc-96f6-d5662fde5ce9)

###Explications : 

Dans cette requête get, on définit dans un premier temps la route get qui sera accessible via le _/reserv_ et on définit aussi la gestion des requêtes et réponse asynchrone avec la ligne *async (req, res)*. Ensuite, on a défini une constante qui nous permet de récupérer des données via des paramètres qui sont extraits d'une URL. Ensuite, dans cet exemple, nous effectuons une requête qui combine les tables Studios et avis. On applique aussi un filtre sur les studios avec le having pour avoir une moyenne entre noteMin et 5. Ensuite avec les paramètres contenant dans $ on évite les injections sql. On récupère la réponse avec le res.json(result.rows) qui nous renvoie les données aux formats JSON. Et pour finir, la gestion des erreurs avec le catch(err) dont un statut 500 s'il y a une erreur cotée serveur.

Pour terminer, on utilise aussi l'api pour post des données dans la base de données : 

![image](https://github.com/user-attachments/assets/6258b1d7-2362-41f1-b6c6-507d871460c1)

###Explication : 

Dans ce code, on définit une route post qui est accessible avec le _/reserve_ et qui gère toujours les requêtes et réponse asynchrones. Ensuite, on définit une constante afin de garder toutes les valeurs et de pouvoir les poster aux bons endroits. On fait donc une constante _query_ qui nous permet d'effectuer la requête sql _post_ vers la base de données. On définit ensuite des constantes pour générer un message dans le but de prévenir ce qui a été posté. Et pour finir, la gestion des erreurs avec le catch(err). 

## 3. Outils utilisés pour développer et tester l'API 