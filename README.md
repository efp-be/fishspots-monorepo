# API Fishspots

Fishspots est une application de partage de spots de pêche. Les visiteurs consultent les spots et les avis, les utilisateurs connectés donnent leur avis, et les administrateurs gèrent les spots.

Votre travail: construire l'API REST de cette application, depuis un dossier vide. Le client viendra dans un second temps, et son contenu sera précisé à ce moment-là.

## Stack technique

- Node.js et Express 5, avec nodemon
- MariaDB et phpMyAdmin, avec Docker Compose
- Prisma
- Zod pour la validation
- JWT pour l'authentification
- Insomnia ou Bruno pour les requêtes
- Scalar pour la documentation

Comme dans les exercices précédents, Docker fait tourner la base et phpMyAdmin, et l'API tourne sur votre machine.

## Organisation du dépôt

Le projet est un monorepo: un seul dépôt Git, qui accueillera aussi le client.

```
fishspots-monorepo/
├── api/
├── .gitignore
└── README.md
```

Dans `api/`, séparez les responsabilités: les routes, les contrôleurs, les validations, les middlewares et la configuration ont chacun leur place.

## Les données

Les tableaux décrivent ce que l'application doit enregistrer. À vous de les traduire en modèles Prisma: choisissez le type de chaque champ, les valeurs par défaut, les contraintes et les relations.

Chaque modèle possède aussi un `id` généré par la base, une date de création `createdAt` et une date de modification `updatedAt`.

### Fishspot

| Champ | Obligatoire | Description |
|---|---|---|
| `name` | oui | Nom du spot |
| `type` | oui | Type de plan d'eau: `lac`, `riviere`, `etang` ou `canal` |
| `fishs` | oui | Espèces présentes, séparées par des virgules |
| `image` | oui | URL de la photo principale |
| `location` | non | Lieu, tel qu'on l'affiche à l'utilisateur |
| `description` | non | Présentation du spot, qui peut compter plusieurs paragraphes |
| `latitude` | non | Latitude, un nombre décimal entre -90 et 90 |
| `longitude` | non | Longitude, un nombre décimal entre -180 et 180 |
| `accessibility` | non | Difficulté d'accès: `facile`, `moyenne` ou `difficile` |

### User

| Champ | Obligatoire | Description |
|---|---|---|
| `email` | oui | Adresse e-mail, différente pour chaque utilisateur |
| `username` | oui | Nom affiché à côté des avis |
| `password` | oui | Mot de passe haché, jamais renvoyé par l'API |
| `role` | oui | `user` ou `admin`, `user` par défaut |

### Review

| Champ | Obligatoire | Description |
|---|---|---|
| `rating` | oui | Note, un nombre entier de 1 à 5 |
| `comment` | oui | Texte de l'avis, qui peut être long |
| `spotId` | oui | Spot concerné |
| `userId` | oui | Utilisateur qui a écrit l'avis |

Un spot a plusieurs avis, et un utilisateur peut en écrire plusieurs. Quand un spot est supprimé, ses avis le sont aussi.

Avec MariaDB, Prisma crée une colonne de 191 caractères pour un `String`. C'est trop court pour certains champs: cherchez `@db.Text` dans la documentation de Prisma.

## Les routes

| Méthode | Route | Accès | Succès | Erreurs |
|---|---|---|---|---|
| `POST` | `/auth/register` | public | `201` | `400`, `409` |
| `POST` | `/auth/login` | public | `200` | `400`, `401` |
| `GET` | `/auth/me` | connecté | `200` | `401` |
| `GET` | `/fishspots` | public | `200` | |
| `GET` | `/fishspots/:id` | public | `200` | `400`, `404` |
| `POST` | `/fishspots` | admin | `201` | `400`, `401`, `403` |
| `PATCH` | `/fishspots/:id` | admin | `200` | `400`, `401`, `403`, `404` |
| `DELETE` | `/fishspots/:id` | admin | `204` | `400`, `401`, `403`, `404` |
| `GET` | `/reviews?spotId=1` | public | `200` | `400`, `404` |
| `POST` | `/reviews` | connecté | `201` | `400`, `401`, `404` |

- `400`: les données envoyées ou l'identifiant ne sont pas valides.
- `401`: le token est absent, invalide ou expiré, ou les identifiants de connexion sont faux.
- `403`: l'utilisateur est connecté, mais son rôle ne lui donne pas accès à la route.
- `404`: le spot n'existe pas.
- `409`: l'adresse e-mail est déjà utilisée.

## Étapes

Terminez une étape avant de commencer la suivante, et faites au moins un commit par étape. À partir de l'étape 2, ajoutez chaque nouvelle route à votre collection Insomnia ou Bruno.

### 1. Préparer le projet

Créez le projet Express, le fichier `docker-compose.yaml` et la configuration de Prisma. Vous pouvez vous appuyer sur l'API de tâches. Écrivez le modèle `Fishspot`, puis créez votre première migration avec `npx prisma migrate dev`.

Cette commande crée une base temporaire, et l'utilisateur MariaDB de l'application n'en a pas le droit. En développement, utilisez l'utilisateur `root` dans l'URL lue par `prisma.config.ts`.

Résultat attendu: le serveur démarre, et la table des spots est visible dans phpMyAdmin.

### 2. Gérer les spots

Écrivez les cinq routes `/fishspots`, sans vous occuper des droits d'accès pour l'instant.

Résultat attendu: vous pouvez créer, lire, modifier et supprimer un spot depuis Insomnia ou Bruno, et un spot qui n'existe pas donne une réponse `404`.

### 3. Valider les données et centraliser les erreurs

Écrivez un middleware qui valide les données reçues avec un schéma Zod, puis un middleware d'erreur global, placé après toutes les routes. Toutes les erreurs de l'API ont le même format JSON.

Résultat attendu: un spot sans `name` donne une réponse `400` qui indique le champ concerné. Une erreur inattendue donne une réponse `500`, sans détail technique pour le client.

### 4. Authentifier les utilisateurs

Ajoutez le modèle `User` avec une nouvelle migration, puis les routes `register`, `login` et `me`. Hachez le mot de passe avant de l'enregistrer. La clé qui signe les JWT se trouve dans `.env`, et les tokens ont une durée de validité limitée.

Le client envoie ensuite le token dans l'en-tête `Authorization: Bearer <token>`.

Résultat attendu: `GET /auth/me` renvoie l'utilisateur connecté, sans son mot de passe, et répond `401` sans token valide.

### 5. Protéger les routes

Écrivez un middleware qui vérifie le rôle de l'utilisateur, puis réservez la création, la modification et la suppression des spots aux administrateurs.

L'inscription crée toujours un compte `user`, même si la requête contient un champ `role`. Pour obtenir un administrateur, inscrivez un utilisateur, puis changez son rôle dans phpMyAdmin.

Résultat attendu: `POST /fishspots` répond `401` sans token, `403` avec un compte `user`, et `201` avec un compte `admin`.

### 6. Ajouter les avis

Ajoutez le modèle `Review` et ses relations avec une nouvelle migration, puis les deux routes `/reviews`. L'auteur de l'avis est l'utilisateur du token: le client n'envoie pas de `userId`. La liste des avis contient le `username` de chaque auteur, et aucune autre information sur son compte.

Résultat attendu: un utilisateur connecté peut donner son avis sur un spot. Une note de 6 donne une réponse `400`, et un spot qui n'existe pas donne une réponse `404`.

### 7. Documenter l'API

Décrivez les routes dans un document OpenAPI et affichez-le avec Scalar. Exportez votre collection Insomnia ou Bruno dans le dépôt.

Résultat attendu: la documentation s'ouvre dans le navigateur, et une autre personne peut utiliser votre API sans lire votre code.

## Critères de validation

- Les routes respectent les accès et les codes de statut du tableau.
- Les données sont validées avant d'arriver dans les contrôleurs.
- Les erreurs passent par le middleware global et ont toutes le même format.
- Aucun mot de passe n'apparaît dans une réponse, même haché.
- Le dépôt contient un `.env.example`, mais ni `.env`, ni `node_modules`.
- Le `README.md` explique comment installer et démarrer le projet.
- Vous êtes capable d'expliquer le trajet d'une requête `POST /fishspots`, de la route jusqu'à la base de données.

## Pour aller plus loin

- Ajoutez une route qui renouvelle le JWT avec un refresh token.
- Filtrez les spots par nom, par type et par accessibilité: `GET /fishspots?q=roches&type=lac`.
- Paginez la liste des spots.
- Ajoutez la note moyenne et le nombre d'avis à chaque spot.
- Permettez à un utilisateur de supprimer ses propres avis.
- Ajoutez ces champs facultatifs aux spots:

| Champ | Description |
|---|---|
| `access` | Indications pour rejoindre le spot |
| `depth` | Profondeur, par exemple « 2 à 8 mètres » |
| `bestSeason` | Meilleures saisons pour pêcher |
| `fishingTypes` | Techniques de pêche, séparées par des virgules |
| `photos` | URL des photos supplémentaires |
| `isPublic` | Indique si le spot est visible par tout le monde, vrai par défaut |

## Le client

Les wireframes de l'application sont disponibles sur [Visily](https://app.visily.ai/projects/775a4d10-d0ad-48ce-b789-f761a9af3805/boards/2420195). Ils donnent une idée du résultat final, mais vous n'avez pas à développer les écrans dans cet exercice.
