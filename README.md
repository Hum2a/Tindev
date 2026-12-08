# Tindev

**Find your perfect tech match.**

[![License: MIT](https://img.shields.io/github/license/Hum2a/Tindev)](LICENSE)
[![React](https://img.shields.io/badge/React-18-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-4.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Firebase](https://img.shields.io/badge/Firebase-Auth%20%26%20Firestore-FFCA28?logo=firebase&logoColor=black)](https://firebase.google.com/)

Tindev is a web app for developers and clients who want to meet on the same terms. Sign in, choose a role, and fill in a profile that captures skills, availability, and the kind of work you are looking for. The interface is a glass-style React front end; accounts and profiles live in Firebase.

The project is in active early development. Authentication and the profile forms work against a Firebase project you configure. Matching, chat, and saving submitted profiles beyond the signed-in user record are not built yet.

## Contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Getting started](#getting-started)
- [Scripts](#scripts)
- [Project structure](#project-structure)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Licence](#licence)
- [Security](#security)
- [Support](#support)

## Features

- Home page with a developer or client role picker. Signed-in users can save that choice on their Firestore profile.
- Email and password sign-up and sign-in, Google sign-in, and password reset through Firebase Authentication.
- Header that shows the current user and a sign-out action.
- Developer profile form: name, location, timezone, phone, job, experience, employment type, availability, expected salary, skill categories, and spoken languages.
- Client profile form: company name and project description.
- About page describing the product’s mission and values.
- Firestore security rules that let signed-in users read profiles and write only their own `users/{uid}` document.

Planned, and not in the current code: a matching flow, real-time chat, and persisting the full developer or client form (submits currently log to the browser console).

## Tech stack

| Layer | Choice |
| --- | --- |
| UI | React 18, TypeScript, CSS Modules |
| Routing | React Router 6 (`/` and `/about`) |
| Auth and data | Firebase Authentication and Cloud Firestore |
| Tooling | Create React App (`react-scripts` 5) |
| Tests | Jest and React Testing Library (CRA defaults) |

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm
- A Firebase project with Authentication (Email/Password and Google) and Cloud Firestore enabled

### Install

```bash
git clone https://github.com/Hum2a/Tindev.git
cd Tindev/client
npm install
```

### Environment variables

Create `client/.env.local`. Create React App only exposes variables prefixed with `REACT_APP_`. Do not commit this file.

```bash
REACT_APP_FIREBASE_API_KEY=
REACT_APP_FIREBASE_AUTH_DOMAIN=
REACT_APP_FIREBASE_PROJECT_ID=
REACT_APP_FIREBASE_STORAGE_BUCKET=
REACT_APP_FIREBASE_MESSAGING_SENDER_ID=
REACT_APP_FIREBASE_APP_ID=
REACT_APP_FIREBASE_MEASUREMENT_ID=
```

Copy the values from the Firebase console (Project settings → Your apps). `REACT_APP_FIREBASE_MEASUREMENT_ID` is optional and is only used if you later add Analytics.

In the Firebase console, add `http://localhost:3000` to Authentication → Settings → Authorized domains, and enable the Email/Password and Google providers you want to use.

### Run

```bash
npm start
```

The app is served at [http://localhost:3000](http://localhost:3000).

## Scripts

Run these from `client/`:

| Command | What it does |
| --- | --- |
| `npm start` | Development server with reload on port 3000 |
| `npm test` | Jest in watch mode |
| `npm run build` | Production bundle in `client/build` |
| `npm run eject` | Copies CRA config into the project. One-way; avoid unless you need to own the webpack setup |

There is no root `package.json` script. The lockfile at the repository root is empty; install dependencies inside `client/`.

## Project structure

```
Tindev/
├── client/                 # Create React App
│   ├── public/             # HTML shell, icons, manifest
│   └── src/
│       ├── components/     # Header and footer
│       ├── forms/          # Developer and client forms, plus option lists
│       ├── lib/firebase/   # Auth, Firestore helpers, config
│       ├── lib/hooks/      # useAuth
│       ├── modals/         # Sign-in and sign-up modal
│       ├── pages/          # Home and About
│       ├── App.tsx         # Router
│       └── index.tsx
├── firestore.rules         # Rules for the users collection
├── docs/development.md     # Local Firebase notes
└── .github/                # Issue and pull request templates, code owners
```

## Deployment

`npm run build` writes a static site to `client/build`. Host that folder on any static host and set the same `REACT_APP_FIREBASE_*` variables at build time. Point the host at `index.html` for client-side routes (`/about`).

Add the production origin to Firebase Authentication authorized domains. Publish `firestore.rules` from the Firebase console or the Firebase CLI. This repository does not include a `firebase.json`, so rules are not deployed by the React build.

There is no checked-in production URL yet.

## Contributing

Contributions are welcome. Please read [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md), and [docs/development.md](docs/development.md) before opening a pull request. The default branch is `master`.

## Licence

[MIT](LICENSE). Copyright (c) 2024 Tindev Team.

## Security

Please report vulnerabilities privately. See [SECURITY.md](SECURITY.md).

## Support

Questions and bug reports go through GitHub. See [SUPPORT.md](SUPPORT.md). Maintainer: [Humza Butt](https://github.com/Hum2a).
