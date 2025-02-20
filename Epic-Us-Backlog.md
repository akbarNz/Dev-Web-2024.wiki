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

# EPIC 1 : Inscription et authentification multi-rôles avec vérification sécurisée (par Akbar Nzeyimana)

**Description :**  
Inscription sécurisée (vérification email/SMS, authentification à deux facteurs) avec création de profils dédiés pour artistes et propriétaires. Inclus un formulaire complet pour l’ajout et la gestion de studios.

**Fonctionnalités :**
- Inscription sécurisée avec vérification (email/SMS) et authentification à deux facteurs.
- Création de profils dédiés aux deux types d’utilisateurs avec des champs spécifiques.
- Pour les propriétaires : possibilité d’ajouter plusieurs studios via un formulaire complet (description, photos, équipements, disponibilités, tarifs, etc.).
- Pour les artistes : interface simplifiée pour rechercher, réserver et gérer leurs sessions.

---

# EPIC 2 : Recherche et réservation de studios avec filtres avancés et gestion dynamique des réservations (par Akbar Nzeyimana)

**Description :**  
Carte interactive et géolocalisation, filtres détaillés (prix, équipements, disponibilités, etc.), système de réservation intuitif avec confirmation immédiate, options de modification/annulation dans un délai défini, et gestion des studios favoris.

**Fonctionnalités :**
- Carte interactive avec géolocalisation et filtrage par critères (prix, équipements, disponibilités, etc.).
- Système de réservation intuitif avec confirmation immédiate et options de modification/annulation dans un délai préétabli.
- Fonction “Favoris” pour sauvegarder les studios préférés.
- Notifications et rappels automatiques pour toutes les étapes de la réservation.

---

# EPIC 3 : Gestion complète du profil artiste et historique interactif des réservations (par Yann Vandermeulen)

**Description :**  
Personnalisation avancée du profil artiste (photo, bio, préférences), historique détaillé des réservations avec filtres, gestion et réponse aux avis, et intégration d’un système de messagerie interne.

**Fonctionnalités :**
- Modification et suppression du profil avec options de personnalisation (photo, bio, préférences).
- Historique détaillé des réservations avec filtres par date, statut et possibilité de réévaluer ou reprogrammer des sessions.
- Consultation et réponse aux avis, avec affichage clair des échanges et feedbacks.
- Intégration d’un système de messagerie pour faciliter la communication avec les propriétaires et le support.

---

# EPIC 4 : Gestion du profil propriétaire avec tableaux de bord avancés et outils de communication

**Description :**  
Mise à jour facile des informations du profil et des studios, tableau de bord analytique interactif (chiffre d’affaires, taux d’occupation, etc.), historique des réservations et gestion des avis avec outils de communication intégrés.

**Fonctionnalités :**
- Modification et gestion complète des informations du profil et des studios avec mises à jour rapides.
- Tableau de bord analytique interactif affichant des données clés (chiffre d’affaires, taux d’occupation, périodes de haute demande) et permettant l’export de rapports.
- Gestion des réservations avec historique détaillé et options de modification/annulation.
- Réponses aux avis et gestion des commentaires via une interface dédiée.
- Système de messagerie sécurisé pour échanger directement avec les artistes.

---

# EPIC 5 : Interface d’administration complète pour la gestion et la modération de la plateforme (Par Simon Dierickx)

**Description :**  
Tableau de bord centralisé pour la validation et modération des studios, automatisation des vérifications (checklist, algorithmes), gestion des demandes de suppression/modification et communication interne avec les propriétaires.

**Fonctionnalités :**
- Tableau de bord centralisé pour la validation des studios avec outils d’automatisation (checklist, algorithmes) pour garantir la qualité.
- Gestion des demandes de suppression/modification des studios avec système de notifications pour les administrateurs et propriétaires.
- Outils de modération des contenus (avis, photos, descriptions) et reporting des abus ou signalements.
- Interface de communication interne pour échanger avec les propriétaires concernant les décisions administratives.

---

# EPIC 7 : Système de Notifications et Alertes en Temps Réel (Par Simon Dierickx)

**Description :**  
Mise en place d’un système de notifications personnalisées pour informer les utilisateurs des mises à jour importantes, rappels de sessions et changements de réservation.

**Fonctionnalités :**
- Notifications par email, SMS ou push (sur mobile).
- Alertes personnalisables pour les propriétaires (nouvelles réservations, modifications) et les artistes (rappels de session, confirmations).
- Interface de gestion des préférences de notifications pour chaque utilisateur.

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

## **EPIC 1 : Inscription et authentification multi-rôles avec vérification sécurisée**

### **User Story 1.1 : Inscription classique avec sélection de rôle** (par Akbar Nzeyimana) 
**En tant qu'utilisateur** (artiste ou propriétaire), **je veux pouvoir m'inscrire en remplissant un formulaire qui me permet de sélectionner mon rôle et de fournir mes informations de base**, afin de créer mon compte sur la plateforme.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je saisis toutes les informations requises (nom, email valide, mot de passe conforme, sélection de rôle)  
  *Lorsque* je soumets le formulaire d'inscription  
  *Alors* je reçois un message indiquant que mon inscription est en attente de vérification par email/SMS.

- **Scénario 2 (Échec)** :  
  *Étant donné* que je laisse un champ obligatoire vide ou saisis une adresse email invalide  
  *Lorsque* je tente de soumettre le formulaire  
  *Alors* un message d'erreur s'affiche m'indiquant de corriger les informations et l'inscription n'est pas acceptée.

---

### **User Story 1.2 : Vérification par email/SMS**  (par Akbar Nzeyimana)
**En tant qu'utilisateur inscrit**, **je veux recevoir un code de vérification par email ou SMS et le saisir dans la plateforme**, afin de confirmer mon identité et activer mon compte.

- **Scénario 1 (Succès)** :  
  *Étant donné* que j'ai fourni une adresse email/SMS valide lors de l'inscription  
  *Lorsque* je reçois le code et que je le saisis correctement dans le champ dédié  
  *Alors* mon compte est activé et je suis redirigé vers mon tableau de bord.

- **Scénario 2 (Échec)** :  
  *Étant donné* que je saisis un code incorrect ou expiré  
  *Lorsque* je tente de valider mon compte  
  *Alors* un message d'erreur m'informe que le code est invalide et me propose de renvoyer un nouveau code.

---

### **User Story 1.3 : Authentification à deux facteurs lors de la connexion**  (par Akbar Nzeyimana)
**En tant qu'utilisateur**, **je veux pouvoir me connecter avec mon identifiant et mot de passe, suivi de la saisie d'un code d'authentification à deux facteurs**, afin de renforcer la sécurité de mon compte.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je saisis mon identifiant et mon mot de passe corrects  
  *Lorsque* je reçois et saisis le code d'authentification envoyé sur mon appareil  
  *Alors* je suis connecté et redirigé vers ma page d'accueil.

- **Scénario 2 (Échec)** :  
  *Étant donné* que je saisis un mot de passe ou un code d'authentification incorrect  
  *Lorsque* je tente de me connecter  
  *Alors* un message d'erreur m'informe que les informations sont erronées et la connexion est refusée.

---

### **User Story 1.4 : Inscription via réseaux sociaux** (par Akbar Nzeyimana)  
**En tant qu'utilisateur**, **je veux pouvoir m'inscrire et me connecter via mes comptes Google ou Facebook**, afin de simplifier le processus d'inscription.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je clique sur le bouton de connexion via Google/Facebook  
  *Lorsque* l'authentification via le réseau social est validée  
  *Alors* mon compte est créé (ou connecté) automatiquement et je suis redirigé vers mon tableau de bord.

- **Scénario 2 (Échec)** :  
  *Étant donné* que l'authentification via le réseau social échoue (problème de token ou compte non autorisé)  
  *Lorsque* je tente de me connecter via Google/Facebook  
  *Alors* un message d'erreur s'affiche m'informant que l'authentification a échoué et je reste sur la page de connexion.

---

## **EPIC 2 : Recherche et réservation de studios avec filtres avancés et gestion dynamique des réservations**

### **User Story 2.1 : Recherche de studios par localisation sur carte interactive**  (par Akbar Nzeyimana)
**En tant qu'artiste**, **je veux rechercher des studios par ville ou via une carte interactive qui utilise la géolocalisation**, afin de visualiser les studios disponibles autour de moi.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je saisis le nom d'une ville ou que j'autorise l'accès à ma géolocalisation  
  *Lorsque* je lance la recherche  
  *Alors* une carte s'affiche avec des marqueurs indiquant les studios disponibles dans la zone recherchée.

- **Scénario 2 (Échec)** :  
  *Étant donné* que j'entre une ville inexistante ou que l'accès à la géolocalisation est refusé  
  *Lorsque* je lance la recherche  
  *Alors* un message d'erreur ou une notification indique qu'aucun studio n'est trouvé ou que la permission est nécessaire.

---

### **User Story 2.2 : Filtrage avancé des studios**  (par Akbar Nzeyimana)
**En tant qu'artiste**, **je veux pouvoir filtrer les résultats de recherche par prix, équipements, disponibilité, et avis**, afin d'affiner ma recherche du studio idéal.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je définis des filtres (par exemple, prix maximum, type d'équipement requis)  
  *Lorsque* je lance la recherche  
  *Alors* les résultats affichés correspondent précisément aux critères définis.

- **Scénario 2 (Échec)** :  
  *Étant donné* que je sélectionne des filtres contradictoires (par exemple, un prix trop bas associé à des équipements haut de gamme)  
  *Lorsque* je lance la recherche  
  *Alors* un message m'indique qu'aucun studio ne correspond à ces critères ou que les filtres doivent être ajustés.

---

### **User Story 2.3 : Réservation d'un studio**  (par Akbar Nzeyimana)
**En tant qu'artiste**, **je veux pouvoir réserver un studio en fournissant les informations nécessaires et en validant ma réservation via un système sécurisé**, afin de confirmer ma session d'enregistrement.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je sélectionne un studio et sa disponibilité correspond à mes besoins  
  *Lorsque* je remplis le formulaire de réservation et confirme le paiement  
  *Alors* ma réservation est confirmée et je reçois une notification de confirmation.

- **Scénario 2 (Échec)** :  
  *Étant donné* que le studio devient indisponible ou que les informations de paiement sont incorrectes  
  *Lorsque* je tente de finaliser la réservation  
  *Alors* un message d'erreur s'affiche m'informant du problème et la réservation n'est pas enregistrée.

---

### **User Story 2.4 : Modification de réservation dans un délai défini**  (par Akbar Nzeyimana)
**En tant qu'artiste**, **je veux pouvoir modifier ma réservation (par exemple, changer l'heure ou la date) dans l'heure qui suit la confirmation**, afin d'ajuster mes plans en cas de besoin.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je suis dans la fenêtre de modification (moins d'une heure après réservation)  
  *Lorsque* je modifie les détails de ma réservation et que je confirme les changements  
  *Alors* les modifications sont enregistrées et je reçois une notification de mise à jour.

- **Scénario 2 (Échec)** :  
  *Étant donné* que j'essaie de modifier ma réservation après l'expiration du délai d'une heure  
  *Lorsque* je tente de soumettre les modifications  
  *Alors* un message d'erreur m'informe que le délai de modification est dépassé et les changements ne sont pas acceptés.

---

### **User Story 2.5 : Sauvegarde de studios en favoris**  (par Akbar Nzeyimana)
**En tant qu'artiste**, **je veux pouvoir ajouter des studios à mes favoris**, afin de les retrouver rapidement lors de futures recherches.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je clique sur l'icône "favori" d'un studio  
  *Lorsque* l'action est exécutée  
  *Alors* le studio est ajouté à ma liste de favoris et accessible depuis mon profil.

- **Scénario 2 (Échec)** :  
  *Étant donné* qu'il y a une défaillance du serveur ou un problème de synchronisation  
  *Lorsque* je clique sur l'icône "favori"  
  *Alors* un message d'erreur m'informe que l'action n'a pas pu être réalisée et le studio n'est pas sauvegardé.

---

## **EPIC 3 : Gestion complète du profil artiste et historique interactif des réservations**

### **User Story 3.1 : Modification du profil artiste**  (par Yann Vandermeulen)
**En tant qu'artiste**, **je veux pouvoir modifier mon profil (photo, biographie, préférences musicales)**, afin de tenir mes informations personnelles à jour.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je mets à jour mon profil avec des informations valides (format de photo correct, bio renseignée)  
  *Lorsque* je sauvegarde les modifications  
  *Alors* mon profil est mis à jour et les changements sont affichés immédiatement.

- **Scénario 2 (Échec)** :  
  *Étant donné* que je saisis un format de photo non supporté ou laisse un champ obligatoire vide  
  *Lorsque* je tente de sauvegarder mon profil  
  *Alors* un message d'erreur s'affiche et les modifications ne sont pas enregistrées.

---

### **User Story 3.2 : Consultation de l'historique des réservations**  (par Yann Vandermeulen)
**En tant qu'artiste**, **je veux consulter un historique détaillé de mes réservations (filtrable par date et statut)**, afin de suivre mes sessions passées et à venir.

- **Scénario 1 (Succès)** :  
  *Étant donné* que j'accède à la section "Historique" de mon profil  
  *Lorsque* je sélectionne une période ou un statut (terminé, à venir, annulé)  
  *Alors* la liste des réservations correspondantes est affichée correctement.

- **Scénario 2 (Échec)** :  
  *Étant donné* que le système rencontre un problème de chargement ou que le filtrage échoue  
  *Lorsque* j'essaie d'accéder à mon historique  
  *Alors* un message d'erreur est affiché et l'historique n'est pas disponible.

---

### **User Story 3.3 : Publication et consultation d'avis sur un studio**  (par Yann Vandermeulen)
**En tant qu'artiste**, **je veux pouvoir laisser un avis sur un studio et consulter les réponses des propriétaires**, afin de partager mon expérience et d'obtenir des retours.

- **Scénario 1 (Succès)** :  
  *Étant donné* que j'ai terminé une session dans un studio  
  *Lorsque* je rédige et poste mon avis  
  *Alors* mon avis est publié et visible sur la page du studio, avec la possibilité pour le propriétaire d’y répondre.

- **Scénario 2 (Échec)** :  
  *Étant donné* que je tente de publier un avis vide ou avec des caractères non autorisés  
  *Lorsque* je clique sur "Envoyer"  
  *Alors* un message d'erreur m'indique que l'avis n'est pas valide et il n'est pas publié.

---

### **User Story 3.4 : Utilisation de la messagerie interne**  (par Yann Vandermeulen)
**En tant qu'artiste**, **je veux pouvoir envoyer et recevoir des messages via la messagerie intégrée**, afin de communiquer facilement avec les propriétaires ou le support.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je rédige un message dans la messagerie interne  
  *Lorsque* je clique sur "Envoyer"  
  *Alors* le message est envoyé, sauvegardé dans l'historique et le destinataire le reçoit instantanément.

- **Scénario 2 (Échec)** :  
  *Étant donné* que je tente d'envoyer un message vide ou en cas de défaillance réseau  
  *Lorsque* j'appuie sur "Envoyer"  
  *Alors* un message d'erreur s'affiche et le message n'est pas transmis.

---

## **EPIC 5 : Interface d’administration complète pour la gestion et la modération de la plateforme**

### **User Story 5.1 : Accès au tableau de bord centralisé de l'administration**  
**En tant qu'administrateur**, **je veux accéder à un tableau de bord centralisé listant toutes les demandes de validation de studios et autres actions à traiter**, afin de gérer efficacement la plateforme.

- **Scénario 1 (Succès)** :  
  *Étant donné* que je me connecte en tant qu'administrateur  
  *Lorsque* j'accède au tableau de bord  
  *Alors* toutes les demandes en attente (inscriptions de studios, signalements, etc.) s'affichent clairement.

- **Scénario 2 (Échec)** :  
  *Étant donné* qu'un problème technique empêche le chargement du tableau de bord  
  *Lorsque* j'essaie d'accéder à cette page  
  *Alors* un message d'erreur s'affiche et l'accès au tableau de bord est temporairement indisponible.

---

### **User Story 5.2 : Validation ou rejet des inscriptions de studios**  
**En tant qu'administrateur**, **je veux pouvoir examiner les détails d'une demande d'inscription d'un studio et la valider ou la rejeter en fonction des critères de qualité**, afin de garantir une offre fiable sur la plateforme.

- **Scénario 1 (Succès)** :  
  *Étant donné* qu'un studio soumet une demande avec toutes les informations requises  
  *Lorsque* je vérifie et valide la demande  
  *Alors* le studio est approuvé et mis en ligne, et le propriétaire reçoit une notification de validation.

- **Scénario 2 (Échec)** :  
  *Étant donné* qu'un studio ne respecte pas certains critères (ex : absence de photos, description insuffisante)  
  *Lorsque* j'examine la demande  
  *Alors* je la rejette et un message explicatif est envoyé au propriétaire.

---

### **User Story 5.3 : Gestion des demandes de suppression/modification des studios**  
**En tant qu'administrateur**, **je veux pouvoir traiter les demandes de suppression ou modification d'un studio faites par les propriétaires**, afin de maintenir la qualité et l'exactitude des informations sur la plateforme.

- **Scénario 1 (Succès)** :  
  *Étant donné* qu'un propriétaire soumet une demande de suppression/modification  
  *Lorsque* j'examine et approuve la demande  
  *Alors* le changement est effectué et le propriétaire est notifié.

- **Scénario 2 (Échec)** :  
  *Étant donné* que la demande comporte des informations insuffisantes ou qu'une erreur système survient  
  *Lorsque* j'essaie de la traiter  
  *Alors* un message d'erreur est généré et la demande reste en attente de clarification.

---

### **User Story 5.4 : Outils de modération des contenus**  
**En tant qu'administrateur**, **je veux pouvoir modérer les avis, photos et descriptions publiés sur la plateforme**, afin de garantir qu'ils respectent les standards de qualité.

- **Scénario 1 (Succès)** :  
  *Étant donné* qu'un contenu signalé apparaît dans la liste de modération  
  *Lorsque* je le valide ou le supprime  
  *Alors* le contenu est mis à jour (approuvé ou retiré) et l'action est enregistrée dans le journal des modérations.

- **Scénario 2 (Échec)** :  
  *Étant donné* qu'une erreur survient lors de la tentative de modération (ex : problème de connexion)  
  *Lorsque* j'essaie de traiter le contenu  
  *Alors* un message d'erreur s'affiche et l'action de modération n'est pas enregistrée.

---

## **EPIC 7 : Système de notifications et alertes en temps réel**

### **User Story 7.1 : Réception de notifications en temps réel pour les actions importantes**  
**En tant qu'utilisateur** (artiste ou propriétaire), **je veux recevoir des notifications (par email, SMS ou push) dès qu'une action importante (réservation, modification, réponse à un avis) est réalisée**, afin de rester informé en temps réel.

- **Scénario 1 (Succès)** :  
  *Étant donné* qu'une action (par exemple, une réservation confirmée) est effectuée  
  *Lorsque* l'action est finalisée  
  *Alors* une notification est envoyée immédiatement sur mon appareil selon mes préférences.

- **Scénario 2 (Échec)** :  
  *Étant donné* qu'une défaillance technique empêche l'envoi de notifications  
  *Lorsque* une action est réalisée  
  *Alors* aucune notification n'est reçue et un log d'erreur est généré pour le support technique.

---

### **User Story 7.2 : Configuration des préférences de notifications**  
**En tant qu'utilisateur**, **je veux pouvoir configurer mes préférences de notifications (choix du canal, fréquence, type d'alertes)**, afin d'avoir un contrôle personnalisé sur les informations reçues.

- **Scénario 1 (Succès)** :  
  *Étant donné* que j'accède aux paramètres de notifications dans mon profil  
  *Lorsque* je modifie mes préférences et que je sauvegarde  
  *Alors* les notifications futures suivent ces nouveaux paramètres.

- **Scénario 2 (Échec)** :  
  *Étant donné* qu'une erreur système survient lors de la sauvegarde des préférences  
  *Lorsque* je tente de mettre à jour mes réglages  
  *Alors* un message d'erreur m'informe que les modifications n'ont pas pu être enregistrées.

---

### **User Story 7.3 : Alertes administratives pour incidents critiques**  
**En tant qu'administrateur**, **je veux recevoir des alertes en cas d'échec de processus critiques (paiement échoué, problème de messagerie)**, afin d'intervenir rapidement.

- **Scénario 1 (Succès)** :  
  *Étant donné* qu'un incident critique survient (ex : paiement refusé)  
  *Lorsque* le système détecte l'incident  
  *Alors* une alerte est immédiatement envoyée à mon interface d'administration et par email.

- **Scénario 2 (Échec)** :  
  *Étant donné* qu'un problème technique empêche l'envoi des alertes  
  *Lorsque* l'incident survient  
  *Alors* l'alerte n'est pas transmise et un rapport d'erreur est généré pour analyse ultérieure.

---

Voici un tableau récapitulatif des User Stories (US) classées par priorité, de la plus haute (000) à la moins haute (031) :

| Numéro de l'EPIC | Numéro de la US | Titre de la US                                                                              | Priorité |
|------------------|-----------------|---------------------------------------------------------------------------------------------|----------|
| EPIC 1           | US 1.1        | Inscription classique avec sélection de rôle                                               | 000      |
| EPIC 1           | US 1.2        | Vérification par email/SMS                                                                  | 001      |
| EPIC 1           | US 1.3        | Authentification à deux facteurs lors de la connexion                                       | 002      |
| EPIC 1           | US 1.4        | Inscription via réseaux sociaux                                                             | 003      |
| EPIC 2           | US 2.1        | Recherche de studios par localisation sur carte interactive                                 | 004      |
| EPIC 2           | US 2.2        | Filtrage avancé des studios                                                                   | 005      |
| EPIC 2           | US 2.3        | Réservation d'un studio                                                                       | 006      |
| EPIC 2           | US 2.4        | Modification de réservation dans un délai défini                                              | 007      |
| EPIC 2           | US 2.5        | Sauvegarde de studios en favoris                                                              | 008      |
| EPIC 6           | US 6.1        | Paiement sécurisé pour réservation                                                            | 009      |
| EPIC 6           | US 6.2        | Calcul automatique des commissions                                                          | 010      |
| EPIC 6           | US 6.3        | Consultation de l'historique des transactions                                                 | 011      |
| EPIC 3           | US 3.1        | Modification du profil artiste                                                                | 012      |
| EPIC 3           | US 3.2        | Consultation de l'historique des réservations                                                 | 013      |
| EPIC 3           | US 3.3        | Publication et consultation d'avis sur un studio                                              | 014      |
| EPIC 3           | US 3.4        | Utilisation de la messagerie interne                                                          | 015      |
| EPIC 4           | US 4.1        | Modification des informations du studio                                                       | 016      |
| EPIC 4           | US 4.2        | Consultation du tableau de bord analytique                                                    | 017      |
| EPIC 4           | US 4.3        | Consultation de l'historique des réservations du studio                                         | 018      |
| EPIC 4           | US 4.4        | Répondre aux avis des artistes                                                                | 019      |
| EPIC 4           | US 4.5        | Communication via messagerie interne pour le propriétaire                                     | 020      |
| EPIC 8           | US 8.1        | Envoi de messages via la messagerie instantanée                                               | 021      |
| EPIC 8           | US 8.2        | Consultation de l'historique des conversations                                                 | 022      |
| EPIC 8           | US 8.3        | Création d'un ticket de support                                                               | 023      |
| EPIC 8           | US 8.4        | Interaction avec le chatbot/FAQ                                                               | 024      |
| EPIC 7           | US 7.1        | Réception de notifications en temps réel pour les actions importantes                         | 025      |
| EPIC 7           | US 7.2        | Configuration des préférences de notifications                                                | 026      |
| EPIC 7           | US 7.3        | Alertes administratives pour incidents critiques                                              | 027      |
| EPIC 5           | US 5.1        | Accès au tableau de bord centralisé de l'administration                                        | 028      |
| EPIC 5           | US 5.2        | Validation ou rejet des inscriptions de studios                                               | 029      |
| EPIC 5           | US 5.3        | Gestion des demandes de suppression/modification des studios                                  | 030      |
| EPIC 5           | US 5.4        | Outils de modération des contenus                                                              | 031      |
