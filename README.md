# Siteb

A React application connected to GitHub and Firebase Hosting with auto-deployment.

## Stack

- **Frontend**: React 18 + Vite
- **Backend**: Firebase (Firestore, Authentication, Analytics)
- **Hosting**: Firebase Hosting
- **Deployment**: GitHub Actions (auto-deploy on push to main)

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Configure Firebase (.env.local)
# See SETUP.md for detailed instructions

# 3. Start development server
npm run dev

# 4. Build for production
npm run build
```

## Setup Instructions

See [SETUP.md](./SETUP.md) for complete setup guide including:
- Firebase credential configuration
- GitHub repository setup
- GitHub Actions auto-deployment
- Firebase Hosting configuration

## Features

✅ React with Vite HMR  
✅ Firebase integration (Auth, Firestore, Analytics)  
✅ GitHub auto-deployment workflow  
✅ Firebase Hosting configuration  
✅ Environment-based configuration  

## Environment Variables

Create `.env.local` with your Firebase credentials:

```
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=siteb
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
VITE_FIREBASE_MEASUREMENT_ID=
```

See `.env.example` for reference.

## Deployment

This project automatically deploys to Firebase Hosting when you push to the `main` branch on GitHub.

```bash
# Manual deployment (if needed)
firebase deploy
```

## Learn More

- [React Documentation](https://react.dev)
- [Vite Documentation](https://vite.dev)
- [Firebase Documentation](https://firebase.google.com/docs)
- [Firebase Hosting](https://firebase.google.com/docs/hosting)
