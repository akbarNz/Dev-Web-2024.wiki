# Résumé coaching 8
```diff
PAR GROUPE
+ Le groupe présente bien, sur le wiki, la stratégie de testing mise en place : Quels tests (unitaire, intégration, API, end2end, …) et pourquoi?  
+ Tous les étudiants comprennent les différences entre les types de tests utilisés

+ Les étudiants ont mis en place au moins des tests unitaires
+ Les étudiants indiquent s'ils ont mis d'autres types de tests en place : tests d'intégration, d'API, End2End et montre des exempes
+ Sur le wiki, le groupe présente le choix de l'outil pour chaque type de tests
+ Le groupe indique ce qu'ils ont utilisé comme DB pour leurs tests (autre que production?)

```

```diff
INDIVIDUEL
+ Chaque étudiant a mis des tests unitaires en oeuvre pour son US personnelle (ou une autre au besoin, en concertation avec le coach).   
+ Chaque étudiant a écrit sur le wiki un bilan des tests qu'il a réalisés, sur base d'un rapport de testing et de son interprétation, avec le code coverage.
+ Chaque étudiant a réfléchi aux valeurs d'input à utiliser pour les tests, et présente cette analyse dans la page "Tests" du wiki, notamment en fournissant un tableau valeurs d'input/résultat attendu
+ Les tests sont intéressants, couvrent bien l'US et passent.  L'étudiant est capable de les expliquer. 
```

# 1. Présentation globale des tests

[Méthodologie globale, liste des types de test (unitaire, intégration, ...), et pour chacun, quelle technologie de test a été utilisée + justification]

# 2. Tests effectués
## 2.1 Tests unitaires : Outils et Bilan
Pour faire nos tests unitaires, nous utilisons la librairie React Testing Library combinée avec Jest pour l'exécution et la couverture des tests.

- Outil de test : Jest + React Testing Library
- Nombre de tests : 88 tests unitaires (répartis sur les fichiers principaux de composants, voir ci-dessous)
- Code coverage : 75% 
- Méthodologie pour le choix des valeurs d'input :
- Nous avons simulé des entrées utilisateur réalistes (ex : emails, numéros de téléphone, noms, etc.)
- Nous avons testé les cas limites (inputs vides, mauvais formats, etc.)
- Nous avons mocké les appels API pour contrôler les réponses et tester les comportements en cas de succès ou d’erreur.
### Tableaux input/output utilisés :

Pour chaque composant, nous avons défini des objets de test représentant les données attendues en entrée et les résultats attendus en sortie (ex : pour Favoris, une liste de studios favoris simulée).
Les tests vérifient que les composants réagissent correctement à ces données (affichage, messages d’erreur, interactions).

### Couverture des tests concernés :

Les tests couvrent les principaux composants React : Favoris, ModifProfil, SnackBar, FormulaireReservation, FormulaireEnregiStudio, Filtrage, etc.
Les tests vérifient l’affichage, les interactions utilisateur, la gestion des erreurs, et les appels API.
Lien vers le code des tests :
[Favoris.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/Favoris.test.js);
[ModifProfil.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/ModifProfil.test.js);
[SnackBar.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/SnackBar.test.js);
[FormulaireReservation.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/FormulaireReservation.test.js);
[FormulaireEnregiStudio.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/FormulaireEnregiStudio.test.js);
[Filtrage.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/Filtrage.test.js);
[App.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/App.test.js);
Responsable : Les tests ont été mis en place par l’équipe de développement, principalement par Yann V. (ou à compléter selon le nom de l’étudiant responsable).

## 2.2 Tests d'intégration et Tests d'API : Outils et Bilan

Pour les tests d’intégration, nous avons utilisé également Jest et React Testing Library pour simuler des scénarios complets impliquant plusieurs composants et la communication avec l’API (mockée).

- Outil de test : Jest + React Testing Library
- Nombre de tests : Environ 30 tests d’intégration (inclus dans les fichiers ci-dessus)
- Code coverage : Inclus dans la couverture globale (75%)
- Méthodologie :
- Simulation de scénarios utilisateur (ex : soumission de formulaires, suppression de favoris, navigation entre composants)
- Mock des réponses API pour tester les comportements en cas de succès ou d’échec
Lien vers le code des tests : mêmes fichiers que ci-dessus

## 2.3 Tests end-to-end : Bilan

Pour les tests end-to-end, nous n’avons pas mis en place de solution type Cypress ou Playwright, mais les tests d’intégration couvrent la majorité des parcours critiques utilisateur.

## 3. Rapport de test et interprétation

Les tests couvrent la majorité des fonctionnalités critiques de l’application (gestion des profils, favoris, réservations, filtres, notifications).
Le code coverage élevé (>75%) garantit que la plupart des cas d’usage et des erreurs potentielles sont gérés.
Les tests automatisés nous ont permis de détecter et corriger rapidement des bugs lors du développement, et facilitent la maintenance du projet.

# 4. Tests individuels (a priori pour US personnelles)

## 4.1 Dierickx Simon

J'ai testé différents fichiers tels que : 
- FormulaireEnregiStudio.test.js
- FormulaireReservation.test.js 

**FormulaireEnregiStudio.test.js** 
J'ai effectué 15 tests pour ce fichier : 

- Authentification et autorisation : Vérification des différents types d'utilisateurs (JWT, legacy, non-connectés)
- Rendu conditionnel : Affichage correct selon l'état d'authentification
- Manipulation du formulaire : Saisie et validation des champs
- Intégration API : Soumission des données et gestion des erreurs
- Gestion des états : Chargement des villes, formatage des données
- Logique métier : Conversion des types, formatage des équipements

**FormulaireReservation.test.js** 
J'ai effectué 9 tests pour ce fichier : 

- Contrôle d'accès : Restriction aux utilisateurs artistes
- États de chargement : Spinners et feedback utilisateur
- Workflow complet : De la sélection à la réservation
- Gestion d'erreurs : Scénarios d'échec et recovery
- UX/UI : Désactivation des boutons, réinitialisation

Pour la vue d'ensemble, j'ai réalisé 21 tests sur 2 fichiers 

| Test Input/Action                  | Trigger                            | Output Attendu                              | Assertion                                                                 |
|-----------------------------------|------------------------------------|---------------------------------------------|---------------------------------------------------------------------------|
| Utilisateur non connecté          | `localStorage: null`               | Rendu composant avec message d'erreur       | `expect(screen.getByText('Accès non autorisé'))`                          |
| Utilisateur JWT valide            | `token: 'fake-token', authUser: {type: 'proprio'}` | Formulaire studio affiché        | `expect(screen.getByText('Enregistrer un studio'))`                      |
| Saisie nom studio                 | `nomInput présent` + `fireEvent.change(nomInput, {value: 'Studio Test'})` | State mis à jour | `expect(mockSetEnregistrement).toHaveBeenCalled()`                       |
| Soumission formulaire complet     | `Tous champs remplis` + `fireEvent.click(submitButton)` | API appelée                       | `expect(global.fetch).toHaveBeenCalledWith('/api/studio/enregistrer')`  |
| Erreur API soumission            | `Mock API erreur` + `fireEvent.click(submitButton)` | Pas de redirection                | `expect(mockOnBack).not.toHaveBeenCalled()`                              |
| Formatage équipements             | `equipement: ' Micro , Casque '` + `Soumission formulaire` | Tableau nettoyé                 | `expect(body).toContain('"equipements":["Micro","Casque"]')`             |
| Chargement initial réservation    | `isLoading: true`                  | Rendu composant avec spinner                | `expect(screen.getByTestId('loading-spinner'))`                          |
| Soumission réservation            | `Réservation complète` + `fireEvent.click(submitButton)` | 2 appels API (Firebase + DB)     | `expect(global.fetch).toHaveBeenCalledTimes(3)`                          |
| Bouton désactivé pendant soumission | `Soumission en cours` + `Clic pendant fetch` | Bouton grisé                    | `expect(submitButton).toBeDisabled()`                                    |
| Réinitialisation après succès     | `Soumission réussie` + `Réponse API positive` | Formulaires vides              | `setReservation appelé avec valeurs par défaut`                          |


## 4.2 Yann Vandermeulen

Pour la page de modification de profil [ModifProfil.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/ModifProfil.js), j'ai mis en place une série complète de tests unitaires et d'intégration avec React Testing Library et Jest.
J'ai cherché à couvrir à la fois les cas d'usage principaux (chargement, édition, soumission du formulaire) et les cas d'erreur (échec de requête, absence d'utilisateur, erreurs d'upload Cloudinary).

Ce qui est testé : 
- Chargement du profil pour différents types d'utilisateurs (client/artiste, proprio/propriétaire, legacy/JWT).
- Affichage conditionnel selon la présence ou non d'une photo de profil.
- Modification des champs (nom, email, téléphone) et gestion du format du numéro.
- Upload et suppression d'image avec Cloudinary (mock).
- Soumission du formulaire (succès et erreurs).
- Gestion des erreurs réseau (fetch, upload).
- Comportement UI (bouton retour, loading, notifications).
- Compatibilité legacy/JWT (utilisateurs connectés ou non).
- Ajout et suppression des listeners d'événements.
- Lien vers le code de test produit

Nombre de tests réalisés
21 tests ont été réalisés dans [ModifProfil.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/ModifProfil.test.js) couvrant tous les comportements principaux du composant.

Tableau de valeurs input/output (exemples)
| Cas testé                                 | Input (état initial / action)                                  | Output attendu (résultat)                                      |
|------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------|
| Chargement sans utilisateur              | localStorage vide                                              | Affichage "Chargement du profil..."                            |
| Chargement utilisateur proprio           | localStorage: `{id: 456, type: 'proprietaire'}`               | Affichage "Modifier mon profil (Propriétaire)"                |
| Modification du nom                      | Saisie "Updated Name"                                          | Champ nom mis à jour                                           |
| Upload d'une nouvelle photo              | Fichier image sélectionné                                      | Aperçu affiché, appel `Axios.post`                             |
| Soumission formulaire succès             | Click "Enregistrer" avec données valides                       | Snackbar succès, `fetch PUT` appelé                            |
| Erreur lors de l'upload Cloudinary       | `Axios.post` échoue                                            | Snackbar erreur affiché                                        |
| Suppression ancienne image Cloudinary    | Nouvelle image uploadée, ancienne présente                     | `fetch POST /api/cloudinary/delete` appelé                     |
| Formatage numéro sans "+"                | `numéro_telephone: "32123456789"`                             | Champ affiché: "+32123456789"                                  |
| Bouton retour                            | Click sur "Retour"                                             | Fonction `onBack` appelée                                      |


## 4.3 Benjamin Wera

Pour la partie de filtrage [Filtrage.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/Filtrage.js), j’ai mis en place une série complète de tests unitaires et d’intégration avec React Testing Library et Jest.
L’objectif a été de tester à la fois les cas d’usage principaux (chargement initial, interaction avec les filtres, affichage conditionnel) et les cas d’erreur (échec de requête fetch, absence d’interaction).

Ce qui est testé :
* Chargement initial des bornes de prix (prix_min, prix_max) et des équipements.

* Affichage dynamique des équipements récupérés via API.

* Interaction avec le slider de prix (simulation de mouvement et mise à jour des filtres).

* Sélection de la note minimale via champ rating.

* Sélection et désélection des équipements via checkbox.

* Affichage et comportement du Dialog (ouverture, contenu, fermeture).

* Sécurité : fonctionnement correct même sans interaction utilisateur.

* Gestion des erreurs réseau (échec de fetch).

* Snapshot du rendu initial du composant pour détecter toute régression.

* Lien vers le code de test produit

Nombre de tests réalisés
16 tests ont été réalisés dans [Filtrage.test.js](https://github.com/akbarNz/Dev-Web-2024/blob/main/frontend/src/components/Filtrage.test.js), couvrant tous les comportements principaux du composant de filtrage.

Tableau de valeurs input/output
| Cas testé                                 | Input (état initial / action)                                  | Output attendu (résultat)                                      |
|------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------|
| Chargement initial              | fetch retourne prix_min = 10, prix_max = 100                                              | Affichage des bornes "10 €" et "100 €", fetch appelé 2 fois                            |
| Sélection d’un équipement                | Clic sur checkbox "WiFi"                                       | setFilters appelé avec selectedEquipements: ['WiFi']
| Désélection d’un équipement                     | Double clic sur "WiFi"                                          | setFilters appelé avec selectedEquipements: []                                           |
| Changement de plage de prix              | Clic sur le slider (testID multi-slider)                                      | setFilters appelé avec prixMin: 20, prixMax: 80                             |
| Sélection d’une note             | change valeur rating à 4                       | setFilters appelé avec noteMin: 4                            |
|   Équipements dynamiques     | fetch retourne [WiFi, Climatisation]                                            | 2 checkboxes générés dynamiquement                                        |                                    |


## 4.4 Gheysens Théo

J'ai 2 fichiers de testes, Favoris.test.js et SnackBar.test.js.

Dans Favoris.test.js, je teste :
-Chargement initial des favoris (appel API, rendu conditionnel).<br>
-Gestion des erreurs réseau (API qui échoue, absence de données).<br>
-Suppression d’un studio favori (interactions, confirmation, appel fetch).<br>
-Affichage des notifications Snackbar en fonction des actions et erreurs.<br>
-Réactivité aux événements globaux comme userChanged (réactualisation des favoris).<br>
-Cas sans utilisateur connecté : vérifie que rien n’est affiché et aucune action n’est entreprise.<br>
-Robustesse : le hook useSnackbar est testé même en dehors de son SnackbarProvider.<br>
-Snapshot du rendu final pour détecter les régressions UI.<br>

| Cas testé                                 | Input (état initial / action)                                  | Output attendu (résultat)                                      |
|------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------|
| Utilisateur connecté, favoris valides    | localStorage + mock fetch (200, studios)                       | Favoris affichés                                               |
| API retourne erreur 500                  | fetch mocké avec `throw new Error(...)`                        | Snackbar avec message d’erreur affiché                         |
| Suppression favori                       | click bouton "Supprimer"                                       | fetch DELETE envoyé, favori supprimé, snackbar succès          |
| Utilisateur déconnecté                   | localStorage: null                                             | Aucun fetch ni affichage déclenché                             |
| Changement de user (event)               | `dispatchEvent(userChanged)`                                   | fetch relancé, liste mise à jour                               |
| Hook useSnackbar hors Provider           | Appel direct dans test                                         | Aucun crash, fallback `console.warn` utilisé                   |
| Suppression favori échoue                | fetch DELETE échoue                                            | Snackbar erreur affiché                                        |
| Snapshot du composant                    | render avec données simulées                                   | Snapshot correspond au rendu attendu                           |

 
Dans SnackBar.test.js, je teste :
-Affichage des messages de succès et d’erreur via showSnackbar.<br>
-Fermeture automatique après délai.<br>
-Fermeture manuelle via le bouton "×".<br>
-Enchaînement de plusieurs messages.<br>
-Résilience du hook useSnackbar utilisé hors SnackbarProvider.<br>
-Vérification du rendu UI (snapshot).<br>


| Cas testé                                 | Input (état initial / action)                                  | Output attendu (résultat)                                      |
|------------------------------------------|----------------------------------------------------------------|----------------------------------------------------------------|
| Affichage d’un message de succès         | Appel `showSnackbar('Succès', 'success')`                      | Message "Succès" affiché avec couleur verte                    |
| Affichage d’un message d’erreur          | Appel `showSnackbar('Erreur', 'error')`                        | Message "Erreur" affiché avec couleur rouge                    |
| Fermeture automatique                    | Snackbar affiché                                               | Snackbar disparaît après le délai (ex: 3000ms)                 |
| Fermeture manuelle par l’utilisateur     | Clic sur bouton de fermeture (×)                              | Snackbar disparaît immédiatement                               |
| Affichage de plusieurs messages successifs | Appels successifs à `showSnackbar(...)`                        | Les messages s’affichent l’un après l’autre                    |
| Résilience hors provider                 | Utilisation du hook `useSnackbar` hors Provider                | Aucun plantage, console.warn affiché                           |

### Test Akbar Nzeyimana

Analyse de la couverture des tests pour les composants du backend, montrant les zones bien couvertes et identifiant les zones nécessitant des améliorations.

## Résumé de la Couverture

| Composant | Couverture % | Statut |
|-----------|--------------|---------|
| Routes/API | 100% | ✅ Excellent |
| Middleware | 96.66% | ✅ Très Bien |
| Config | 86.66% | ✅ Bien |
| Models | 56.66% | ⚠️ À Améliorer |
| Controllers | 40.47% | ❌ Insuffisant |

## Analyse Détaillée de la Couverture

| Fichier | % Instructions | % Branches | % Fonctions | % Lignes | Lignes non couvertes |
|---------|---------------|------------|-------------|-----------|---------------------|
| **Tous les fichiers** | 69.28 | 41.02 | 73.91 | 69.78 | - |
| **config** | 86.66 | 50 | 100 | 86.66 | - |
| database.js | 83.33 | 50 | 100 | 83.33 | 22-23 |
| testSetup.js | 88.88 | 50 | 100 | 88.88 | 38-39 |
| **controllers** | 40.47 | 43.75 | 40 | 41.46 | - |
| studioController.js | 40.47 | 43.75 | 40 | 41.46 | 17,24,27-34,48,61-72,82-111 |
| **middleware** | 96.66 | 75 | 100 | 96.66 | - |
| errorHandler.js | 100 | 83.33 | 100 | 100 | 20 |
| logger.js | 100 | 100 | 100 | 100 | - |
| validation.js | 93.33 | 50 | 100 | 93.33 | 64 |
| **models** | 56.66 | 9.09 | 57.14 | 56.66 | - |
| Studio.js | 56.66 | 9.09 | 57.14 | 56.66 | 88,110-121,134-167 |
| **routes/api** | 100 | 100 | 100 | 100 | - |
| studios.js | 100 | 100 | 100 | 100 | - |

## Détails des Tests Implémentés

### Tests de Configuration
- Validation de la connexion à la base de données
- Vérification de la configuration de l'environnement
- Procédures de configuration des tests

### Tests des Contrôleurs
- Fonctionnalité de recherche de studios
- Validation des paramètres de requête
- Scénarios de gestion d'erreurs

### Tests des Middleware
- Gestion des erreurs
- Journalisation des requêtes
- Validation des entrées
- Vérifications d'authentification

### Tests des Modèles
- Opérations de recherche de studios
- Validation des données
- Gestion des relations

### Tests des Routes
- Validation des points d'accès API
- Gestion des requêtes/réponses
- Tests d'intégration

## Zones Nécessitant des Améliorations

### Zones Critiques
1. **Contrôleurs (40.47%)**
   - Ajouter des tests pour les cas d'erreur
   - Augmenter la couverture des scénarios de succès
   - Tester les cas limites

2. **Modèles (56.66%)**
   - Améliorer la couverture des branches (actuellement 9.09%)
   - Ajouter des tests pour les requêtes complexes
   - Tester la validation des données
