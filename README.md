# IronTrack (Towards Failure)

Plateforme de musculation full-stack pour créer des programmes, enregistrer ses séances et suivre sa progression.

## Démo

[https://irontrack-ui.onrender.com](https://irontrack-ui.onrender.com)

## Fonctionnalités

- **Authentification** : JWT, mots de passe hachés avec BCrypt, rôles User / Coach / Admin et limitation de débit sur l'API.
- **Programmes d'entraînement** : semaines, jours et exercices avec séries, répétitions, repos et RPE.
- **Journal de séance** : saisie en direct du poids, des répétitions et du RPE, minuteur de repos et sauvegarde des sessions.
- **Records personnels** : détection automatique des PR et estimation du 1RM avec la formule d'Epley.
- **Statistiques** : volume d'entraînement, historique des séances et suivi de progression.
- **Interface multilingue** : 5 langues dont l'arabe avec support RTL.
- **Coach et administration** : suivi de plusieurs athlètes, gestion des utilisateurs et bibliothèque d'exercices.

## Stack technique

| Couche | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite 6, Bootstrap 5, Axios, React Router 7 |
| Backend | ASP.NET Core 8 Web API (C#), JWT, BCrypt |
| Base de données | MongoDB 7 (MongoDB.Driver) |
| IA | Ollama (optionnel) |
| Déploiement | Docker, Docker Compose, Render (`render.yaml`) |

## Démarrage local

Prérequis : Docker et Docker Compose.

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| API | http://localhost:5000 |
| MongoDB | mongodb://localhost:27017 |

Les identifiants Email et OAuth de `docker-compose.yml` sont des exemples : remplacez-les par vos propres valeurs (ou laissez-les vides) pour le développement local. Changez également `Jwt__Secret` avant tout déploiement en production.

### Sans Docker

```bash
# API (MongoDB doit être disponible sur localhost:27017)
cd backend/TowardsFailure.API
dotnet run

# Frontend
cd frontend
npm install
npm run dev
```

## Structure du projet

```
towardsfaillure/
├─ backend/TowardsFailure.API/
│  ├─ Controllers/       # Auth, programmes, séances, records, statistiques, admin
│  ├─ Services/          # Logique métier
│  ├─ Repositories/      # Accès MongoDB
│  ├─ Models/            # Entités (User, Program, WorkoutSession, PersonalRecord...)
│  ├─ DTOs/              # Objets de transfert
│  └─ Middleware/        # Exceptions, sécurité, rate limiting
├─ frontend/
│  └─ src/
│     ├─ pages/          # Landing, login, dashboard, programmes, séances, stats...
│     ├─ components/     # UI réutilisable
│     ├─ context/        # AuthContext
│     ├─ hooks/          # Hooks personnalisés
│     ├─ i18n/           # Traductions (5 langues)
│     └─ services/       # Appels API
├─ docker-compose.yml
└─ render.yaml
```

## Auteur

Mohamed Aziz Ben Hmida · [GitHub](https://github.com/Aziz481450) · [LinkedIn](https://www.linkedin.com/in/mohamed-aziz-benhamida-b795b633b/)
