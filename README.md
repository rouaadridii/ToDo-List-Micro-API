**TODO-List API**

Une API REST simple pour gérer une liste de tâches (TODOs) en mémoire, construite avec Node.js et Express, et testée avec Jest et Supertest.

**Fonctionnalités**
CRUD complet sur les tâches (création, lecture, mise à jour, suppression)
Validation des titres (non vide, longueur maximale)
Empêche les doublons de titre
API en mémoire, aucune base de données nécessaire
Tests unitaires et d’intégration avec Jest et Supertest

**Endpoints**
Méthode	Endpoint	Description
GET	/todos	Liste toutes les tâches
GET	/todos/:id	Récupère une tâche par ID
POST	/todos	Crée une nouvelle tâche
PUT	/todos/:id	Met à jour une tâche existante
DELETE	/todos/:id	Supprime une tâche
GET	/health	Vérifie l’état de l’API (retourne { status: "ok" })

**Tests**

Lancer tous les tests unitaires et d’intégration : npm test

Utilise Jest et Supertest
Inclut les tests de création, duplication, mise à jour et suppression
Charge test : création de 100 tâches et vérification