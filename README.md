# EventManager Web App

Interface web **organisateur** de la plateforme **EventManager**, développée avec **React 19**, **Vite** et **React Bootstrap**.
Un organisateur crée son compte, publie et modifie ses événements, consulte la liste de ses participants et suit ses **ventes et inscriptions** sur un tableau de bord avec graphiques.

Elle consomme l'API [EventManagerApi](https://github.com/FLCKE/EventManagerApi) (Node.js / Express / MongoDB).

![React 19](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-7-646CFF?logo=vite&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router-7-CA4245?logo=reactrouter&logoColor=white)
![Bootstrap](https://img.shields.io/badge/React_Bootstrap-7952B3?logo=bootstrap&logoColor=white)
![Sass](https://img.shields.io/badge/Sass-CC6699?logo=sass&logoColor=white)
![Axios](https://img.shields.io/badge/Axios-5A29E4?logo=axios&logoColor=white)
![Recharts](https://img.shields.io/badge/Recharts-graphiques-22B5BF)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?logo=eslint&logoColor=white)

---

## Sommaire

- [Fonctionnalités](#fonctionnalités)
- [Technologies](#technologies)
- [Architecture](#architecture)
- [Structure du projet](#structure-du-projet)
- [Prérequis](#prérequis)
- [Installation et lancement](#installation-et-lancement)
- [Pages](#pages)
- [Authentification](#authentification)
- [Appels à l'API](#appels-à-lapi)
- [Personnaliser le thème](#personnaliser-le-thème)
- [Auteur](#auteur)

---

## Fonctionnalités

- **Page d'accueil** de présentation avec accès à l'inscription et à la connexion
- **Inscription et connexion** des organisateurs (JWT)
- **Tableau de bord** : nombre d'événements, participants, chiffre d'affaires, graphique des inscriptions par jour, dernières inscriptions, remplissage du dernier événement
- **Création et modification d'événements** avec upload d'image (titre, description, date, lieu, capacité, prix)
- **Liste des événements** de l'organisateur, avec pagination
- **Liste des participants** inscrits aux événements, avec fiche détaillée
- **Profil** : modification des informations et de la photo
- **Routes protégées** par rôle (`organizer`)
- Déconnexion automatique quand le token est expiré

---

## Technologies

| Outil | Rôle |
|---|---|
| React 19 | Interface |
| Vite 7 | Serveur de développement et build |
| React Router 7 | Navigation et routes protégées |
| React Bootstrap + Bootstrap 5 | Composants et mise en page responsive |
| Sass | Personnalisation du thème Bootstrap |
| Axios | Appels HTTP avec intercepteurs (token, erreurs 401) |
| Recharts | Graphiques du tableau de bord |
| React Icons | Icônes |
| ESLint | Qualité du code |

---

## Architecture

```
┌──────────────────────────────────────────┐
│ EventManager Web App (Vite, :5173)       │
│                                          │
│ screens/  ──▶ services/ ──▶ config/Api   │
│   │                          (Axios +    │
│   └── auth/ (contexte, rôle)  JWT)       │
└────────────────────┬─────────────────────┘
                     │ HTTP, Authorization: Bearer <token>
                     ▼
┌──────────────────────────────────────────┐
│ EventManagerApi (Express, :5000/api)     │
│ MongoDB · Cloudinary · e-mails           │
└──────────────────────────────────────────┘
```

---

## Structure du projet

```
EventWebApp/
└── EventManager/
    ├── index.html
    ├── vite.config.js
    ├── eslint.config.js
    ├── package.json
    └── src/
        ├── main.jsx                # Point d'entrée (AuthProvider + App)
        ├── App.jsx
        ├── config/
        │   ├── Api.jsx             # Instance Axios (URL de l'API, token, gestion du 401)
        │   ├── AppRouter.jsx       # Routes de l'application
        │   └── custom.scss         # Thème Bootstrap
        ├── auth/
        │   ├── authProvider.jsx    # Contexte utilisateur (login / logout)
        │   └── ProtectedRoutes.jsx # Protection des routes par rôle
        ├── services/               # authServices, eventServices, registrationServices, statServices
        ├── components/             # NavBarApp, LoginForm, RegisterForm
        ├── Layout/                 # Mise en page commune
        ├── screens/                # Landing, Login, Register, Dashboard, EventList,
        │                           # AddEvent, ClientList, Profil
        └── assets/                 # Logos, images
```

---

## Prérequis

- Node.js 20.19 ou plus récent (requis par Vite 7)
- npm
- L'API [EventManagerApi](https://github.com/FLCKE/EventManagerApi) lancée sur `http://localhost:5000`

---

## Installation et lancement

```bash
git clone https://github.com/FLCKE/EventWebApp.git
cd EventWebApp/EventManager
npm install
npm run dev
```

L'application est disponible sur **http://localhost:5173**. C'est l'origine autorisée par la configuration CORS de l'API.

Autres commandes :

```bash
npm run build     # build de production dans dist/
npm run preview   # prévisualiser le build
npm run lint      # vérifier le code
```

### Changer l'URL de l'API

L'URL est définie dans `src/config/Api.jsx` :

```js
const axiosInstance = axios.create({
  baseURL: 'http://localhost:5000/api',
});
```

---

## Pages

| Route | Page | Accès |
|---|---|---|
| `/` | Accueil (présentation) | Public |
| `/register` | Inscription organisateur | Public |
| `/login` | Connexion | Public |
| `/dashboard` | Tableau de bord et statistiques | Organisateur connecté (voir Limites connues) |
| `/events` | Mes événements | Organisateur |
| `/create-event` | Créer un événement | Organisateur |
| `/edit-event/:id` | Modifier un événement | Organisateur |
| `/clients` | Participants inscrits | Organisateur |
| `/profil` | Mon profil | Organisateur |

---

## Authentification

1. À la connexion, l'API renvoie un **token JWT** et l'utilisateur.
2. `authProvider` enregistre le token et le rôle dans le `localStorage`, et l'utilisateur dans le contexte React.
3. L'intercepteur Axios ajoute automatiquement `Authorization: Bearer <token>` à chaque requête.
4. Si l'API répond `401`, le token est supprimé et l'utilisateur est renvoyé vers `/login`.
5. `ProtectedRoutes` n'affiche une page que si le rôle enregistré fait partie des rôles autorisés.

---

## Appels à l'API

| Service | Fonction | Requête |
|---|---|---|
| `authServices` | `loginService` | `POST /auth/login` |
| | `registerService` | `POST /auth/register` |
| | `updateUser` | `PUT /user/:id` (multipart) |
| `eventServices` | `getAllEventByOrganizer` | `GET /event/organizer/:id?page=&limit=` |
| | `getEventById` | `GET /event/:id` |
| | `createEvent` | `POST /event` (multipart) |
| | `updateEvent` | `PUT /event/:id` (multipart) |
| `registrationServices` | `getAllRegisterByOrganizer` | `GET /registration/register/:id?page=&limit=` |
| `statServices` | `getAllStat` | `GET /stat/:id` |

---

## Personnaliser le thème

Les variables Bootstrap sont surchargées dans `src/config/custom.scss`, avant l'import de Bootstrap :

```scss
$primary:  #320755;   // violet de la marque
$link-color: #ffffff;
// $secondary, $dark, $body-bg... à décommenter pour aller plus loin

@import 'bootstrap/scss/bootstrap';
```

Changer `$primary` modifie d'un coup les boutons, la barre de navigation et tous les éléments « primary ».

---



---

## Auteur

**Louis-Carlos Francisco** ([FLCKE](https://github.com/FLCKE))
