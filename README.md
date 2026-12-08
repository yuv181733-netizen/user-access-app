# AccessFlow — Onboarding, Authentication & Role-Based Access

A beginner-friendly Expo React Native + TypeScript starter with:
- 3-step onboarding
- Register and sign-in screens
- Persistent local demo session
- Standard-user and admin dashboards
- Role-based UI access
- Form validation and sign-out

## Run on Windows

1. Install Node.js LTS from https://nodejs.org/
2. Extract this ZIP folder.
3. Open the extracted folder in VS Code.
4. Open Terminal in VS Code (Terminal → New Terminal).
5. Run:

   ```bash
   npm install
   npx expo start
   ```

6. To preview in browser, press `w` in the Expo terminal (or run `npm run web`).
   For phone testing, install Expo Go and scan the QR code.

## Demo note / important security limitation

This is a functional front-end demo. It stores users and passwords in AsyncStorage on the device, so it is **not secure production authentication**. Do not use real passwords or sensitive user data.

For production, replace local storage with a backend (e.g. Firebase Auth or a server API), hash passwords server-side, issue secure sessions/tokens, and enforce role permissions on the server. Hiding admin screens in the client alone is not security.

## Admin demo

Public registration always creates a `user` role. It intentionally does not let users choose `admin`.

To test admin UI in this demo, you can change a registered user's `role` in the local AsyncStorage data using a development-only inspection tool. Never expose admin role assignment in public signup or ship a client-side role override in production.

## Project structure

- `App.tsx` — onboarding, forms, auth context, dashboard, role gates
- `package.json` — dependencies and scripts
- `app.json` — Expo configuration
- `tsconfig.json` — TypeScript configuration
