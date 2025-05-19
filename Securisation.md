# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu
	
SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)
	
VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées
	
ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```
# 1. Analyse de la sécurité

## 1.1 Biens à protéger

Code source (frontend et backend)

Confidentialité : Le code source contient la logique métier et potentiellement des secrets hardcodés (bien que ce soit une mauvaise pratique). Sa divulgation pourrait permettre de trouver des failles de sécurité.
Intégrité : Une modification non autorisée du code pourrait introduire des vulnérabilités ou des backdoors.
Disponibilité : L'accès au code est nécessaire pour la maintenance et l'évolution de l'application.

Base de données (Postgres)

Confidentialité : Contient des données sensibles (informations personnelles des clients, mots de passe potentiellement, données de réservation).
Intégrité : Les données doivent rester fiables pour le bon fonctionnement de l'application de réservation.
Disponibilité : L'accès aux données est crucial pour le fonctionnement de l'application - sans base de données, impossible de gérer les réservations.

Serveur (VPS)

Confidentialité : Le serveur héberge l'ensemble de l'infrastructure et pourrait contenir des fichiers de configuration avec des informations sensibles (comme votre fichier .env).
Intégrité : Un système compromis pourrait exécuter des processus malveillants ou modifier le comportement de l'application.
Disponibilité : Le serveur doit être accessible pour que l'application fonctionne correctement.

Fichiers de configuration (.env, nginx.conf)

Confidentialité : Contiennent des informations sensibles comme les identifiants de base de données, clés API et autres secrets.
Intégrité : Une modification non autorisée pourrait rediriger le trafic vers des sites malveillants ou compromettre la sécurité.
Disponibilité : Nécessaires au bon fonctionnement du système.

Certificats SSL

Confidentialité : Les clés privées doivent rester secrètes.
Intégrité : Des certificats compromis pourraient permettre des attaques man-in-the-middle.
Disponibilité : Nécessaires pour la communication HTTPS sécurisée.

## 1.2 Risques

Risques Critiques

Exposition de secrets (.env)

Probabilité : Élevée
Impact : Critique
Risque : Critique


Accès non sécurisé à la base de données

Probabilité : Moyenne
Impact : Critique
Risque : Élevé

Risques Élevés

Pare-feu insuffisant

Probabilité : Moyenne
Impact : Élevé
Risque : Élevé

Faiblesse des secrets JWT

Probabilité : Moyenne
Impact : Élevé
Risque : Élevé

Risques Moyens

Attaques par injection (SQL, XSS)

Probabilité : Faible
Impact : Moyen
Risque : Moyen 

## 1.3 Contre-mesures

Fichiers sensibles

Restriction des permissions : chmod 600 .env 
Stockage sécurisé des secrets hors du dépôt Git

Base de données

Requêtes paramétrées (déjà implémenté)
Restriction des connexions par IP
Utilisateur DB avec privilèges limités

Serveur/Réseau

Configuration pare-feu: limiter aux ports essentiels (80, 443, 22)
Redirection HTTP→HTTPS (implémenté dans nginx.conf)
Certificats SSL/TLS (implémenté)

Application

Hachage bcrypt pour mots de passe (implémenté)
Secret JWT fort et aléatoire
Validation des entrées utilisateurs


Maintenance

Mises à jour régulières des dépendances
Suppression du code inutilisé

## 1.4 Suivi de la sécurisation

Surveillance des logs

Configuration de logs Nginx pour suivre les tentatives d'accès suspects
Analyse régulière des logs d'authentification (/var/log/auth.log)
Mise en place d'alertes pour les erreurs critiques

Monitoring

Utilisation d'un service de monitoring (ex: Uptime Robot) pour la disponibilité
Surveillance de l'utilisation des ressources (CPU, RAM, disque)
Alertes en cas d'activité anormale

Responsabilités

Administrateur système (vous) pour la maintenance serveur
Développeurs pour la sécurité du code source
Revues périodiques des permissions et configurations

Vérifications régulières

Audits de sécurité mensuels
Tests des sauvegardes
Vérification des mises à jour de sécurité

# 2. Sécurisation

Serveur

HTTPS obligatoire avec certificat Let's Encrypt (visible dans nginx.conf)
Utilisation de Docker pour isoler les services (visible dans compose.yml)
Pare-feu UFW activé pour limiter les connexions entrantes

Application

Authentification JWT avec expiration des tokens
Hachage des mots de passe avec bcrypt (10 rounds de salt)
Validation des entrées utilisateur côté client et serveur
Requêtes paramétrées pour éviter les injections SQL

Base de données

Accès via variables d'environnement (pas de credentials hardcodés)
Séparation des privilèges entre utilisateurs
Connexions sécurisées avec PostgreSQL

Configuration

Secrets stockés dans .env (à protéger davantage avec chmod 600)
Headers HTTP sécurisés dans Nginx
Configuration TLS optimisée (TLSv1.2/1.3 uniquement)

# 3. Validation de la sécurité

Nous avons utilisé _gitingest_ afin de récupérer notre fichier et demander à une ia où étaient nos failles. Elle nous à indiquer et nous avons corrigé celles-ci

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]













