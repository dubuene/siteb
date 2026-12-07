# Siteb Setup Guide

This guide walks you through connecting your React site to GitHub and Firebase.

## Prerequisites

- Node.js 18+ installed
- npm installed
- GitHub account
- Firebase project "siteb" already created

---

## Step 1: Configure Firebase Credentials

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select your "siteb" project
3. Click the gear icon → Project Settings
4. Under "Your apps", find your web app and copy the config object
5. Update `.env.local` with your Firebase credentials:

```
VITE_FIREBASE_API_KEY=your_api_key
VITE_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
VITE_FIREBASE_PROJECT_ID=siteb
VITE_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
VITE_FIREBASE_APP_ID=your_app_id
VITE_FIREBASE_MEASUREMENT_ID=your_measurement_id
```

6. Test locally:
```bash
npm run dev
```

---

## Step 2: Set Up GitHub Repository

1. Create a new repository on [GitHub](https://github.com/new)
   - Repository name: `siteb` (or your preference)
   - Initialize without README (we have one already)

2. Push your code:
```bash
git remote add origin https://github.com/YOUR_USERNAME/siteb.git
git branch -M main
git push -u origin main
```

---

## Step 3: Set Up Firebase Hosting

1. Install Firebase CLI globally:
```bash
npm install -g firebase-tools
```

2. Login to Firebase:
```bash
firebase login
```

3. Initialize Firebase (should detect siteb):
```bash
firebase init hosting
```
- Select "siteb" as the project
- Use `dist` as the build folder
- Configure as a single-page app (yes)

---

## Step 4: Enable GitHub Auto-Deployment

1. Generate Firebase Service Account key:
   - Go to [Firebase Console](https://console.firebase.google.com/) → siteb
   - Click ⚙️ Settings → Service Accounts
   - Click "Generate New Private Key"
   - Save the JSON file

2. Add to GitHub Secrets:
   - Go to GitHub repo → Settings → Secrets and variables → Actions
   - Click "New repository secret"
   - Name: `FIREBASE_SERVICE_ACCOUNT_SITEB`
   - Paste the entire JSON content from the downloaded file

3. The workflow is ready! Every push to `main` will auto-deploy to Firebase Hosting.

---

## Local Development

```bash
# Install dependencies (first time only)
npm install

# Start development server
npm run dev

# Build for production
npm run build

# Preview production build locally
npm run preview

# Deploy manually to Firebase (after building)
firebase deploy
```

---

## Project Structure

```
siteb/
├── src/
│   ├── App.jsx           # Main component with Firebase status
│   ├── firebase.js       # Firebase configuration & initialization
│   ├── main.jsx
│   └── ...
├── firebase.json         # Firebase Hosting config
├── .firebaserc           # Firebase project reference
├── .github/
│   └── workflows/
│       └── deploy.yml    # GitHub Actions auto-deploy workflow
├── .env.example          # Environment variables template
├── .env.local            # Your local Firebase credentials (not in git)
└── ...
```

---

## Troubleshooting

### Firebase shows "disconnected"
- Check `.env.local` has valid Firebase credentials
- Verify credentials match the "siteb" Firebase project

### GitHub Actions deployment fails
- Check `FIREBASE_SERVICE_ACCOUNT_SITEB` secret is set correctly
- Verify the JSON key is not truncated or malformed
- Check Firebase project has Hosting enabled

### Build fails during deployment
- Ensure `npm run build` works locally
- Check for console errors during development

---

## Next Steps

- Add authentication to your app using `firebase/auth`
- Use Firestore database with `firebase/firestore`
- Add real-time features and backend logic
- Create additional pages/components

---

**Your site auto-deploys to Firebase Hosting whenever you push to the `main` branch!** 🚀
