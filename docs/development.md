# Development

Notes for working on the Tindev client. Product overview and install steps are in the [README](../README.md).

## App shape

Tindev is a single Create React App in `client/`. There is no separate API server. The browser talks to Firebase directly.

- `client/src/App.tsx` mounts React Router with `/` (home) and `/about`.
- `client/src/lib/hooks/useAuth.ts` subscribes to Firebase Auth and loads the matching `users/{uid}` document.
- `client/src/lib/firebase/auth.ts` covers email sign-in, sign-up, Google popup sign-in, sign-out, and password reset.
- `client/src/lib/firebase/firestore.ts` reads and writes user profiles. The TypeScript types describe a fuller developer profile than the form currently saves.
- Choosing a role on the home page updates `isDeveloper` and `isClient` on the signed-in user’s document.
- Developer and client form submit handlers log the payload. They do not write those fields to Firestore yet.

## Firebase

Configuration is read in `client/src/lib/firebase/config.ts` from `REACT_APP_FIREBASE_*` variables. Missing values produce a Firebase initialisation error in the browser console.

`firestore.rules` at the repository root:

- Any signed-in user may read `users/{userId}`.
- Create, update, and delete are limited to the document whose id matches `request.auth.uid`.

Apply those rules in the Firebase project you use for local development. The React app does not ship them automatically.

## Checks

From `client/`:

```bash
npm test -- --watchAll=false
npm run build
```

CRA’s ESLint config runs during `npm start` and `npm run build`. There is no separate Prettier script in `package.json`.

## Branches

Open pull requests against `master`.
