# Résumé coaching 4 
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.

```
## 1. Explication et justification du git workflow utilisé

Au début, l’utilisation de Git fut plutôt chaotique : n’ayant aucune base au premier quadrimestre, nous avons adopté un certain nombre de mauvaises pratiques certaines qui auraient pu presque provoqué un malaise chez Monsieur Dubruille ! Heureusement, grâce à un cours particulier avec lui (auquel ont assisté Benjamin et Yann, qui ont ensuite transmis les bonnes pratiques au reste de l’équipe), nous avons pu mettre en place un workflow logique que nous allons expliquer ici :

### Structure des branches : 

* Une branche main, servant de point central et de branche de déploiement.
* Pour chaque nouvelle fonctionnalité, chaque membre de l’équipe créait sa propre branche dédiée (par exemple : filtrage, formulaire_reservation, etc.).

### Intégration : 

* Une fois une fonctionnalité développée, nous faisions une pull request vers main. Cela permettait de relire le code, de tester les changements et de détecter d’éventuels conflits avant la fusion.
* Il y a eu peu ou pas de branches dédiées aux correctifs : chaque correction était directement apportée sur la branche concernée (les branches de type feature).

### Gestions des conflits : 

* Pour éviter les conflits lors des merges, chaque membre mettait régulièrement à jour sa branche en intégrant les dernières modifications de main.
* Nous communiquions activement dès qu’un merge vers main était effectué, afin que les autres membres puissent tirer la dernière version et travailler avec une base à jour.
* En cas de conflit, nous travaillions ensemble pour les résoudre rapidement (sauf lorsque ces conflits étaient dus au non-respect des bonnes pratiques…).