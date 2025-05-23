
# Résumé coaching 6.b

```diff
ORGANISATION DU GROUPE [A COMPLETER CI-DESSOUS]
+ Le groupe présente sur le wiki la manière dont le groupe s'organise : planification des échanges et rencontres, déroulement et timing des réunions et séances de travail, outils de communication utilisés, …
+ Le groupe applique au quotidien l'organisation décrite dans le wiki
+ L'ambiance est bonne dans le groupe et chacun a l'occasion de s'exprimer et de s'investir.

WIKI ET COACHING [A VERIFIER]
+ Le wiki est correctement complété au fur et à mesure
+ Les coachings sont bien préparés à l'avance, pour rapidement présenter les points prioritaires du jour et poser les bonnes questions
+ Le fichier de suivi est bien complété par tous les membres du groupe avant chaque coaching
+ La bibliographie est bien présentée, présente des liens intéressants et montre que les étudiants se sont bien documentés. 
+ Les ressources sont directement référencées dans le texte lorsque cela fait sens. 
+ Le groupe n'attend pas : s'il a des questions techniques, il les pose d'abord directement sur le chat.

GIT [A VERIFIER]
+ Le groupe applique concrètement le workflow git prévu

GESTIONNAIRE DE TACHES [A COMPLETER CI-DESSOUS ET VERIFIER]
+ Les colonnes du gestionnaire de tâches sont appropriées (Backlog, todo, doing, to review, Done...)
+ Les tâches dans le gestionnaire sont appropriées et dans le bon état
+ Chacun s'assigne lui-même ses tâches et les place dans les bonnes colonnes.
+ Tout travail réalisé par un étudiant se trouve bien en tant que tâche dans le gestionnaire.
+ On peut facilement faire la différence entre les US et les tâches techniques ou autres.

TEMPS [A VERIFIER]
+ Pour ce projet il est possible de savoir combien de temps a été passé sur quelles parties du projet (backend, DB, API, frontend, test, analyse, + + + réunion, formation, rédaction, ...)
+ Il est possible de savoir combien de temps chaque membre a travaillé sur le projet.

OUTILS communication, développement, partage et autres [A COMPLETER CI-DESSOUS]
+ Le groupe présente les outils qu'il utilise pour communiquer, partager des fichiers, assurer les réunions, etc…
+ Le groupe présente les outils qu'il utilise pour développer
+ Le groupe présente éventuellement d'autres outils utilisés et présente leur utilisation

QUALITE DU CODE [A COMPLETER CI-DESSOUS]
+ Un linter est connu, utilisé et maitrisé
+ Une convention de codage a été définie et documentée sur le wiki
+ Le code respecte la convention de codage, le style est uniforme
+ Le code respecte les bonnes pratiques de programmation (nommage des variables, limitation du niveau d'imbrication, etc.)
+ Le code est adéquatement documenté, éventuellement selon la programmation par contrat (pré/post conditions)
+ Le code est lisible et facilement compréhensible par un développeur non impliqué dans le projet
+ Le groupe a mis en place des reviews de code systématiques et peut le démontrer
```

---

## 1. Organisation du groupe

Le groupe s’organise autour d’une réunion hebdomadaire fixe, planifiée juste après la séance de coaching avec le professeur, et qui se déroule en présentiel. C’est à ce moment-là que nous nous répartissons les tâches principales à réaliser pour la semaine suivante. En complément, des appels privés sont organisés ponctuellement via Discord pour discuter de points plus spécifiques ou vérifier ensemble certaines fonctionnalités.

L’avancement des tâches est suivi via l’outil GitHub Projects, que nous avons utilisé comme gestionnaire de tâches. Chaque membre disposait d’une ou plusieurs User Stories personnelles, et les tâches plus générales étaient réparties en fonction du temps disponible et des compétences de chacun.

---

## 2. Ambiance dans le groupe

L’ambiance dans le groupe a globalement été bonne tout au long du projet. Les échanges étaient fluides et chacun a eu l’occasion de s’exprimer et de contribuer selon ses disponibilités et compétences. Bien que la répartition initiale des tâches ait parfois dû être adaptée en cours de route, notamment lorsque certaines parties prévues n'ont pas pu être finalisées comme prévu, le groupe a su faire preuve de flexibilité pour assurer l’avancement du projet. Cette dynamique a permis de maintenir une bonne collaboration malgré quelques imprévus.

---

## 3. Outils utilisés

### 3.1 Gestionnaire de tâches

Nous avons utilisé GitHub Projects comme gestionnaire de tâches tout au long du projet. Chaque membre disposait de ses propres User Stories, et les tâches étaient classées dans les colonnes suivantes :  
**Backlog**, **Ready**, **In Progress**, **In Review**, **Done**, et **Archive**.

Les tâches étaient principalement définies juste après les séances de coaching hebdomadaires. Cela permettait de planifier efficacement la semaine. En fonction de leurs disponibilités et de leurs compétences, chacun choisissait les tâches qui lui convenaient le mieux, avec une certaine souplesse pour prendre en charge des éléments plus globaux ou urgents quand cela était nécessaire.

### 3.2 Gestionnaire de temps

Nous n’avons pas utilisé d’outil de time-tracking formel, mais une estimation du temps passé a été faite via le suivi des tâches dans GitHub Project. Chaque tâche était liée à une User Story, ce qui permettait de visualiser l’investissement de chaque membre en fonction de sa progression.

Nous avons aussi réparti les responsabilités selon les disponibilités et compétences de chacun, ce qui a permis de mieux équilibrer la charge de travail. L’organisation hebdomadaire après les coachings en présentiel a aidé à réajuster la planification si nécessaire.

### 3.3 Outils de communication et de partage

Pour communiquer, nous avons utilisé **Discord**, principalement via des messages écrits et des appels vocaux ponctuels pour régler certains points spécifiques ou faire des vérifications en direct.

Pour le partage de fichiers et le suivi global du projet, nous avons utilisé **GitHub**, qui centralisait à la fois le code, les issues, le tableau de bord de tâches (Projects) et l’historique des contributions de chacun.

### 3.4 Outils de développement

Les membres du groupe utilisaient différents environnements de développement selon leurs préférences : principalement **PyCharm** et **Visual Studio Code**. Aucun outil spécifique de linting ou de formatage automatique (comme Prettier ou ESLint) n’a été utilisé de manière systématique dans le groupe.

Le **backend** a été développé avec **Node.js** et une base de données **PostgreSQL**, tandis que le **frontend** a été conçu avec **React.js**.  
Le contrôle de version et le travail collaboratif étaient assurés via **Git** et **GitHub**, avec une organisation par branches et pull requests.

### 3.5 Autres outils

Aucun autre outil spécifique n’a été utilisé en dehors de ceux déjà mentionnés.  
L’accent a été mis sur la **simplicité et l’efficacité** : GitHub pour le code, la gestion des tâches et le suivi des versions, et Discord pour la communication rapide entre les membres.

---

## 4. Qualité du code

Nous avons suivi les conventions de codage par défaut proposées par nos environnements de développement (**VS Code** et **PyCharm**), ainsi que les linters intégrés.

Le code était ponctuellement commenté pour clarifier certaines parties importantes.  
Avant chaque push sur la branche principale, un autre membre du groupe testait systématiquement le code sur sa propre machine afin de valider son bon fonctionnement.  
Cette relecture informelle nous a permis de maintenir une certaine rigueur et de limiter les erreurs.
