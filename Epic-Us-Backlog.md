# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs

_[La descriptions des différents types d'utilisateurs de l'application, par exemple :
]_
* Administrateur : Il est responsable de la gestion du site web. Il gère les studios présent sur le site ainsi que les propriétaires et les artistes. Il peut voir tout les statistiques concernant un studio dans sa zone géographique.

* Client connecté propriétaire de studio : Ils mettent leurs studios en location sur le site web. il doit pouvoir voir sur sa page une liste de(s) studio(s) qu'il met en location, les booking d'un studio à n'importe quel date ainsi que le chiffre d'affaire. Ils ont accès à la page myStudios pour voir les statistiques de leur(s) studio(s), ils ont aussi accès au addStudio pour ajouter un studio.

* Client connecté artiste : Ils louent des studios pour des sessions d'enregistrement. Ils doivent voir sur leur page personnel quel studio ils ont loués et à quel date. Ils ont accès aux pages rentStudio pour louer un studio, artist page personnel de l'artiste.

# 2. EPICs

_Chaque étudiant décrit ici un EPIC, avec les maquettes associées, pour bien comprendre globalement l'application. La liste des fonctionnalités ("User Stories) des Epic est listée. (Le détail n'est pas obligatoire dans un premier temps.)_

# EPIC 1 : Inscription et authentification multi-rôles avec vérification sécurisée

**Description :**  
Inscription sécurisée (vérification email/SMS, authentification à deux facteurs) avec création de profils dédiés pour artistes et propriétaires. Inclus un formulaire complet pour l’ajout et la gestion de studios.

**Fonctionnalités :**
- Inscription sécurisée avec vérification (email/SMS) et authentification à deux facteurs.
- Création de profils dédiés aux deux types d’utilisateurs avec des champs spécifiques.
- Pour les propriétaires : possibilité d’ajouter plusieurs studios via un formulaire complet (description, photos, équipements, disponibilités, tarifs, etc.).
- Pour les artistes : interface simplifiée pour rechercher, réserver et gérer leurs sessions.

---

# EPIC 2 : Recherche et réservation de studios avec filtres avancés et gestion dynamique des réservations

**Description :**  
Carte interactive et géolocalisation, filtres détaillés (prix, équipements, disponibilités, etc.), système de réservation intuitif avec confirmation immédiate, options de modification/annulation dans un délai défini, et gestion des studios favoris.

**Fonctionnalités :**
- Carte interactive avec géolocalisation et filtrage par critères (prix, équipements, disponibilités, etc.).
- Système de réservation intuitif avec confirmation immédiate et options de modification/annulation dans un délai préétabli.
- Fonction “Favoris” pour sauvegarder les studios préférés.
- Notifications et rappels automatiques pour toutes les étapes de la réservation.

---

# EPIC 3 : Gestion complète du profil artiste et historique interactif des réservations

**Description :**  
Personnalisation avancée du profil artiste (photo, bio, préférences), historique détaillé des réservations avec filtres, gestion et réponse aux avis, et intégration d’un système de messagerie interne.

**Fonctionnalités :**
- Modification et suppression du profil avec options de personnalisation (photo, bio, préférences).
- Historique détaillé des réservations avec filtres par date, statut et possibilité de réévaluer ou reprogrammer des sessions.
- Consultation et réponse aux avis, avec affichage clair des échanges et feedbacks.
- Intégration d’un système de messagerie pour faciliter la communication avec les propriétaires et le support.

---


# 3. User Stories

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté