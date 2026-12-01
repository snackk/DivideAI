# agents.md - Project Context for AI Agents
## Project Overview
**DivideAI** is an expense-splitting web app. Users sign in with Google, add friends, create shared expenses, and track who owes whom.
## Key Facts
| Item | Value |
|------|-------|
| Frontend framework | React 19 + Vite 8 (requires Node `^20.19.0 \|\| >=22.12.0`) |
| Styling | Tailwind CSS v4 (`@tailwindcss/postcss`, not CDN) |
| i18n | react-i18next - pt.json, en.json, fr.json |
| State management | React hooks (no Redux, no router) |
| Backend | Firebase Auth (Google) + Cloud Firestore (realtime listeners) |
| Deployment | Static files to GitHub Pages (frontend/dist/) |
| Package manager | npm |
| Node entry | frontend/src/main.jsx |
## Firestore Data Model
All paths are under artifacts/DivideAI/:
- **Profiles:** public/data/profiles/{email_with_dots_as_underscores}
- **Friends:** users/{uid}/friends/{docId}
- **Expenses:** shared_expenses/{docId} - queried with where(involvedUsers, array-contains, email)
## Architecture Decisions
- **No React Router** - view switching is state-based (currentView in App.jsx).
- **No external state library** - all state in hooks (useAuth, useExpenses, useFriends, useSearch).
- **Gestures** - custom useLongPress (500ms, haptic) and useSwipe (45px threshold) hooks in src/utils/gestures.js.
- **Firebase config** - loaded from VITE_FIREBASE_* env vars or window.__FIREBASE_CONFIG__.
## File Responsibilities
| File/Dir | Purpose |
|----------|---------|
| src/App.jsx | Root component: auth gate, view rendering, modal orchestration |
| src/firebase.js | Firebase app/auth/db initialization |
| src/hooks/useAuth.js | onAuthStateChanged, Google login, logout, profile save |
| src/hooks/useExpenses.js | Realtime expense listener, add/update/delete |
| src/hooks/useFriends.js | Realtime friends listener, add friend with profile lookup |
| src/components/views/ActivityView.jsx | Main screen: grouped-by-friend cards with balances |
| src/components/views/FriendDetailsView.jsx | Per-friend expense list, monthly grouping, swipe-to-delete |
| src/utils/balance.js | calculateFriendBalance(expenses, friendEmail, userEmail) |
## Conventions
- All components are functional (hooks only).
- Tailwind utility classes are used verbatim - no custom component classes.
- CSS variables for Material Design 3 dark theme are in src/styles/index.css.
- Translation keys are flat (no nesting) in JSON files.
## Commands
```
npm install        # Install dependencies
npm run dev        # Start dev server (localhost:5173)
npm run build      # Production build to dist/
npm run preview    # Preview production build locally
```
## Local Testing with Firebase (no real project needed)
The app needs Firebase Auth (Google) + Firestore to do anything past the login screen. Locally, `.env` is typically empty and there's no real Firebase project configured, so use the **Firebase Local Emulator Suite** instead of real credentials:

1. **Requirements:** `firebase-tools` (`npm i -g firebase-tools`, or run from PATH) and **Java 21+** (recent `firebase-tools` refuses older JDKs for the Firestore emulator).
2. **Config files** (gitignored/not committed — create locally, don't check in real or fake credentials):
   - `firebase.json`:
     ```json
     {
       "firestore": { "rules": "firestore.rules" },
       "emulators": {
         "auth": { "port": 9099 },
         "firestore": { "port": 8080 },
         "ui": { "enabled": true, "port": 4000 },
         "singleProjectMode": true
       }
     }
     ```
   - `firestore.rules` (permissive, emulator-only):
     ```
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /{document=**} { allow read, write: if true; }
       }
     }
     ```
   - `.env.local`:
     ```
     VITE_FIREBASE={"apiKey":"demo-key","authDomain":"demo-divideai.firebaseapp.com","projectId":"demo-divideai","storageBucket":"demo-divideai.appspot.com","messagingSenderId":"000000000000","appId":"1:000000000000:web:0000000000000000000000"}
     ```
   - Use a `demo-` prefixed `projectId` — the emulator treats it as emulator-only and refuses to talk to real Google services even by mistake.
3. **Start the emulators**, then the dev server, in separate processes:
   ```
   firebase emulators:start --project demo-divideai
   npm run dev
   ```
   `src/firebase.js` does **not** auto-connect to the emulators — there's no `connectAuthEmulator`/`connectFirestoreEmulator` wiring in the app by default. Add it temporarily while testing (don't commit it):
   ```js
   import { connectAuthEmulator } from 'firebase/auth';
   import { connectFirestoreEmulator } from 'firebase/firestore';
   connectAuthEmulator(auth, 'http://127.0.0.1:9099', { disableWarnings: true });
   connectFirestoreEmulator(db, '127.0.0.1', 8080);
   ```
4. **Signing in:** `signInWithPopup` against the Auth emulator needs a real second browser window to relay the result back (postMessage), and `signInWithRedirect` needs `sessionStorage` to survive the round trip — both are unreliable in a single-window/automated browser (they fail with `Auth Emulator Internal Error: No matching frame` or silently drop the result). The reliable path for automated/headless testing is a **custom token**, which `useAuth.js` already prefers when present:
   ```js
   // one-off script, e.g. /tmp/mint.mjs — never commit, never point this at a real project
   process.env.FIREBASE_AUTH_EMULATOR_HOST = '127.0.0.1:9099';
   import { initializeApp } from 'firebase-admin/app';
   import { getAuth } from 'firebase-admin/auth';
   initializeApp({ projectId: 'demo-divideai' });
   console.log(await getAuth().createCustomToken(process.argv[2], { email: process.argv[3] }));
   ```
   Run it (`npm i firebase-admin` in a scratch dir first), then in the browser console before clicking "Sign in with Google":
   ```js
   window.__initial_auth_token = '<token from the script>';
   ```
   `login()` in `src/hooks/useAuth.js` checks `window.__initial_auth_token` first and calls `signInWithCustomToken`, skipping the popup entirely.
5. **Manual Google sign-in** (real browser, not automated): clicking "Sign in with Google" opens the emulator's fake IDP picker at `http://127.0.0.1:9099/emulator/auth/handler...` — "Add new account", fill in any email, done. This works fine in a normal browser window; it's only popup/redirect relay that's unreliable in single-window automation.
6. Watch everything at the Emulator UI: `http://127.0.0.1:4000`.

## Important Constraints
- UI/UX must remain pixel-identical to the original monolithic index.html.
- Touch interactions: swipe threshold 45px, long-press 500ms with navigator.vibrate(50).
- Firebase collection paths must not change (existing user data depends on them).
- The settle mechanism creates a new expense doc with splitType full and description Liquidacao de Contas.
